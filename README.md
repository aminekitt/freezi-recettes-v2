# Freezi Recettes 2.0

Application Android Kotlin / Jetpack Compose.

## Importer le code source

Le projet Android complet doit être ajouté à la racine du dépôt (contenu du dossier `freezi_audit/` dans l'archive `freezi-recettes-v2-beta2-source.zip`, et non le dossier parent lui-même).

Le dépôt doit notamment contenir `settings.gradle.kts`, `app/`, `gradle/`, `gradlew` et `.github/workflows/android-ci.yml`.

## Validation automatique

Une fois les sources et le workflow présents, GitHub Actions exécutera `./gradlew --no-daemon :app:assembleDebug :app:testDebugUnitTest :app:lintDebug` et publiera un APK debug comme artefact si la compilation et les tests réussissent.

> Statut : dépôt initialisé ; sources Android non encore importées. Aucune compilation validée à ce stade.
