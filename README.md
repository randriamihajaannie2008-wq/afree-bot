# AFree Smart Bot (projet Android)

Projet Android Studio / Kotlin ciblant Android 11+ (donc Android 12).

## Construction de l'APK
1. Ouvrir ce dossier dans Android Studio (version récente, avec Android SDK 35).
2. Laisser Gradle synchroniser les plugins.
3. Choisir **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. L'APK debug sera créée dans `app/build/outputs/apk/debug/app-debug.apk`.

## Utilisation
1. Installer et ouvrir AFree Smart Bot.
2. Appuyer sur « Activer le service d’accessibilité » puis activer AFree Smart Bot.
3. Ouvrir AFree sur l'écran Shorts.
4. Revenir à AFree Smart Bot et appuyer sur START / STOP. (Le service doit être activé.)

## Limites importantes
- Le service s'appuie sur la capture d'écran Android et des couleurs approximatives dans la zone du cœur observée sur les captures fournies.
- La position varie selon la résolution, la densité, les barres système et les versions de AFree. Les seuils et coordonnées doivent être calibrés sur le téléphone réel.
- UNKNOWN est ignoré : le bot fait défiler sans cliquer pour réduire les faux J'aime.
- Ce prototype n'a pas été compilé ni testé sur un appareil réel dans cet environnement. Vérifier manuellement avant de le laisser fonctionner.
