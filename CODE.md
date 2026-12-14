# Mon Assistant Vocal — code source complet

Les fichiers `.kt` et `.kts` ne s'affichent pas dans la page Fichiers.
Ce document regroupe **tout** le code à recopier dans ton projet Android Studio.

Les fichiers `.xml` (manifeste et ressources) sont, eux, fournis directement
dans le dossier `MonAssistantVocal/` — voir `app/src/main/AndroidManifest.xml`
et `app/src/main/res/`.

Pour chaque bloc : crée le fichier au chemin indiqué, puis colle le contenu.

---

## `settings.gradle.kts`

```kotlin
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "MonAssistantVocal"
include(":app")
```

---

## `build.gradle.kts` (racine du projet)

```kotlin
// Racine du projet : on déclare les plugins, chaque module les active.
plugins {
    id("com.android.application") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}
```

---

## `gradle.properties`

```properties
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
```

---

## `gradle/wrapper/gradle-wrapper.properties`

```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.7-bin.zip
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

---

## `app/build.gradle.kts`

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.david.monassistantvocal"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.david.monassistantvocal"
        // endCall() (TelecomManager) et les icônes adaptatives demandent Android 9+.
        minSdk = 28
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = "17"
    }

    buildFeatures {
        compose = true
    }

    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.14"
    }
}

dependencies {
    val composeBom = platform("androidx.compose:compose-bom:2024.06.00")
    implementation(composeBom)

    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.activity:activity-compose:1.9.0")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.3")

    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-graphics")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")

    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")

    debugImplementation("androidx.compose.ui:ui-tooling")
}
```

---

## `app/proguard-rules.pro`

```proguard
# Règles ProGuard. Rien de particulier pour ce projet personnel.
```

---

## `app/src/main/java/com/david/monassistantvocal/AssistantApp.kt`

```kotlin
package com.david.monassistantvocal

import android.app.Application

/**
 * Point d'entrée de l'application.
 * On y initialise le moteur de l'assistant (voix + état) une seule fois,
 * pour que le service et le service d'écoute des notifications le partagent.
 */
class AssistantApp : Application() {
    override fun onCreate() {
        super.onCreate()
        Assistant.init(this)
    }
}
```

---

## `app/src/main/java/com/david/monassistantvocal/Assistant.kt`

