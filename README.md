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

## YouTube opens in 2.4.2

When **Apps → YouTube** is ON and the phone is unlocked, “YouTube open panu” opens YouTube without another fingerprint or PIN prompt from Jarvis. If Jarvis is in the background, tap **Open** in its notification within 30 seconds. Other apps, YouTube searches, playback requests and first-time grants still require phone verification.

**Settings → Security & privacy → Verify each YouTube open** is OFF by default, including for existing YouTube grants. Turn it ON to restore the extra check. If voice match is OFF, someone nearby could ask Jarvis to open YouTube on your unlocked phone. Separate phone or app locks remain in effect.

## Voice setup

If the prompt is missing on an older version, use the **Update** button or install **Jarvis-Voice-2.4.2.apk** from the latest release. Choose **Update** in Android. Keep Play Protect enabled. You can ignore the JSON file. It helps the 2.4 updater when the GitHub API is unavailable. A failed check now shows a retry option. Opening Settings during a check no longer prevents a new attempt when returning to Home.

With Jarvis ON, open **Settings → Security & privacy**.

- **Set up voice match** is optional. If 2.4 kept saying “Try again” at Sample 1, update and start setup again. Verify with your phone, tap **Start**, wait for **Listening** and speak naturally for 4–5 seconds in Tamil, Thanglish or English. Each sample has a six-second window. Use your own words or the example on screen. Repeat for three samples, then tap **Test my voice** and read the six digits in English. The checker now waits across brief pauses. If it mishears the digits, the “Heard” hint refers to your previous attempt. Use the new digits when retrying. You can keep an existing profile. To remove the encrypted profile choose **Turn off & delete voice profile**. No voice samples are saved by Jarvis.
- With matching enabled, repeat the new digits in English after “Hey Jarvis” and wait for the command prompt. You can still give commands in Tamil or Thanglish. The speaker check is experimental and can make mistakes. It checks the spoken digits only. Someone else could give a command after a successful check. Granting app access still needs phone verification.
- **App lock** can require phone verification on return. **Private reminders** defaults to ON. A locked phone gives a generic reminder alert. Details can be heard nearby after unlocking while Jarvis stays ON. Unlock before giving commands.
- **On-device speech only** requires a compatible Android 12+ device with installed language data and pauses optional AI answers. GitHub update checks still use the internet.

## Your apps

On the Jarvis home screen, tap **Apps**. Look for the name and icon, then use the **ON / OFF** radio buttons to the right. Verify an ON choice with your phone. Select **ON only** to review access. New apps start OFF. Existing selections stay in place for matching installations.

Only apps marked ON are available to Jarvis voice commands. OFF revokes access and removes any custom spoken name. It does not close an app that is already running. The list shows launchable apps in the current profile. An ON choice does not allow reading messages or notifications.

## Privacy

This personal build uses an on-device wake detector and Android speech services, which may process commands online. The optional AI companion is disabled by default and requires separate pairing. The automatic check contacts GitHub when you open the home screen, even with voice OFF. The request contains no voice, reminders, app list, pairing data or GitHub token. The public download is available to anyone. The signing key stays outside the repositories. Do not post credentials or private information here.

Package ID · `in.hari.jarvis`  
Signing certificate SHA-256 · `9172ccc89e155924013b435716a8701bffefc39b3fb823f9a8b7bc690b7094f0`
