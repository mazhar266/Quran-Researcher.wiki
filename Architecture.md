# Architecture

## Stack

| Concern | Choice | Why |
|---|---|---|
| Database | drift over prebuilt SQLite | One query layer on all six platforms: native FFI on mobile/desktop, `sqlite3.wasm` + OPFS on web |
| State | riverpod | Small derived states (current ayah, playing word, selected script) compose cleanly |
| Navigation | go_router | Deep links matter on web: `/surah/2?ayah=255`, `/mushaf/302`, `/research/root/1217` |
| Audio | just_audio (+ just_audio_background on mobile, media_kit/libmpv on desktop) | One API, per-platform backends |
| Localization | flutter gen-l10n | English + বাংলা throughout the UI |

## Data access

The databases are **built by the ETL and never written at runtime**, so there is no drift codegen — a thin repository layer issues plain SQL via `customSelect`. Every database opens with read-only tuning (`query_only`, 256 MB `mmap_size`, 16 MiB page cache, in-memory temp store), applied once in `AppDatabase.migration.beforeOpen` so it covers every module on every platform. Measured effect: ~1.75× on the reader's query mix.

**Module loading** (`openModuleDb`):
- *Native* — assets copy to app storage on first use of each module, then open via FFI in a background isolate.
- *Web* — each database seeds from its asset on first use and persists in OPFS/IndexedDB, so module assets are fetched over the network exactly once. Effectively download-on-demand for free.

Swapping bundled assets for real CDN downloads later is a change confined to `openModuleDb`.

## Rendering pipeline highlights

- **Tajweed** — the ETL's pre-parsed spans become colored `TextSpan`s; per-rule toggles filter at render time. Word-tap recognizers survive a word being split across rule-color boundaries.
- **Audio word-sync** — a position listener maps playback time through `[word, start, end]` segments to the recited word; rebuild scope is limited to the affected ayah tile.
- **Mushaf pages** — each of the 604 pages loads its own font via `FontLoader` (extracted from the bundled zip on native, decompressed in memory on web); adjacent pages preload.
- **Footnoted translations** — `<sup foot_note>` markers parse into tappable superscripts; note text loads lazily from the `footnotes` column.

## Project layout

```
etl/build.py       raw data → versioned SQLite modules + manifest (self-validating)
data/              raw datasets (QUL export, Arramooz submodule)
assets/db/         modules the app ships
assets/fontpack_v1.zip   the 604 mushaf page fonts
lib/
  data/            db opening (native/web), repositories, settings, models
  audio/           playback controller, libmpv detection, word-timing sync
  tajweed/         rule palette + span builder
  mushaf/          page-font service, page data providers
  features/        home · reader · mushaf · search · research · settings
  l10n/            gen-l10n ARB files (en, bn)
test/              37 tests: unit, widget, golden, end-to-end vs real DBs
docs/              DEVELOPMENT_PLAN.md — phase-by-phase record of the build
.github/workflows/ tag-triggered multi-platform release pipeline
```

## Testing strategy

Beyond unit and widget tests, the suite runs **end-to-end queries against the real built databases** in `dist/` (reader payloads, script variants, FTS in three languages, tafsir group aliasing, morphology joins, dictionary lookups, phrase occurrences), plus a golden test pinning Arabic rendering with tajweed colors and highlights. The ETL's own 20 validation checks run at data-build time, so bad data fails before it ever reaches the app.