```kotlin
package com.david.monassistantvocal

import android.content.Context
import android.os.Bundle
import android.os.Handler
import android.os.Looper
import android.speech.RecognitionListener
import android.speech.RecognizerIntent
import android.speech.SpeechRecognizer
import android.speech.tts.TextToSpeech
import android.speech.tts.UtteranceProgressListener
import kotlinx.coroutines.flow.MutableStateFlow
import java.text.Normalizer
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale

/**
 * Moteur central de l'assistant : synthèse vocale (TextToSpeech), écoute
 * (SpeechRecognizer) et logique des commandes. C'est un singleton pour que
 * le service au premier plan, l'écoute des notifications et l'écran le partagent.
 *
 * Règle clé : on n'écoute jamais pendant que l'application parle.
 * On écoute uniquement après l'annonce d'un nouveau message ou pendant une sonnerie.
 */
object Assistant {

    private const val TAG = "MonAssistantVocal"
    private const val LANG = "fr-FR"

    lateinit var appContext: Context
        private set

    private val main = Handler(Looper.getMainLooper())

    private var tts: TextToSpeech? = null
    private var ttsReady = false
    private var isSpeaking = false

    private var recognizer: SpeechRecognizer? = null
    private var listening = false

    /** Vrai quand on vient d'annoncer quelque chose et qu'on attend une commande. */
    private var expectCommand = false

    /** État affiché à l'écran. */
    val status = MutableStateFlow("Assistant arrêté.")

    /** Journal affiché à l'écran (texte reconnu, erreurs). */
    val log = MutableStateFlow<List<String>>(emptyList())

    /** L'assistant est-il démarré ? */
    var running = false

    /**
     * Vrai après « Ne lis pas » : bloque les lectures tant qu'un
     * nouveau message n'a pas relancé l'assistant.
     */
    var suppressReads = false
        private set

    private data class SpokenMessage(
        val sender: String,
        val text: String,
        val pkg: String,
        val time: Long
    )

    private val allMessages = mutableListOf<SpokenMessage>()
    private val unread = mutableListOf<SpokenMessage>()

    // ------------------------------------------------------------------ init

    fun init(context: Context) {
        appContext = context.applicationContext
        if (tts == null) initTts()
    }

    private fun initTts() {
        tts = TextToSpeech(appContext) { initStatus ->
            if (initStatus == TextToSpeech.SUCCESS) {
                val res = tts?.setLanguage(Locale.FRENCH)
                ttsReady = res != TextToSpeech.LANG_MISSING_DATA &&
                        res != TextToSpeech.LANG_NOT_SUPPORTED
                if (!ttsReady) addLog("Voix française indisponible sur cet appareil.")
            } else {
                addLog("Échec d'initialisation de la synthèse vocale.")
            }
        }
    }

    fun shutdown() {
        main.post {
            isSpeaking = false
            listening = false
            expectCommand = false
            tts?.stop()
            tts?.shutdown()
            tts = null
            ttsReady = false
            recognizer?.destroy()
            recognizer = null
        }
    }

    // ------------------------------------------------------------------ écran

    fun setStatus(text: String) {
        status.value = text
    }

    fun addLog(line: String) {
        val stamp = SimpleDateFormat("HH:mm:ss", Locale.getDefault()).format(Date())
        log.value = log.value + "$stamp  $line"
    }

    // ------------------------------------------------------------------ voix

    /**
     * Prononce [text]. Si [listenAfter] est vrai, on démarre l'écoute
     * une fois la phrase terminée (jamais pendant qu'on parle).
     */
    fun speak(text: String, listenAfter: Boolean = false) {
        main.post {
            setStatus("🔊 $text")
            addLog("Dit : « $text »")
            val engine = tts
            if (engine == null || !ttsReady) {
                if (listenAfter) startListening()
                return@post
            }
            isSpeaking = true
            engine.setOnUtteranceProgressListener(object : UtteranceProgressListener() {
                override fun onStart(utteranceId: String?) {}
                override fun onDone(utteranceId: String?) {
                    main.post {
                        isSpeaking = false
                        if (listenAfter) startListening()
                    }
                }

                @Deprecated("Compat API bas niveau")
                override fun onError(utteranceId: String?) {
                    main.post {
                        isSpeaking = false
                        if (listenAfter) startListening()
                    }
                }

                override fun onError(utteranceId: String?, errorCode: Int) {
                    main.post {
                        isSpeaking = false
                        if (listenAfter) startListening()
                    }
                }
            })
            engine.speak(text, TextToSpeech.QUEUE_FLUSH, null, "utt-${System.currentTimeMillis()}")
        }
    }

    // ------------------------------------------------------------------ écoute

    /** Démarre une écoute fr-FR, sauf si l'assistant est arrêté ou en train de parler. */
    fun startListening() {
        main.post {
            if (!running) return@post
            if (isSpeaking) return@post
            val sr = recognizer ?: SpeechRecognizer.createSpeechRecognizer(appContext).also {
                it.setRecognitionListener(recognitionListener)
                recognizer = it
            }
            val intent = RecognizerIntent().apply {
                action = RecognizerIntent.ACTION_RECOGNIZE_SPEECH
                putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
                putExtra(RecognizerIntent.EXTRA_LANGUAGE, LANG)
                putExtra(RecognizerIntent.EXTRA_LANGUAGE_PREFERENCE, LANG)
                putExtra(RecognizerIntent.EXTRA_ONLY_RETURN_LANGUAGE_PREFERENCE, LANG)
                putExtra(RecognizerIntent.EXTRA_PARTIAL_RESULTS, false)
                putExtra(RecognizerIntent.EXTRA_MAX_RESULTS, 3)
            }
            listening = true
            setStatus("🎤 J'écoute…")
            try {
                sr.startListening(intent)
            } catch (e: Exception) {
                listening = false
                addLog("Impossible d'écouter : ${e.message}")
            }
        }
    }

    private val recognitionListener = object : RecognitionListener {
        override fun onReadyForSpeech(params: Bundle?) {
            setStatus("🎤 J'écoute…")
        }

        override fun onBeginningOfSpeech() {}
        override fun onRmsChanged(rmsdB: Float) {}
        override fun onBufferReceived(buffer: ByteArray?) {}
        override fun onEndOfSpeech() {
            listening = false
        }

        override fun onError(error: Int) {
            listening = false
            val label = when (error) {
                SpeechRecognizer.ERROR_NO_MATCH -> "aucune parole reconnue"
                SpeechRecognizer.ERROR_SPEECH_TIMEOUT -> "silence"
                SpeechRecognizer.ERROR_INSUFFICIENT_PERMISSIONS -> "micro non autorisé"
                SpeechRecognizer.ERROR_NETWORK, SpeechRecognizer.ERROR_NETWORK_TIMEOUT -> "problème réseau"
                else -> "code $error"
            }
            addLog("Erreur d'écoute : $label")
            setStatus("Assistant actif. En attente.")
        }

        override fun onResults(results: Bundle?) {
            listening = false
            val list = results?.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION)
            val text = list?.firstOrNull().orEmpty()
            if (text.isBlank()) {
                addLog("Rien d'entendu.")
                setStatus("Assistant actif. En attente.")
                return
            }
            onRecognized(text)
        }

        override fun onPartialResults(partialResults: Bundle?) {}
        override fun onEvent(eventType: Int, params: Bundle?) {}
    }

    private fun onRecognized(raw: String) {
        addLog("Entendu : « $raw »")
        setStatus("Entendu : « $raw »")
        if (!expectCommand) return
        expectCommand = false
        handleCommand(raw)
    }

    // ------------------------------------------------------------------ commandes

    private fun handleCommand(raw: String) {
        val t = normalize(raw)
        when {
            // À vérifier AVANT toute commande « lis ».
            t.contains("ne lis pas") || t.contains("ne pas lire") || t.contains("pas lire") -> {
                suppressReads = true
                speak("D'accord, je ne lis rien.")
            }

            t.contains("raccroche") -> {
                CallMonitor.endCurrentCall(appContext)
            }

            t.contains("lis les messages") -> {
                if (suppressReads) speak("Je ne lis rien, comme demandé.")
                else readAllUnread()
            }

            t.contains("lis ce message") || t.contains("lis le message") ||
                    t.contains("lis le dernier message") -> {
                if (suppressReads) speak("Je ne lis rien, comme demandé.")
                else readLastMessage()
            }

            else -> {
                speak("Je n'ai pas compris. Dis « lis ce message », « lis les messages » ou « ne lis pas ».")
            }
        }
    }

    private fun readLastMessage() {
        val msg = allMessages.lastOrNull()
        if (msg == null) {
            speak("Je n'ai pas de nouveau message.")
            return
        }
        speak("De ${msg.sender}. ${msg.text}")
    }

    private fun readAllUnread() {
        if (unread.isEmpty()) {
            speak("Je n'ai pas de message non lu.")
            return
        }
        val phrase = buildString {
            append("Tu as ${unread.size} message")
            if (unread.size > 1) append("s")
            append(" non lu")
            if (unread.size > 1) append("s")
            append(". ")
            unread.forEachIndexed { index, m ->
                append("Message ${index + 1}, de ${m.sender}. ${m.text}. ")
            }
        }
        unread.clear()
        speak(phrase)
    }

    // ------------------------------------------------------------------ événements

    /** Appelé par le service d'écoute des notifications quand un message arrive. */
    fun onNewMessage(sender: String, text: String, pkg: String) {
        if (!running) return
        val msg = SpokenMessage(sender, text, pkg, System.currentTimeMillis())
        allMessages.add(msg)
        unread.add(msg)
        // Un nouveau message lève le « ne lis pas ».
        suppressReads = false
        expectCommand = true
        addLog("Nouveau message de $sender")
        speak("David, tu as un nouveau message", listenAfter = true)
    }

    /** Appelé par le suivi des appels quand le téléphone sonne. */
    fun onIncomingCall(label: String) {
        if (!running) return
        expectCommand = true
        speak("David, on t'appelle. C'est $label.", listenAfter = true)
    }

    // ------------------------------------------------------------------ outils

    private fun normalize(s: String): String =
        Normalizer.normalize(s.lowercase(Locale.FRENCH), Normalizer.Form.NFD)
            .replace("\\p{Mn}+".toRegex(), "")
            .trim()
}
```

