BUILD YOUR APK ONLINE WITH GITHUB ACTIONS

This project now includes a GitHub Actions workflow at:
  .github/workflows/build-apk.yml

Steps:
1. Download and extract this project ZIP.
2. Create a GitHub repository (for example, AffiliatePilotAI).
3. Upload all extracted project files and folders to the repository.
   Make sure the .github/workflows/build-apk.yml file is included.
4. Open the repository's Actions tab.
5. Select "Build AffiliatePilot APK".
6. Press "Run workflow" (or push to main to trigger the build).
7. Wait for the workflow to finish successfully.
8. Open the completed workflow run and find the Artifacts section at the bottom.
9. Download "AffiliatePilot-debug-apk.zip", extract it, and install app-debug.apk on Android.

Android may ask you to allow installing apps from your browser or file manager.
This produces a debug APK for testing/sharing. For Google Play distribution, create a
properly signed release build and review Play Store policies.

The app is currently a WebView wrapper around the bundled HTML prototype. Live AI,
product feeds, user accounts, affiliate network integrations, and cloud analytics
are not implemented yet. Never embed private AI API keys in app code.
