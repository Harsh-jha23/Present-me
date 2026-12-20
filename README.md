# Present-Me — Flutter Attendance App

A Flutter/Firebase classroom attendance app. Teachers create classes and take attendance; students join classes and track their attendance. Attendance can be taken manually or through a "smart" mode gated on the classroom hotspot and device biometrics.

> **Provenance and attribution**
>
> This repository is a **team project**, uploaded as a single "initial commit" by [Harsh Kumar (@Harsh-jha23)](https://github.com/Harsh-jha23) on 2025-05-17. The app's splash screen carries the credit **"Developed by Pravesh"**, and demo data in the code uses Pravesh Chaudhary as the sample student. The related admin frontend is **[pravesh1731/present_me_admin_frontend](https://github.com/pravesh1731/present_me_admin_frontend)** (React + Vite), whose public commit history includes commits under the names pravesh1731, praveshmindturf and JaanhviShukla.
>
> Because this repository has only one commit, **feature-level authorship is not recorded here** and this repo should not be read as a solo implementation. **License status:** no LICENSE file is included; licensing should be agreed with the team before redistribution.

## Overview

Present-Me replaces paper roll-call with a role-based mobile app:

- **Teachers** create/join classes, start attendance sessions, mark students present/absent, and export reports.
- **Students** join classes, view their attendance records and percentages.
- **Smart attendance** uses the device's hotspot SSID check and biometric authentication before a student's mark is accepted, to make proxy attendance harder.

## Features (as implemented in `lib/`)

- Splash, intro/onboarding, login, OTP login and sign-up screens
- Separate student and teacher home, profile, login and sign-up flows
- Create class / join class (student)
- Manual attendance session: select class → mark students → finalize
- Smart attendance session: hotspot SSID check, biometric confirmation (`local_auth`), student list marking
- Student attendance details with present/absent summary
- Track attendance by class and by student; records and charts (`fl_chart`, `pie_chart`)
- Export attendance reports as **PDF** and **Excel** (`pdf`, `excel`, `csv`, `path_provider`, `open_file`)
- Cloudinary image upload/delete helper
- Firebase Authentication + Cloud Firestore models for students and teachers

## Tech stack

- **App:** Flutter / Dart (SDK `^3.7.2`)
- **Backend:** Firebase Auth, Cloud Firestore (`firebase_core`, `cloud_firestore`)
- **Security/device:** `local_auth` (biometrics), `wifi_iot` + `permission_handler` + a platform MethodChannel for hotspot status/SSID, `connectivity_plus`
- **Reporting:** `pdf`, `excel`, `csv`, `path_provider`, `open_file`
- **Other:** `image_picker`, `shared_preferences`, `dio`, `http`, `intl`, `fluttertoast`, `font_awesome_flutter`, `fl_chart`, `pie_chart`

## Repository layout

```text
lib/
├── main.dart                    # App entry, Firebase initialization, splash
├── firebase_options.dart        # Generated Firebase client configuration (project present-me-e81de)
├── auth_service.dart            # Email/password sign up, sign in, sign out, verification
├── cloudinary_service.dart      # Cloudinary upload/delete helper
├── student_model.dart           # Firestore student model
├── teacher_model.dart           # Firestore teacher model
├── introScreen.dart, splash screen.dart, button.dart
├── otp login page.dart, otpVerified screen.dart
├── student login screen.dart, student sign up.dart, student home screen.dart, student profile.dart
├── teacher login screen.dart, teacher sign up.dart, teacher home screen.dart, teacher profile.dart
├── create class.dart, joined class.dart
├── manual attendance main.dart, manual attendance classes screen.dart, mark attendance student.dart
├── smart attendance main.dart, smart attendance classes.dart, mark smart attendance main.dart,
│   mark attendnace student list.dart
├── student attendance Details.dart, take attendance.dart
├── track attendace student detais.dart, track attendance student list.dart,
│   teacher track attendance classes.dart
└── records.dart, download.dart
android/  ios/  macos/  linux/  web/  windows/   # Platform shells
firebase.json
pubspec.yaml
```

## Setup

Prerequisites: Flutter (Dart SDK `^3.7.2`), a Firebase project with Authentication and Cloud Firestore enabled.

```bash
flutter pub get
flutter run
```

Firebase client files are tracked for project `present-me-e81de`:

- `android/app/google-services.json`
- `ios/Runner/GoogleService-Info.plist`
- `lib/firebase_options.dart`
- `firebase.json`

To use your own Firebase project, replace these with `flutterfire configure` output.

### Firestore rules

**No `firestore.rules` file is present in this repository.** Until rules are added and deployed, check the Firebase console's rules for the `present-me-e81de` project. Client-side role checks are not a substitute for server-side rules.

### Android hotspot channel

`lib/smart attendance main.dart` calls a platform `MethodChannel('com.example.present_me/wifi')` with `isHotspotEnabled`, hotspot SSID and open-hotspot-settings methods. The Android implementation under `android/app/src/main/kotlin/...` must be present and the app granted location/nearby-wifi permissions for smart attendance to work.

## Security notes

- `lib/cloudinary_service.dart` contains a Cloudinary cloud name and **unsigned upload preset** (`presentMe`), shared with the AgriDirect copy. Rotate or disable that preset and move to signed uploads before production.
- `lib/cloudinary_service.dart` also calls Cloudinary's `destroy` endpoint from the client for deletions; deletion requires signed credentials upstream, so verify whether this path currently works or leaks anything.
- Firebase API keys in the tracked config files are client identifiers; restrict them by package name/SHA and enable Firebase App Check.
- `print()` calls throughout log errors and user/class state to the device log.

## Known limitations

- Single-commit history; the team's development history is not preserved here.
- `lib/` is flat (36 Dart files) with inconsistent file naming (`create class.dart`, `mark attendnace student list.dart`). A feature-folder refactor is planned.
- No tests in `test/` beyond the Flutter template; no CI.
- Hotspot SSID checks rely on device permissions and can be spoofed by rooted devices or a hotspot with the same SSID; treat smart attendance as a deterrent, not proof.

## Credits

- **Pravesh Chaudhary (@pravesh1731)** — credited in the app as "Developed by Pravesh"; related admin frontend at `pravesh1731/present_me_admin_frontend`.
- Related admin frontend contributors (public commit history): pravesh1731, praveshmindturf, JaanhviShukla.
- **@Harsh-jha23** — uploaded this repository copy (2025-05-17).

## Roadmap

- Confirm team licensing and add an appropriate LICENSE.
- Refactor `lib/` into `features/`, `models/`, `services/`; adopt Riverpod consistently.
- Add Firestore security rules to the repo and deploy them.
- Remove debug prints; add error handling and logging.
- Add unit/widget tests and a CI workflow.
- Replace the unsigned Cloudinary upload with a signed backend flow.
- Add screenshots and a demo video to this README.
