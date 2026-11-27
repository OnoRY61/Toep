# Toep

Toepen scoreboard (Android). L'app est une page web locale (app/src/main/assets/index.html) affichée dans une WebView.

## Obtenir l'APK

Option A, sans rien installer (GitHub) :
1. Créer un dépôt GitHub et y pousser ce dossier.
2. Onglet Actions : le workflow "Build APK" se lance tout seul.
3. Une fois terminé (environ 3 min), télécharger l'artefact "Toep-apk" : il contient app-debug.apk.

Option B, Android Studio :
1. File > Open, choisir ce dossier.
2. Build > Build App Bundle(s) / APK(s) > Build APK(s).
3. L'APK est dans app/build/outputs/apk/.

Installer : copier l'APK sur le téléphone, l'ouvrir, autoriser "Installer des applis inconnues".
