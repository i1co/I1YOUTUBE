# I1YOUTUBE

This repository contains two separate Android build workflows for personal testing:

1. **NewPipe** — built from the official [TeamNewPipe/NewPipe](https://github.com/TeamNewPipe/NewPipe) source.
2. **PipePipe MWEB/SABR test build** — built from the independent [PipePipe](https://github.com/InfinityLoop1308/PipePipe) fork, which includes a YouTube SABR playback path.

## NewPipe build

1. Open **Actions**.
2. Select **Build NewPipe APK**.
3. Select **Run workflow**.
4. Download the `I1-NewPipe-Android-APK` artifact from a successful run.

The workflow checks out NewPipe's upstream `master` branch and builds its `continuous` variant.

## PipePipe MWEB/SABR test build

This is provided as an alternative because the NewPipe 0.29.3 build tested on the Samsung S23 Ultra returned HTTP 403 for every YouTube video. The upstream NewPipe issue and extractor work indicate that the YouTube playback implementation is undergoing a larger SABR/streaming integration; simply updating the Extractor dependency is not compatible with the old app API.

The PipePipe build uses the upstream `v5.7.2-beta` tag and its pinned submodules. That version configures **MWEB (SABR)** as the default YouTube playback endpoint.

1. Open **Actions**.
2. Select **Build PipePipe MWEB-SABR APK (Android 17 test)**.
3. Select **Run workflow**.
4. Download `I1-PipePipe-MWEB-SABR-Android17-arm64` from a successful run.
5. Install the APK on an ARM64 Android device and test YouTube playback.

### Important network note

MWEB/SABR may require YouTube's token-verification endpoints. If playback still fails, check DNS filtering and ensure `jnn-pa.googleapis.com` and the required Google API domains are not blocked. Do not disable device security or install a certificate to make playback work.

## Signing and installation

Both workflows create personal/debug test APKs, not official upstream release-signed APKs. They may not install as updates over official NewPipe/PipePipe releases. The PipePipe build uses a debug application ID suffix, so it can be installed separately from the normal PipePipe app.

Each artifact includes a SHA-256 file for integrity checking. A successful build confirms compilation and packaging, not successful playback on every network/device. YouTube changes its playback protocol frequently, so the APK still needs real-device testing.

## Security and licensing

The workflows build from the named upstream repositories and do not add Google account credentials or signing secrets. Review upstream source, workflow logs, and license notices before distributing binaries. NewPipe and PipePipe are open-source projects with their own licenses and release/signing policies; see each upstream repository for details.
