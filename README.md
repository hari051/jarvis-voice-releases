# Jarvis Voice for Android

[**Download the latest signed APK**](https://github.com/hari051/jarvis-voice-releases/releases/latest) · Android 9 or later · ARM64

Open the latest release and choose the **Jarvis-Voice** APK under **Assets**. GitHub's source archives contain release repository files only. The application source is maintained separately.

## Updating from 2.0 or earlier

Open the signed APK and tap **Update**. Do not uninstall the existing app. Leave Google Play Protect enabled. Stop if Android blocks installation or reports a different signing identity.

## Updating from 2.1

Tap **Update** on the Jarvis home screen. When a newer stable release is available, tap **Update** again to download it and review the Android confirmation. The phone may ask for permission for this installation source. Jarvis checks the release digest, version, package and signing identity before handing the APK to Android.

## Updating from 2.2 onwards

Opening Jarvis checks for a newer stable APK in the background. **Later** dismisses the popup for this visit. **Update Now** selects the displayed version and asks Android for permission if required. The installation still needs your approval. Jarvis starts with voice OFF after installation.

No popup appears when up to date or if the check fails. The **Update** button remains available for a manual check. Keep Play Protect on.

## Your apps in 2.3

On the Jarvis home screen, tap **Apps**. Look for the name and icon, then use the **ON / OFF** radio buttons to the right. Verify an ON choice with your phone. Select **ON only** to review access. New apps start OFF. Existing 2.2 selections stay in place for matching installations.

Only apps marked ON are available to Jarvis voice commands. OFF revokes access and removes any custom spoken name. It does not close an app that is already running. The list shows launchable apps in the current profile. An ON choice does not allow reading messages or notifications.

## Privacy

This personal build uses an on-device wake detector and Android speech services, which may process commands online. The optional AI companion is disabled by default and requires separate pairing. The automatic check contacts GitHub when you open the home screen, even with voice OFF. The request contains no voice, reminders, app list, pairing data or GitHub token. The public download is available to anyone. The signing key stays outside the repositories. Do not post credentials or private information here.

Package ID · `in.hari.jarvis`  
Signing certificate SHA-256 · `0878c9cd39e6c30d6fb55834dfabc859c280a48dedf44a9183365b958150d893`
