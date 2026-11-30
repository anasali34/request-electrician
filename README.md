# Request an Electrician — Android starter

Package: `com.an4s.requestelectrician`

## Included
- Native Android starter app (Kotlin)
- Firebase Email/Password registration and login
- Customer profile saved to Firestore
- Service request submission and customer request history
- White/blue interface

## Add Firebase config
Place the provided `google-services.json` in `app/google-services.json`.

## Firebase console setup
1. Authentication → Sign-in providers → enable Email/Password.
2. Firestore Database → create database.
3. Apply the rules in `firestore.rules`.
4. Add an administrator account manually in Firebase Authentication; admin features are not yet included in this first starter.
5. Google and phone sign-in providers are not yet wired into this first build; Email/Password is implemented.

## Build APK
Open this project in Android Studio, allow Gradle sync, then Build → Build Bundle(s) / APK(s) → Build APK(s).
The APK is created under `app/build/outputs/apk/debug/`.

## Important
Do not publish with test Firestore rules. Keep Firebase API keys restricted where applicable.
