# NumARt

An Android math-learning app written in Kotlin with Easy, Medium and Hard levels, 3D number models and Firebase authentication.

## Technologies
- Kotlin, Gradle (Kotlin DSL), Android Studio
- Firebase Authentication & Realtime Database
- ARCore / Sceneform 3D `.glb` number models

## Firebase Database Setup
- `firebase_database_seed.json`: Ready-to-import Realtime Database seed containing 30 levels (`Easy Level`, `Medium Level`, `Hard Level` — 10 levels each) and the `Users` node.
- `firebase_database_rules.json`: Security rules granting authenticated read-only access to level data and per-user read/write access under `Users/$uid`.

## Getting started
See `SETUP.md` for the build steps and `app/google-services.json.example` for the Firebase configuration template. Never commit a real `app/google-services.json` file.

## Credits
Based on NumARt by achelmasoudi (https://github.com/achelmasoudi/NumARt), used with the original author's permission.
