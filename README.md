# BODY TRACKER 2027 — Native Android project

This is a native Android Java application project (not a web page or WebView wrapper).

## Build an APK
1. Install Android Studio on a computer.
2. Open this folder (`BodyTrackerAndroid`) as an existing project.
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio creates the APK under `app/build/outputs/apk/debug/app-debug.apk`.
6. Transfer the APK to the Samsung phone and install it. Android may ask to allow installation from that source.

## Current native MVP
- Native Android interface with Home, Food, Workout, Progress and More tabs.
- Local records stored on-device using SharedPreferences.
- Meal entries with calorie and macro fields; choose a meal photo from Android's document picker.
- Gym and padel session logging.
- Weight/waist check-ins and progress photo selection.
- JSON export/import through Android document picker.

## Limitations
- This environment does not have Android SDK/Gradle installed, so an APK could not be compiled here. The project source is ready for Android Studio build.
- Data is local to the device; no cloud account or sync yet. Photo references use Android document URIs; keep the original images available in device storage.
- Food-photo nutrition recognition is not implemented; nutrition values are entered manually.
- This is an MVP, not a medical device.
