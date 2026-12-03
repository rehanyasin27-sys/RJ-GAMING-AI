# RJ GAMING AI — Android starter project

A first native Android prototype for OnePlus Nord N200 / Android 12.

## Included
- Dark neon gaming dashboard
- Device battery level and battery temperature (when exposed by Android)
- Basic internet connectivity status
- Floating overlay panel (requires the user to grant “Display over other apps”)
- Honest feature labels: no fabricated FPS reading or AI enemy detection

## Build an APK
1. Install Android Studio on a computer.
2. Open this folder as an existing Gradle project.
3. Let Android Studio install the Android Gradle Plugin / SDK components it requests.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the generated APK on your phone.

## Important limitations
This is an MVP source project, not a compiled/signed APK. The floating panel is a basic overlay. Android does not generally allow ordinary apps to read PUBG's true FPS, change hardware touch sampling, force performance modes, or provide RedMagic's proprietary AI Hunter capabilities. No game automation, aiming assistance, memory modification, or anti-cheat bypass is included.

Target SDK is 32 to keep the first prototype compatible with Android 12 behavior. Review and update SDK settings before publishing.

## Cloud build with GitHub Actions (phone only)
1. Create a new GitHub repository.
2. Extract this ZIP on your phone.
3. In the repository, use Add file > Upload files and upload the project contents, including the hidden `.github/workflows/build.yml` file.
4. Open the Actions tab and select "Build RJ GAMING AI APK" if it has not started automatically.
5. Wait for the run to finish, open the run, and download the `RJ-GAMING-AI-debug-APK` artifact.
6. Extract the downloaded artifact ZIP to get `app-debug.apk`, then install it.

If Android's file picker hides `.github`, use GitHub's web editor to create `.github/workflows/build.yml` and paste the workflow from this project.
