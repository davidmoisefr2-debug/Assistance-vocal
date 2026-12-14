# Mon Assistant Vocal (Android)

Application Android native en Kotlin + Jetpack Compose, en français, pour un usage personnel.
Créée pour David.

L'application écoute les **nouveaux messages (SMS et WhatsApp)**, annonce leur arrivée,
lit les messages **uniquement sur commande vocale**, et gère les **appels entrants**
(annonce de l'appelant, baisse de la sonnerie pendant l'annonce, commande « Raccroche »).

---

> **Pour avoir l'application sur ton téléphone (APK) :** le projet doit être
> **compilé une fois**. Un APK ne se fabrique pas sans outil de compilation
> Android (Android Studio), donc prévois cette étape. Une fois compilée,
> l'installation sur le téléphone prend quelques secondes.

## 1. Comment compiler et installer

Prérequis :

- **Android Studio** (version récente, « Koala » ou plus) avec le **JDK 17**.
- Un téléphone sous **Android 9 (API 28) ou plus**.
- Le projet tel qu'il est fourni dans le dossier `MonAssistantVocal/`
  (voir la note plus bas sur les fichiers de code).

Étapes :

1. Ouvrir Android Studio → **File ▸ Open** → sélectionner le dossier `MonAssistantVocal`.
2. Laisser Gradle se synchroniser (première fois : quelques minutes).
3. Brancher le téléphone en USB (mode développeur + débogage USB activé).
4. Cliquer sur **Run ▶** pour installer et lancer l'app.

En ligne de commande (si le wrapper Gradle est présent) :

```bash
./gradlew assembleDebug     # produit app/build/outputs/apk/debug/app-debug.apk
./gradlew installDebug      # installe sur l'appareil branché
```

> **Note sur les fichiers :** la page « Fichiers » d'eesel ne fait apparaître que
> le texte, le code, les `.xml`, les documents Office et les images. Les fichiers
> `.kt` et `.kts` **n'y sont pas visibles**. Tout le code source est donc aussi
> regroupé, fichier par fichier, dans **`CODE.md`** : copie chaque bloc dans le
> fichier correspondant de ton projet Android Studio (l'arborescence est indiquée
> au début de chaque bloc). Les fichiers `.xml` (manifeste, ressources) sont, eux,
> présents tels quels dans le dossier.

---

## 2. Utilisation

### Démarrer

- Bouton **« Activer l'assistant »** : il demande les autorisations, ouvre le réglage
  **« Accès aux notifications »** (indispensable), et lance un **service au premier plan**
  qui continue de fonctionner même écran éteint.
- Bouton **« Arrêter »** : coupe le service.

### Autorisations à accorder

Au premier lancement, accorde :

| Autorisation | Pourquoi |
|---|---|
| Micro (RECORD_AUDIO) | Dirigé la reconnaissance vocale |
| Téléphone (READ_PHONE_STATE) | Détecter la sonnerie |
| Journal d'appels (READ_CALL_LOG) | Récupérer le numéro entrant |
| Contacts (READ_CONTACTS) | Afficher le nom de l'appelant |
| Répondre aux appels (ANSWER_PHONE_CALLS) | Commande « Raccroche » |
| Notifications (POST_NOTIFICATIONS) | Afficher la notification du service |
| **Accès aux notifications** (dans les réglages) | Lire SMS et WhatsApp |

L'« Accès aux notifications » s'ouvre tout seul ; il faut **activer « Mon Assistant Vocal »**
dans la liste, puis revenir à l'app.

### Commandes vocales

