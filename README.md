# SkyLink — Application de messagerie et d'appels (PC Electron & Android Capacitor)

## Fonctionnalités incluses
- **Messagerie instantanée** : envoi de messages, émojis, pièces jointes, statuts (En ligne, Absent, Ne pas déranger, Invisible) et historique des appels.
- **Appels Audio & Vidéo (WebRTC)** : micro, caméra, minuteur, réduction de l'appel en bannière.
- **Options de partage d'écran en appel** :
  - *Partage d'écran seulement* (`video: true, audio: false`)
  - *Partage d'écran et l'audio* (`video: true, audio: true` + `desktopCapturer` natif sous Electron)
- **Bouton Conversation en appel** : panneau de chat latéral ouvrable pendant l'appel sans quitter la vidéo.
- **Connexion multi-appareils** : mode WebRTC P2P direct (Offre/Réponse) ou via le serveur WebSocket inclus (`server/signaling-server.js`).

## 1. Lancer sur PC (Electron)
```bash
npm install
npm run start:electron
```
Pour générer un installateur Windows / macOS / Linux :
```bash
npm run build:pc
```

## 2. Compiler pour Android (Capacitor)
```bash
npm install
npx cap add android
npm run android:sync
npm run android:open
```
Dans `android/app/src/main/AndroidManifest.xml`, vérifiez les permissions :
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
```

## 3. Serveur de signalisation (optionnel pour appels distants)
```bash
npm run start:server
```
Déployez-le derrière HTTPS/WSS (ex. Nginx, Render, Railway) puis saisissez l'URL `wss://...` dans **Paramètres** de l'application.
