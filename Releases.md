# Releases

Releases are fully automated by GitHub Actions (`.github/workflows/release.yml`) and trigger **only** on version tags:

```bash
git tag v1.0.0
git push origin v1.0.0
```

The tag becomes the app version (`v1.0.0` → build-name `1.0.0`; the run number becomes the build number). Five platform jobs build in parallel; a final job publishes a GitHub Release with all artifacts and auto-generated notes. If any platform fails, nothing is published — no partial releases. Failed jobs can be re-run from the Actions UI without re-tagging.

## Artifacts

| Platform | Artifact | Notes |
|---|---|---|
| Linux | `…-linux-x64.tar.gz` | Extract, run `quran_app`. Audio needs `sudo apt install libmpv2` |
| Windows | `…-windows-x64.zip` | Extract, run `quran_app.exe` |
| Android | `…-android.apk` | Debug-signed by default (installable; enable "unknown sources") |
| macOS | `…-macos.zip` | Unsigned — right-click → Open on first launch |
| iOS | `…-ios-unsigned.ipa` | Unsigned: sideload via AltStore/Sideloadly, or resign with your own certificate. Direct installation requires an Apple Developer account |

## Android release signing (optional)

For a store-grade signature, add two repository secrets — the pipeline picks them up automatically:

| Secret | Content |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | `base64 -w0 your.keystore` |
| `ANDROID_KEY_PROPERTIES` | Your `key.properties` content, with `storeFile=release.keystore` |

Without them, release APKs fall back to the debug key (the gradle config handles both cases).

## Pipeline design notes

- **Flutter pinned** to 3.44.9 for reproducible builds.
- **Sparse checkout** — build jobs skip the ~700 MB raw `data/` tree; only the app directories are fetched.
- `flutter analyze` runs in the Linux job as a sanity gate for the whole release.
- `flutter test` is deliberately *not* in the release pipeline: the database tests read `dist/`, which is generated locally by the ETL and not committed.