| Dis… | L'assistant fait… |
|---|---|
| « Lis ce message » ou « lis le message » | Annonce l'expéditeur et lit le dernier message |
| « Lis les messages » | Lit tous les messages non lus |
| « Ne lis pas » | Ne lit rien (bloque les lectures jusqu'au prochain message) |
| « Raccroche » | Rejette l'appel entrant |

L'ordre **« Ne lis pas » est toujours vérifié avant tout « lis »**.

### Déroulé

- **Nouveau message** → « David, tu as un nouveau message », puis l'assistant t'écoute
  pour une commande. Il **ne lit rien sans ton ordre**.
- **Appel entrant** → « David, on t'appelle. C'est *[nom]*. » (ou le numéro si le contact
  est inconnu), la sonnerie est **baissée pendant l'annonce**, puis l'assistant écoute
  « Raccroche ». Le volume est rétabli à la fin de l'appel.

L'écran affiche en direct **le texte reconnu** et **les erreurs** dans le journal.

---

## 3. Architecture des fichiers

```
MonAssistantVocal/
├─ settings.gradle.kts            → configuration Gradle (voir CODE.md)
├─ build.gradle.kts               → plugins racine (voir CODE.md)
├─ gradle.properties              → options Gradle (voir CODE.md)
├─ gradle/wrapper/gradle-wrapper.properties
├─ app/
│  ├─ build.gradle.kts            → dépendances Compose (voir CODE.md)
│  ├─ proguard-rules.pro
│  └─ src/main/
│     ├─ AndroidManifest.xml      → permissions + services
│     ├─ java/com/david/monassistantvocal/
│     │  ├─ AssistantApp.kt       → initialisation du moteur
│     │  ├─ MainActivity.kt       → écran Jetpack Compose
│     │  ├─ AssistantService.kt   → service au premier plan
│     │  ├─ MessageListenerService.kt → détection SMS / WhatsApp
│     │  ├─ CallMonitor.kt        → appels entrants + « Raccroche »
│     │  └─ Assistant.kt          → voix (TTS/STT) + commandes
│     └─ res/
│        ├─ values/strings.xml
│        ├─ values/colors.xml
│        ├─ values/themes.xml
│        ├─ drawable/ic_launcher_foreground.xml
│        └─ mipmap-anydpi-v26/ic_launcher.xml
```

---

## 4. Choix techniques (et ce qu'il faut savoir)

- **Voix** : `TextToSpeech` et `SpeechRecognizer` en **fr-FR**. On n'écoute **jamais**
  pendant que l'app parle : l'écoute démarre seulement après la fin de l'annonce
  (nouveau message) ou pendant la sonnerie (appel).
- **Service au premier plan** de type `microphone`, pour rester vivant écran éteint.
- **SMS / WhatsApp** : détection via `NotificationListenerService`
  (paquets SMS courants + `com.whatsapp` / `com.whatsapp.w4b`).
- **Appels** : `BroadcastReceiver` sur `ACTION_PHONE_STATE_CHANGED`.

### Limites connues (honnêtes)

1. **Numéro entrant** : depuis Android 10, le système fournit rarement le numéro entrant
   sans être l'appli téléphone par défaut. L'app tente d'abord l'extra de diffusion,
   puis **se rabat sur le journal d'appels** (dernier appel entrant des 90 dernières
   secondes). Si rien n'est trouvé, elle dit « un numéro inconnu ».
2. **Volume de la sonnerie** : il est baissé à l'annonce et **rétabli à la fin de
   l'appel** (plutôt qu'à la fin de l'annonce), pour que le micro puisse entendre
   « Raccroche » pendant que ça sonne. C'est un écart assumé par rapport à la consigne
   littérale, pour que la commande soit réellement comprise.
3. **Raccroche** (`TelecomManager.endCall()`) : nécessite Android 9+ et
   l'autorisation `ANSWER_PHONE_CALLS`. Certains constructeurs le restreignent.
4. **Reconnaissance vocale** : selon le téléphone, elle passe par le réseau et
   peut être bloquée/ralentie. Le service doit rester au premier plan.
5. **Optimisation de la batterie** : pour un fonctionnement fiable écran éteint,
   mets l'app en **« Sans restriction »** (Paramètres ▸ Batterie ▸ app).
6. **SMS via notification** : les messages lus sans notification (ex. onglet ouvert
   au moment de la réception) peuvent ne pas être détectés.
