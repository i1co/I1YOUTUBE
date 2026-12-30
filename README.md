# I1YOUTUBE

This repository provides a reproducible GitHub Actions build for the official [TeamNewPipe/NewPipe](https://github.com/TeamNewPipe/NewPipe) Android source.

## Build an installable APK

1. Open the **Actions** tab.
2. Select **Build NewPipe APK**.
3. Select **Run workflow** (or push a commit to `main`).
4. Open the completed run and download the `I1-NewPipe-Android-APK` artifact.

The workflow checks out the upstream NewPipe `master` branch, records the exact upstream commit in the job summary, and builds the `continuous` variant with JDK 21.

## APK signing and installation

The upstream NewPipe project configures the `continuous` variant to use the Gradle debug signing key. This produces an installable personal/testing APK. It is **not** signed with NewPipe's official release key, so it cannot update an official NewPipe installation in place. A later build may also use a different ephemeral GitHub Actions debug key.

The APK is built from upstream source without custom ad-blocking modifications or bundled third-party code. No Google account credentials or signing secrets are used.

## Security and licensing

Review the workflow and the upstream NewPipe source before installing. The artifact is a personal build, not an independently security-audited release. NewPipe is licensed under GPL-3.0-or-later; see the upstream repository for license and source notices.
