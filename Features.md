# Features

A tour of the app, pillar by pillar.

## Read

**Scripts.** Settings → Arabic script: Uthmani, Uthmani (QPC Hafs), IndoPak Nastaleeq, or Warsh. Each renders in its proper KFGQPC face. Warsh is a different riwayah with its own ayah numbering (6,214 ayahs), so it displays Arabic-only — a banner explains why translations, word-by-word, and audio hide there.

**Tajweed colors.** Settings → Tajweed colors paints all 18 QPC rule classes (qalqalah, ghunnah, the madd family, ikhfa, idgham, iqlab, …) in the standard palette. *Rule legend & toggles* shows each rule's color and lets you hide rules individually — useful when learning one rule at a time.

**Mushaf page mode.** The book icon in the reader opens the page you're on; swipe **right-to-left** like a physical mushaf through all 604 pages, rendered in the authentic QPC V1 per-page fonts with surah headers and bismillah. Jump to any page, or list the page's ayahs to hop back into the reader. Arrow keys / PageUp / PageDown turn pages on desktop and web. (Layout is justified flow; line-identical 15-line pages await QUL's layout data.)

**Translations & transliteration.** Any combination of seven translations — Sahih International (plain or with tappable footnotes) in English; five Bengali translations. Word-by-word mode puts the EN + BN gloss under every word. Four transliteration styles are in the data; the simple one is a settings toggle.

**Navigation.** Home tabs: Surahs / Juz / Bookmarks / Research. Deep links work everywhere (`/surah/2?ayah=255`, `/mushaf/302`). The floating button resumes your last-read position, saved automatically as you scroll.

**Themes.** Light, dark, a sepia "paper" mode for long sessions, and a true-black **(OLED)** mode that switches pixels off on OLED panels. In dark and OLED themes the mushaf's per-page fonts are stripped of their baked-in colour so the glyphs take the theme's text colour.

## Listen

Press ▶ on any ayah: the surah loads as a playlist for the selected reciter (Mishari Rashid al-Afasy or Mahmoud Khalil al-Husary) and plays from there, streaming from the Tarteel CDN and caching locally for offline replay.

- **Word-level highlight** — the exact word being recited lights up, in continuous text, tajweed mode, and word-by-word mode alike.
- **Memorization repeat** — the repeat button cycles *off → this ayah → range*. In range mode, set **A** and **B** at the current ayah and the passage loops.
- **Background playback** — lock-screen and notification controls on Android/iOS; on Linux desktop, audio needs system libmpv (see [Getting Started](Getting-Started#linux)).

## Understand

- **Tafsir** — the 📖 button on any ayah opens a sheet with ten books (Ibn Kathir, Ma'arif-ul-Quran, Al-Jalalayn, Tazkirul Quran, Mukhtasar in English; তাফসীর ইবনে কাসীর, আবু বকর যাকারিয়া, আহসানুল বায়ান, ফাতহুল মাজীদ, আল-মুখতাসার in Bengali). Ayahs covered together (e.g. 1:6–1:7) are labeled as such.
- **Surah introductions** — the ⓘ icon in the reader: name, revelation period, and themes of the surah.
- **Search** — full-text across Arabic (no harakat needed), English, Bangla, and transliteration, with jump-to-ayah results.

## Research

- **Tap any word** — in every reading mode — for its glosses, trilateral **root** (with corpus-wide occurrence count), lemma, stem, and the **Arramooz** classical dictionary entries for that root: verb forms, nouns with wazn and Arabic definitions.
- **Root explorer** (Research tab) — search 1,642 roots by Arabic letters or latin key; open one to see its dictionary summary and every occurrence in the Quran, each jumping to its ayah.
- **Ayah research** — the 🔬 button on any ayah:
  - *Similar ayahs* — matches scored by coverage, with the matching words highlighted.
  - *Phrases* — mutashabihat (repeated phrases) passing through this ayah.
  - *Themes* — the thematic section the ayah belongs to.
- **Mutashabihat study mode** — browse the most-repeated phrases; in a phrase's occurrence list, flip on **Study**: only the shared phrase shows, you recall the rest of each ayah, then tap to reveal. Built for hifz revision.
- **Topic ontology** — 2,512 topics with Arabic names, cross-linked descriptions (tap a link to follow), ayah chips, and subtopics.
