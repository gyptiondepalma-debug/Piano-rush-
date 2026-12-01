# Piano Rush — starter project

A Flutter cross-platform starter for the Piano Rush endless rhythm-tile game.

## Included
- Colorful animated splash screen with the exact credit `by sizzla` at the bottom.
- Local audio file picker and playback.
- Endless four-lane tile gameplay, score, increasing speed, pause/restart and saved best score.
- Selectable background colors.
- Android and iOS Flutter project source.

## Important current limitation
The first prototype uses a BPM setting (default 120) to time tile generation. It does **not yet perform automatic beat detection** on the imported song. This is deliberately called out in the app so the prototype does not pretend to analyse music. The next development step is adding an on-device audio-analysis layer and calibrating tile timing against detected beats.

## Build requirements
Install Flutter (stable), Android Studio / Android SDK for Android, and Xcode on a Mac for iOS.

From this folder:
```bash
flutter create . --platforms=android,ios
flutter pub get
flutter run
```

Android release:
```bash
flutter build apk --release
flutter build appbundle --release
```

iOS release (requires macOS and Xcode):
```bash
flutter build ipa --release
```

Store publication also requires developer accounts, app signing, store listing assets, privacy disclosures, and review approval. The source zip is not itself a signed store-ready binary.