---

## `app/src/main/java/com/david/monassistantvocal/AssistantService.kt`

```kotlin
package com.david.monassistantvocal

import android.app.Notification
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.Service
import android.content.Context
import android.content.Intent
import android.content.pm.ServiceInfo
import android.os.Build
import android.os.IBinder
import androidx.core.app.NotificationCompat
import androidx.core.app.ServiceCompat
import androidx.core.content.ContextCompat

/**
 * Service au premier plan : il garde le processus vivant (donc la voix,
 * l'écoute et le suivi des appels) même quand l'écran est éteint.
 */
class AssistantService : Service() {

    companion object {
        const val CHANNEL_ID = "mon_assistant_vocal"
        const val NOTIF_ID = 42
    }

    override fun onCreate() {
        super.onCreate()
        createChannel()
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        Assistant.init(applicationContext)
        Assistant.running = true

        val notification = buildNotification()
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            ServiceCompat.startForeground(
                this,
                NOTIF_ID,
                notification,
                ServiceInfo.FOREGROUND_SERVICE_TYPE_MICROPHONE
            )
        } else {
            startForeground(NOTIF_ID, notification)
        }

        CallMonitor.start(this)
        Assistant.setStatus("Assistant activé. J'écoute les messages et les appels.")
        Assistant.addLog("Service démarré.")
        return START_STICKY
    }

    override fun onDestroy() {
        Assistant.running = false
        CallMonitor.stop(this)
        Assistant.shutdown()
        Assistant.setStatus("Assistant arrêté.")
        Assistant.addLog("Service arrêté.")
        super.onDestroy()
    }

    override fun onBind(intent: Intent?): IBinder? = null

    private fun createChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                CHANNEL_ID,
                "Mon Assistant Vocal",
                NotificationManager.IMPORTANCE_LOW
            ).apply {
                description = "Maintient l'assistant vocal actif."
                setShowBadge(false)
            }
            val nm = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
            nm.createNotificationChannel(channel)
        }
    }

    private fun buildNotification(): Notification {
        val openApp = Intent(this, MainActivity::class.java)
        val flags = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            android.app.PendingIntent.FLAG_UPDATE_CURRENT or android.app.PendingIntent.FLAG_IMMUTABLE
        } else {
            android.app.PendingIntent.FLAG_UPDATE_CURRENT
        }
        val pi = android.app.PendingIntent.getActivity(this, 0, openApp, flags)

        return NotificationCompat.Builder(this, CHANNEL_ID)
            .setContentTitle("Mon Assistant Vocal")
            .setContentText("Assistant actif. En attente de messages et d'appels.")
            .setSmallIcon(R.drawable.ic_launcher_foreground)
            .setOngoing(true)
            .setContentIntent(pi)
            .setPriority(NotificationCompat.PRIORITY_LOW)
            .build()
    }
}
```

