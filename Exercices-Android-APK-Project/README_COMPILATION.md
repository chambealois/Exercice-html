# Exercices — Projet Android Studio généré par HTML2APK Studio

## Option 1 : Compiler l'APK gratuitement dans le Cloud (Sans installer Android Studio)
1. Créez un dépôt sur GitHub.com et envoyez-y le contenu de ce dossier.
2. Ouvrez l'onglet "Actions" sur GitHub : le workflow ".github/workflows/build-apk.yml" va compiler votre APK automatiquement.
3. Téléchargez le fichier "app-debug.apk" généré dans les artefacts.

## Option 2 : Compiler l'APK sur votre ordinateur avec Android Studio
1. Ouvrez Android Studio -> "Open" -> Sélectionnez ce dossier.
2. Attendez la fin de la synchronisation Gradle.
3. Cliquez sur le menu : Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Votre fichier APK sera disponible dans : app/build/outputs/apk/debug/app-debug.apk
