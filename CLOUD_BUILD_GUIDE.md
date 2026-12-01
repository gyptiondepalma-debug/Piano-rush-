# Piano Rush cloud-build guide (phone-only workflow)

This project is Flutter source. The included GitHub Actions workflows can build it in the cloud after you upload it to a GitHub repository.

## Build the Android APK using only your phone

1. Sign in to GitHub in your phone browser and create a **new private repository** named `piano-rush`.
2. Extract `Piano_Rush_Source_Starter.zip` on your phone (or use GitHub's web upload to add the extracted files).
3. Upload the *contents* of the project folder to the repository root. Make sure `pubspec.yaml`, `lib/`, and `.github/` are at the root.
4. Commit the files to the `main` branch.
5. Open the repository's **Actions** tab.
6. Select **Build Android APK**, then **Run workflow** (or wait for a push build).
7. When the run finishes, open it and download the artifact named `piano-rush-android-apk`.
8. Extract the artifact ZIP to get `app-release.apk`, then install it on your Android phone. Android may ask you to allow installation from your browser/file manager.

## iPhone build

The included **Build iOS app (unsigned)** workflow runs on a cloud Mac and produces an unsigned `.app` package for technical testing. It is **not an installable App Store IPA** and cannot be submitted to the App Store as-is.

For a real iPhone distribution build, the app must be signed with an Apple Developer account and provisioning profile. App Store submission also requires an App Store Connect listing and Apple's review approval. A Mac is not required if you use a hosted macOS build service, but Apple signing credentials are required.

## Current game feature status

This is an early playable prototype, not a finished commercial game:
- Opening screen with the requested `by sizzla` credit.
- Local audio file selection and playback.
- Endless four-lane tap gameplay, score, pause/restart and saved best score.
- Basic selectable color backgrounds.
- BPM slider currently controls tile timing.

**Automatic beat detection is not implemented yet.** The current prototype does not analyse the selected audio waveform; it uses the BPM setting. Custom photo backgrounds, robust rhythm analysis, accessibility/device testing, privacy disclosures, app icons, store screenshots, signing and store submission work remain before release.

## Important
Do not upload Apple signing certificates, passwords, API keys or other secrets into source files or public repositories. Use your build provider's encrypted secrets feature when configuring signed iOS builds.