---

## `app/src/main/java/com/david/monassistantvocal/MessageListenerService.kt`

```kotlin
package com.david.monassistantvocal

import android.app.Notification
import android.service.notification.NotificationListenerService
import android.service.notification.StatusBarNotification

/**
 * Écoute les notifications pour repérer les nouveaux SMS et messages WhatsApp.
 * Il ne lit RIEN tout seul : il annonce seulement qu'un message est arrivé,
 * puis c'est une commande vocale de David qui déclenche la lecture.
 */
class MessageListenerService : NotificationListenerService() {

    private val smsPackages = setOf(
        "com.android.mms",
        "com.android.messaging",
        "com.google.android.apps.messaging",
        "com.samsung.android.messaging",
        "com.android.mms.service"
    )

    private val whatsappPackages = setOf(
        "com.whatsapp",
        "com.whatsapp.w4b"
    )

    override fun onNotificationPosted(sbn: StatusBarNotification?) {
        val notification = sbn?.notification ?: return
        val pkg = sbn.packageName ?: return
        if (!isMessageApp(pkg)) return

        // On ignore les résumés de groupe : ils n'apportent pas le contenu réel.
        if (notification.flags and Notification.FLAG_GROUP_SUMMARY != 0) return

        val extras = notification.extras ?: return
        val title = extras.getCharSequence(Notification.EXTRA_TITLE)?.toString()?.trim()
        val body = (
                extras.getCharSequence(Notification.EXTRA_TEXT)
                    ?: extras.getCharSequence(Notification.EXTRA_BIG_TEXT)
                )?.toString()?.trim()

        if (title.isNullOrBlank() && body.isNullOrBlank()) return

        val sender = when {
            !title.isNullOrBlank() -> title
            pkg in whatsappPackages -> "un contact WhatsApp"
            else -> "un contact"
        }
        val text = body?.takeIf { it.isNotBlank() } ?: "(message sans texte)"

        Assistant.onNewMessage(sender = sender, text = text, pkg = pkg)
    }

    override fun onListenerConnected() {
        Assistant.addLog("Accès aux notifications actif.")
    }

    override fun onListenerDisconnected() {
        Assistant.addLog("Accès aux notifications coupé.")
    }

    private fun isMessageApp(pkg: String): Boolean =
        pkg in smsPackages ||
                pkg in whatsappPackages ||
                pkg.contains("messaging", ignoreCase = true)
}
```

