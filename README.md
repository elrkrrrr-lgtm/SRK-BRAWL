# mvpBrawl Android companion UI

A native Android/Jetpack Compose recreation inspired by the supplied screenshots.

## Included
- Five tabs: Бой, Экран, Общие, АФК, Статистика
- Dark black/gray UI with white selected controls
- Local preference toggles and persistent settings
- Local AFK-style countdown timer (timer only; no game interaction)
- Training scenario selector and manually editable local statistics
- FPS preference for this app's UI only

## Important scope
This is a standalone companion/training UI. It does not read or modify Brawl Stars,
does not draw over the game, and does not automate gameplay, aiming, attacks,
dodging, movement, or account actions. Labels mentioning targeting/range are
for in-app training/reference preferences only.

## Build APK
1. Install Android Studio and JDK 17.
2. Open this project folder in Android Studio.
3. Install Android SDK Platform 35 if prompted.
4. Wait for Gradle sync.
5. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Debug APK: `app/build/outputs/apk/debug/app-debug.apk`.

Gradle plugin: Android Gradle Plugin 8.7.3; Kotlin 2.0.21.
