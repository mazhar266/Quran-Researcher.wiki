# Quran Researcher

A Quran reading and **research** app for Android, iOS, Windows, macOS, Linux, and the web — fully offline, bilingual (English + বাংলা), built with Flutter.

Beyond a polished reader, it carries a research layer most Quran apps lack: word-level morphology, a root explorer over the whole corpus, a classical Arabic dictionary, similar-ayah navigation, mutashabihat study for hifz, ayah themes, and a 2,512-topic ontology.

## The four pillars

| | |
|---|---|
| 📖 **Read** | 21 script variants, tajweed coloring (18 rules, per-rule toggles), 604-page mushaf mode in authentic QPC page fonts, word-by-word EN/BN, Warsh riwayah |
| 🎧 **Listen** | Two reciters with word-level highlight following the recitation, A–B range repeat for memorization, background playback |
| 💡 **Understand** | Ten tafsir books (5 EN, 5 BN), surah introductions, full-text search in four languages/scripts |
| 🔬 **Research** | Tap-a-word morphology + dictionary, root explorer (1,642 roots), mutashabihat study mode, themes, topic ontology |

## Where to go

- **[Getting Started](Getting-Started)** — build and run on your platform
- **[Features](Features)** — a tour of everything the app does
- **[Data & ETL](Data-and-ETL)** — the datasets and the pipeline that shapes them
- **[Architecture](Architecture)** — how the app is put together
- **[Releases](Releases)** — the tag-triggered multi-platform pipeline

## Data sources

Built on the [Quranic Universal Library](https://qul.tarteel.ai) (Tarteel) and the [Arramooz](https://github.com/linuxscout/arramooz) Arabic dictionary (GPL), with KFGQPC fonts. Each resource carries its own attribution/licensing terms — see [Data & ETL](Data-and-ETL#licensing--attribution).