---

## `app/src/main/java/com/david/monassistantvocal/CallMonitor.kt`

```kotlin
package com.david.monassistantvocal

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.content.IntentFilter
import android.database.Cursor
import android.media.AudioManager
import android.net.Uri
import android.os.Build
import android.provider.CallLog
import android.provider.ContactsContract
import android.telecom.TelecomManager
import android.telephony.TelephonyManager

/**
 * Surveille l'état du téléphone :
 *  - sonnerie : baisse le volume, annonce l'appelant, écoute « Raccroche » ;
 *  - décroché / fin  : remet le volume de sonnerie normal.
 */
object CallMonitor {

    private var receiver: BroadcastReceiver? = null
    private var originalVolume = -1
    private var isRinging = false

    fun start(context: Context) {
        if (receiver != null) return
        val ctx = context.applicationContext
        val r = object : BroadcastReceiver() {
            override fun onReceive(c: Context?, intent: Intent?) {
                if (intent == null) return
                val state = intent.getStringExtra(TelephonyManager.EXTRA_STATE) ?: return
                val number = intent.getStringExtra(TelephonyManager.EXTRA_INCOMING_NUMBER)
                handleState(ctx, state, number)
            }
        }
        val filter = IntentFilter(TelephonyManager.ACTION_PHONE_STATE_CHANGED)
        ctx.registerReceiver(r, filter)
        receiver = r
        Assistant.addLog("Suivi des appels activé.")
    }

    fun stop(context: Context) {
        val ctx = context.applicationContext
        receiver?.let {
            try {
                ctx.unregisterReceiver(it)
            } catch (_: Exception) {
            }
        }
        receiver = null
        if (isRinging) {
            isRinging = false
            restoreRing(ctx)
        }
    }

    private fun handleState(context: Context, state: String, number: String?) {
        when (state) {
            TelephonyManager.EXTRA_STATE_RINGING -> {
                isRinging = true
                val incoming = number ?: queryRecentIncomingNumber(context)
                val label = resolveName(context, incoming)
                lowerRing(context)
                Assistant.addLog("Appel entrant : $label")
                Assistant.setStatus("📞 Appel entrant…")
                Assistant.onIncomingCall(label)
            }

            TelephonyManager.EXTRA_STATE_OFFHOOK,
            TelephonyManager.EXTRA_STATE_IDLE -> {
                if (isRinging) {
                    isRinging = false
                    restoreRing(context)
                }
            }
        }
    }

    /** Rejette l'appel en cours (nécessite ANSWER_PHONE_CALLS). */
    fun endCurrentCall(context: Context) {
        if (!isRinging) {
            Assistant.speak("Il n'y a pas d'appel en cours.")
            return
        }
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.P) {
            Assistant.speak("Le raccrochage demande Android 9 ou plus.")
            return
        }
        try {
            val tm = context.getSystemService(Context.TELECOM_SERVICE) as? TelecomManager
            tm?.endCall()
            Assistant.addLog("Appel rejeté.")
            Assistant.speak("J'ai raccroché.")
        } catch (e: Exception) {
            Assistant.addLog("Échec du raccrochage : ${e.message}")
            Assistant.speak("Je n'ai pas pu raccrocher.")
        }
    }

    // ------------------------------------------------------------------ volume

    private fun lowerRing(context: Context) {
        val am = context.getSystemService(Context.AUDIO_SERVICE) as AudioManager
        if (originalVolume == -1) {
            originalVolume = am.getStreamVolume(AudioManager.STREAM_RING)
        }
        val low = if (originalVolume > 1) (originalVolume / 4).coerceAtLeast(1) else 0
        am.setStreamVolume(AudioManager.STREAM_RING, low, 0)
    }

    private fun restoreRing(context: Context) {
        if (originalVolume < 0) return
        val am = context.getSystemService(Context.AUDIO_SERVICE) as AudioManager
        am.setStreamVolume(AudioManager.STREAM_RING, originalVolume, 0)
        originalVolume = -1
    }

    // ------------------------------------------------------------------ contact

    /** Résout le nom du contact ; renvoie le numéro si inconnu. */
    private fun resolveName(context: Context, number: String?): String {
        if (number.isNullOrBlank()) return "un numéro inconnu"
        try {
            val uri = Uri.withAppendedPath(
                ContactsContract.PhoneLookup.CONTENT_FILTER_URI,
                Uri.encode(number)
            )
            context.contentResolver.query(
                uri,
                arrayOf(ContactsContract.PhoneLookup.DISPLAY_NAME),
                null, null, null
            )?.use { c: Cursor ->
                if (c.moveToFirst()) {
                    val name = c.getString(0)
                    if (!name.isNullOrBlank()) return name
                }
            }
        } catch (_: Exception) {
        }
        return number
    }

    /**
     * Repli quand le numéro entrant n'est pas fourni par le système
     * (fréquent sur Android 10+) : on regarde le dernier appel entrant
     * des 90 dernières secondes dans le journal d'appels.
     */
    private fun queryRecentIncomingNumber(context: Context): String? {
        val since = System.currentTimeMillis() - 90_000
        return try {
            context.contentResolver.query(
                CallLog.Calls.CONTENT_URI,
                arrayOf(CallLog.Calls.NUMBER, CallLog.Calls.DATE),
                "${CallLog.Calls.TYPE} = ? AND ${CallLog.Calls.DATE} > ?",
                arrayOf(CallLog.Calls.INCOMING_TYPE.toString(), since.toString()),
                "${CallLog.Calls.DATE} DESC"
            )?.use { c ->
                if (c.moveToFirst()) c.getString(0) else null
            }
        } catch (_: Exception) {
            null
        }
    }
}
```

