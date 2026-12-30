# I1YOUTUBE

Builds the official [TeamNewPipe/NewPipe](https://github.com/TeamNewPipe/NewPipe) Android application through GitHub Actions.

## Build APK

1. Open **Actions**.
2. Select **Build NewPipe APK**.
3. Choose **Run workflow** (or push a commit to `main`).
4. When the workflow finishes successfully, download the APK from **Artifacts**.

The workflow checks out the upstream NewPipe source at build time. It does not modify or redistribute NewPipe source files in this repository.

## Security and signing

The GitHub Actions artifact is a build output, not an independently security-audited binary. Verify the workflow logs and compare the source revision used for the build with the upstream NewPipe repository. A locally built APK may have a different signing certificate from the official F-Droid/GitHub release and may not install as an update over an existing installation.

No signing secrets or Google account credentials are used.
