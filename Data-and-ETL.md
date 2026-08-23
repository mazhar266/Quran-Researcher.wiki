# Data & ETL

Everything the app shows comes from open datasets, reshaped once at build time by a single Python script — no runtime parsing of raw JSON, no network dependency for text content.

## Source datasets (`data/`)

| Domain | Contents |
|---|---|
| `mushaf/` | 21 script variants: Uthmani (full/simple), Imlaei, IndoPak, Nastaleeq, Digital Khatt, QPC Hafs (plain / tajweed-annotated / word-by-word), QPC V1 & V4 glyph codes, Warsh |
| `fonts/` | KFGQPC faces (Hafs V22, five qira'at, Nastaleeq, Digital Khatt) + two sets of 604 per-page mushaf fonts |
| `translation/` | EN: Sahih International (simple + footnoted), word-by-word. BN: five translations + word-by-word |
| `tafsir/` | Ten books, five per language |
| `audio/` | Two reciters: MP3 URLs + **word-level timing segments** `[word, start_ms, end_ms]` |
| `morphology/` | Root / lemma / stem at word and ayah level — 1,642 roots, 50,298 word–root links |
| `metadata/` | Surah names, ayahs, juz/hizb/rub/ruku/manzil/sajda mappings |
| `similarities/` | Similar-ayah pairs with scores and word ranges; Mutashabihat-ul-Quran phrase index |
| `info/`, `ayah_theme/` | Surah introductions, 2,512-topic ontology, thematic ayah ranges |
| `arramooz/` | Git submodule: the Arramooz Alwaseet dictionary (30,213 nouns, 10,637 verbs) |

Everything keys on `surah:ayah` (6,236 ayahs) or `surah:ayah:word` (83,668 words), which makes the datasets joinable.

> **Quirk:** most `*.json` / `*.db` entries under `data/` are actually *directories* containing the real JSON file (unzipped archives). The ETL handles this transparently.

## The pipeline (`etl/build.py`)

```bash
python3 etl/build.py              # full build → dist/
python3 etl/build.py --skip-fonts # fast run (but manifest then omits font packs)
cp dist/*.db assets/db/           # refresh what the app bundles
```

Produces 17 versioned modules in `dist/` plus a `manifest.json` (size, sha256, attribution per module):

| Module | Contents |
|---|---|
| `core.db` (~66 MB) | 8 ayah scripts, all words with tajweed spans + EN/BN glosses, 11 translation/transliteration resources, morphology, similarities, themes, topics, surah info, FTS5 index |
| `scripts_extra.db` | Warsh, Digital Khatt, V4 glyphs, word-image URLs, … |
| `tafsir_<slug>.db` × 10 | One per book, with ayah-range grouping resolved |
| `audio_<id>.db` × 2 | Per reciter: URLs + word timing segments |
| `dict_ar.db` | Arramooz with a `root_norm` column for joining against QUL roots |
| `fontpack_v1/v2.zip` | The 604 page fonts |

Key transforms:

- **Tajweed** — QPC's `<rule class=…>` markup (which mixes quoted/unquoted attributes and nests) is tokenized into plain text + `[start, end, rule]` spans, so the app never parses markup at frame time.
- **Root normalization** — hamza/alef variants are folded on both sides so QUL roots and Arramooz entries join (94% of QUL roots resolve to dictionary entries).
- **FTS5** — indexed over diacritic-stripped Arabic, English, Bangla, and transliteration.
- **`PRAGMA user_version`** is stamped so drift treats the files as already-migrated and never writes to them.

The build self-validates with **20 checks** — entity counts (114 / 6,236 / 83,668), section coverage, sajda count, unparsed-markup detection at ayah and word level, FTS spot checks, and the dictionary root join — and exits non-zero on any failure.

## Licensing & attribution

| Source | Terms |
|---|---|
| [Quranic Universal Library](https://qul.tarteel.ai) | Per-resource attribution required |
| [Arramooz](https://github.com/linuxscout/arramooz) (Taha Zerrouki) | GPL |
| KFGQPC fonts (via QUL) | Per KFGQPC terms |

Verify each resource's redistribution terms before publishing to app stores. Audio streams from `audio-cdn.tarteel.ai` at runtime.