---

## `app/src/main/java/com/david/monassistantvocal/MainActivity.kt`

```kotlin
package com.david.monassistantvocal

import android.Manifest
import android.content.Context
import android.content.Intent
import android.os.Build
import android.os.Bundle
import android.provider.Settings
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.Button
import androidx.compose.material3.Card
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.unit.dp
import androidx.core.content.ContextCompat

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Assistant.init(applicationContext)
        setContent {
            MaterialTheme {
                Surface(modifier = Modifier.fillMaxSize()) {
                    AssistantScreen()
                }
            }
        }
    }
}

/** Autorisations demandées au démarrage de l'assistant. */
private fun requiredPermissions(): Array<String> = buildList {
    add(Manifest.permission.RECORD_AUDIO)
    add(Manifest.permission.READ_PHONE_STATE)
    add(Manifest.permission.READ_CALL_LOG)
    add(Manifest.permission.READ_CONTACTS)
    add(Manifest.permission.ANSWER_PHONE_CALLS)
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
        add(Manifest.permission.POST_NOTIFICATIONS)
    }
}.toTypedArray()

/** Vrai si l'application a l'autorisation d'accès aux notifications. */
private fun isNotificationAccessGranted(context: Context): Boolean {
    val enabled = Settings.Secure.getString(
        context.contentResolver,
        "enabled_notification_listeners"
    ) ?: return false
    return enabled.contains(context.packageName)
}

/** Démarre le service et, si besoin, ouvre le réglage d'accès aux notifications. */
private fun startAssistant(context: Context) {
    // 1) Service au premier plan (l'assistant continue écran éteint).
    val intent = Intent(context, AssistantService::class.java)
    ContextCompat.startForegroundService(context, intent)

    // 2) Accès aux notifications : indispensable pour repérer SMS et WhatsApp.
    if (!isNotificationAccessGranted(context)) {
        Assistant.addLog("Active « Accès aux notifications » pour Mon Assistant Vocal.")
        try {
            context.startActivity(
                Intent(Settings.ACTION_NOTIFICATION_LISTENER_SETTINGS)
                    .addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
            )
        } catch (_: Exception) {
            try {
                context.startActivity(
                    Intent(Settings.ACTION_SETTINGS)
                        .addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                )
            } catch (_: Exception) {
            }
        }
    }
}

@Composable
private fun AssistantScreen() {
    val context = LocalContext.current
    val status by Assistant.status.collectAsState()
    val log by Assistant.log.collectAsState()

    val permissionLauncher = rememberPermissionLauncher { startAssistant(context) }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .verticalScroll(rememberScrollState())
            .padding(20.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Top
    ) {
        Text("Mon Assistant Vocal", style = MaterialTheme.typography.headlineSmall)
        Spacer(Modifier.height(4.dp))
        Text("Bonjour David 👋", style = MaterialTheme.typography.bodyMedium)
        Spacer(Modifier.height(20.dp))

        Button(
            onClick = { permissionLauncher() },
            modifier = Modifier.fillMaxWidth()
        ) {
            Text("Activer l'assistant")
        }

        Spacer(Modifier.height(12.dp))

        OutlinedButton(
            onClick = {
                context.stopService(Intent(context, AssistantService::class.java))
                Assistant.running = false
                Assistant.setStatus("Assistant arrêté.")
                Assistant.addLog("Arrêt demandé depuis l'écran.")
            },
            modifier = Modifier.fillMaxWidth()
        ) {
            Text("Arrêter")
        }

        Spacer(Modifier.height(24.dp))

        Card(modifier = Modifier.fillMaxWidth()) {
            Column(Modifier.padding(16.dp)) {
                Text("État", style = MaterialTheme.typography.titleMedium)
                Spacer(Modifier.height(6.dp))
                Text(status, style = MaterialTheme.typography.bodyLarge)
            }
        }

        Spacer(Modifier.height(16.dp))

        Text(
            "Journal",
            style = MaterialTheme.typography.titleMedium,
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(Modifier.height(6.dp))
        Text(
            text = if (log.isEmpty()) "Rien pour le moment." else log.reversed().joinToString("\n"),
            fontFamily = FontFamily.Monospace,
            style = MaterialTheme.typography.bodySmall,
            modifier = Modifier.fillMaxWidth()
        )

        Spacer(Modifier.height(24.dp))
    }
}

@Composable
private fun rememberPermissionLauncher(onGranted: () -> Unit): () -> Unit {
    val launcher = androidx.activity.compose.rememberLauncherForActivityResult(
        contract = ActivityResultContracts.RequestMultiplePermissions()
    ) { _ ->
        // On démarre même si une autorisation optionnelle manque :
        // l'assistant fonctionnera pour ce qui est autorisé.
        onGranted()
    }
    return { launcher.launch(requiredPermissions()) }
}
```

---

## Fichiers `.xml` (fournis dans le dossier, à vérifier)

Ces fichiers sont présents tels quels dans l'arborescence `MonAssistantVocal/` :

- `app/src/main/AndroidManifest.xml`
- `app/src/main/res/values/strings.xml`
- `app/src/main/res/values/colors.xml`
- `app/src/main/res/values/themes.xml`
- `app/src/main/res/drawable/ic_launcher_foreground.xml`
- `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml`
