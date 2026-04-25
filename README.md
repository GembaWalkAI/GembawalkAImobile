# GembawalkAImobile


# GembaWalk Mobile App

React Native (Expo) mobile app for GembaWalk AI platform.

## Install APK from GitHub Releases (End Users)

Use this section when sharing the app with Android users outside the Play Store.

1. Open the latest GitHub release page for this repository.
2. Download the file that ends with `.apk`.
3. On first install, Android may ask to allow installs from unknown apps:
  - Tap Settings in the prompt.
  - Allow your browser or file manager to install apps.
4. Open the downloaded APK and tap Install.
5. Open GembaWalk and sign in with your account.

### Updating to a newer APK

1. Download the newer APK from the latest release.
2. Install it on top of the existing app (do not uninstall unless required).
3. If Android blocks the update, confirm both APKs are signed with the same key.

## OTA Updates (Expo Updates)

This app is configured for OTA updates on the `production` channel.

- The app checks for updates on launch.
- If an update is found, it is downloaded and applied on the next app restart.
- To get the latest update quickly, fully close and reopen the app while online.
- If runtime/app version changes, users must install a newer APK.

