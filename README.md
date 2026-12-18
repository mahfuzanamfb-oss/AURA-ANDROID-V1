# AURA AI — Android V1 (Cloud Build)

This project is a non-root Android starter app for Redmi Note 17 / Android 16 / HyperOS 3.

## Important: build without Android Studio or USB

This ZIP includes a GitHub Actions workflow. GitHub's hosted runner builds the APK in the cloud, so a 4GB Windows PC does not need to run Android Studio or an emulator.

### One-time setup
1. Create/sign in to a GitHub account at https://github.com.
2. On the PC, extract this ZIP.
3. Create a new GitHub repository. For the easiest free Actions experience, choose **Public** (do not upload passwords, API keys, personal data, or private documents).
4. In the new repository, use **Add file → Upload files** and upload the contents of this extracted folder, including the hidden `.github` folder and its workflow file.
5. Commit the upload to the `main` branch.
6. Open the repository's **Actions** tab. Select **Build AURA Android APK** and press **Run workflow** if it has not started automatically.
7. Wait for the workflow to finish with a green check.
8. Open the completed workflow run, scroll to **Artifacts**, and download `aura-debug-apk`.

### Install on Redmi without USB
1. Download the APK artifact on the phone using the same GitHub account/browser, or download it on PC and transfer it using Bluetooth / Google Drive.
2. Extract the downloaded artifact ZIP if GitHub delivered it as a ZIP.
3. Tap `app-debug.apk` on the phone.
4. If Android asks, allow the browser or file manager to install unknown apps, then install AURA.
5. Open AURA and grant microphone permission.
6. Open Android Settings → Accessibility → Installed/Downloaded apps → AURA AI → enable the service.
7. Return to AURA and test the commands listed below.

### Commands in this starter
- `open settings`
- `open youtube`
- `open chrome`
- `open instagram`
- `open facebook`
- `open gmail`
- `open example.com`
- `copy hello world`
- `paste`
- `tap Search`
- `click Next`
- `scroll down`
- `scroll up`
- `back`
- `home`
- `stop`

Speech input currently requests Bangla (Bangladesh). If the installed speech provider cannot recognize Bangla, change `bn-BD` to `en-US` in `MainActivity.kt`.

## Current limitations
- This is a basic starter MVP, not a complete general-purpose AI agent.
- It does not yet contain a Cloud AI brain. The current command parser handles a small set of fixed commands. Cloud AI can be added later using a secure backend; never embed a private API key in the APK or public repository.
- “Hey AURA” is only an in-app listening flow, not a reliable always-on background wake word.
- Female TTS voice depends on installed Android voices and language support.
- Speech recognition may rely on the phone's speech service and internet connection.
- Accessibility cannot operate every app or protected screen. Paste requires a focused editable field and app support.
- Submit, delete, payment, and other consequential actions are not automated.
- Accessibility permission is powerful. Enable it only for software you trust.
