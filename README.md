# 🔥🥶 Chaud Froid — Cache-cache GPS

Jeu Android : un joueur cache un trésor, l'autre le traque au GPS.
Plus tu t'approches, plus « tu brûles » ; plus tu t'éloignes, plus « tu refroidis ».
L'écran vire du bleu glacial au rouge brûlant, avec emojis, flocons/flammes et vibrations.

## 📦 Compiler l'APK avec GitHub (sans PC / avec Termux)

1. Crée un dépôt vide sur GitHub (ex : `chaud-froid-gps`).
2. Depuis Termux, envoie ce projet :

   ```bash
   pkg install git -y
   cd ChaudFroid-GPS
   git init
   git add .
   git commit -m "Premier commit"
   git branch -M main
   git remote add origin https://github.com/TON_PSEUDO/chaud-froid-gps.git
   git push -u origin main
   ```

   (GitHub demande un *Personal Access Token* comme mot de passe :
   Settings → Developer settings → Personal access tokens.)

3. Va dans l'onglet **Actions** de ton dépôt : le build démarre tout seul.
4. Quand c'est fini (✅ vert, ~3-5 min), ouvre le job → section **Artifacts**
   → télécharge **ChaudFroid-debug-apk**.
5. Décompresse le `.zip`, installe le `.apk` sur ton téléphone
   (autorise « sources inconnues » si demandé).

## 🛰️ Permissions

L'app demande la localisation au premier lancement. Accepte-la, sinon
le jeu cherche à l'aveugle. Fonctionne mieux en extérieur (bon signal GPS).

## 🗂️ Structure

```
ChaudFroid-GPS/
├── .github/workflows/build.yml   ← compile l'APK sur GitHub
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/chaudfroid/gps/MainActivity.java
│       ├── res/                  ← icône, thème, couleurs
│       └── assets/www/index.html ← le jeu (HTML/JS)
├── build.gradle
├── settings.gradle
└── gradle.properties
```

Pour modifier le jeu, édite `app/src/main/assets/www/index.html` puis re-push :
GitHub recompile automatiquement un nouvel APK.
