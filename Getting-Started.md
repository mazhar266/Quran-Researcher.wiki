# Getting Started

## Prerequisites

- Flutter **3.44+** (stable channel) — the project uses the `RadioGroup` API introduced after 3.32
- For the optional data rebuild: Python 3

## Build & run

```bash
git clone git@github.com:mazhar266/Quran-Researcher.git
cd Quran-Researcher
flutter pub get
flutter run           # pick your device: Linux, Chrome, Android, ...
```

That's it — the prebuilt databases ship in `assets/db/`, so a plain checkout builds and runs. The first launch copies them into app storage (a few seconds, one time).

## Platform notes

### Linux

- **Audio needs libmpv**: `sudo apt install libmpv-dev` (or at least `libmpv2`), then fully restart the app. Without it the app runs normally with playback disabled, and the play button tells you what to install.
- **`cannot find -lstdc++`** during build: your clang is picking an incomplete GCC toolchain (e.g. gcc-14 installed without `libstdc++-14-dev`). The project's `linux/CMakeLists.txt` works around this automatically when gcc-13 is present; the permanent fix is `sudo apt install libstdc++-14-dev`. After any failed configure, clear the stale cache: `rm -rf build/linux`.

### Web

```bash
flutter run -d chrome
```

`web/sqlite3.wasm` and `web/drift_worker.js` are committed, so SQLite-over-WASM works out of the box. Databases are fetched once and persist in OPFS/IndexedDB. Audio streams from the Tarteel CDN (network required for first play of each ayah).

### Android / iOS / macOS / Windows

Standard Flutter builds — no extra setup. Background audio (lock-screen controls) is preconfigured for Android and iOS.

## First-run tips

- **Mushaf page mode** (book icon in the reader) extracts the 604 page fonts on first entry — a one-time pause.
- **Tafsir books** copy out of assets on first open of each book.
- Settings → **Word-by-word glosses** shows EN/BN under every word; tap any word (in any mode) for morphology and dictionary.

## Tests

```bash
python3 etl/build.py   # once — the DB tests read dist/
flutter test           # 37 tests incl. end-to-end queries against real data
```
