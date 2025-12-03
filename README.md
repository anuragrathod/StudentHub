# README.md

# 📚 Classroom / StudentHub — Flutter App

A Flutter-based classroom management and student hub application with Firebase backend support.
The project includes classroom creation, joining, subjects, announcements, attendance (Bluetooth-based), file handling, and more.

---

## 🚀 Features

* Create & join classes
* Subject management (add, view, update)
* Announcements (Firestore-backed)
* Teacher Bluetooth attendance system
* Firebase Authentication
* Firestore & Realtime Database integration
* PDF generation & file sharing
* Local caching using Hive
* Image picker, file picker, Lottie animations
* App icons configured using `flutter_launcher_icons`
* Environment variable support using `.env`
* Clean UI with modular structure

---

## 🛠️ Tech Stack

**Frontend:** Flutter
**Backend:** Firebase (Auth, Firestore, Realtime DB, Messaging)
**Local Storage:** Hive
**State Management:** Riverpod
**Other tools:** file_picker, pdf, share_plus, logger, dio, http, image_picker

Full dependency list is available in `pubspec.yaml`.

---

## 📁 Folder Structure (High-Level)

```
lib/
 ├── classroom.dart
 ├── classpage.dart
 ├── subjects/
 ├── announcements/
 ├── bluetooth/
 ├── models/
 ├── widgets/
 ├── firebase_options.dart (generated)
assets/
 ├── images/
 ├── lotties/
 ├── keys/
.env
firebase.json
pubspec.yaml
```

---

## 🔧 Setup Instructions

### 1. Install Flutter

Download from: [https://flutter.dev/](https://flutter.dev/)

### 2. Clone the project

```sh
git clone <repository-url>
cd <project-folder>
flutter pub get
```

### 3. Firebase Setup

Add platform-specific Firebase config files:

* **Android:** `android/app/google-services.json`
* **iOS:** `ios/Runner/GoogleService-Info.plist`
* **Web:** Add Firebase configuration in `index.html` or FlutterFire auto-setup

The project expects `firebase_options.dart` to be generated.
You can generate it using:

```sh
flutterfire configure
```

### 4. Environment Variables

The project includes an `.env` file.
Create your own `.env` in the root:

```
VISION_API_KEY=your_key
GEMINI_API_KEY=your_key
```

Do **NOT** commit real keys.

Make sure `.env` is added under `assets:` in `pubspec.yaml`.

---

## 📦 Assets & Icons

Launcher icons are configured through:

```
flutter_launcher_icons.yaml
```

Generate icons:

```sh
flutter pub run flutter_launcher_icons
```

Assets include:

* `assets/images/`
* `assets/lotties/`
* `assets/keys/vision_key.json`
* `.env` file

---

## ▶️ Running the App

Start the app:

```sh
flutter run
```

Build APK:

```sh
flutter build apk --release
```

Build iOS:

```sh
flutter build ios --release
```

Build Web:

```sh
flutter build web
```

---

## ⚠️ Notes & Recommendations

### Git Ignore

Ensure the following files are NOT committed:

```
/build/
/.dart_tool/
.env
android/key.properties
assets/keys/*.json
```

### Duplicate Files

If you see duplicated plugin files, run:

```sh
flutter clean
flutter pub get
```

### Firebase Errors

If you see missing `firebase_options.dart`, re-run:

```sh
flutterfire configure
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a new branch
3. Add your changes
4. Open a Pull Request

---
