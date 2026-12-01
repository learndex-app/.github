<div align="center">

<img src="https://raw.githubusercontent.com/learndex-app/.github/main/profile/assets/logo-full-dark.svg" width="420" alt="LearnDex" />

<p align="center"><b>Learn a language one real sentence at a time.</b></p>

<p align="center">Annotated real-life sentences, word-by-word detail, visible grammar and spaced repetition — in a free app that keeps your progress on your device.</p>

<p align="center">
  <a href="https://learndex.app/study">Start learning free</a> &nbsp;·&nbsp; <a href="https://github.com/learndex-app/study">Explore the code</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/price-Free-16a34a?style=flat-square" alt="Free" />
  <img src="https://img.shields.io/badge/privacy-local--first-2563eb?style=flat-square" alt="Local-first" />
  <img src="https://img.shields.io/badge/offline-PWA-7c3aed?style=flat-square" alt="Offline PWA" />
  <img src="https://img.shields.io/badge/code%20license-AGPL--3.0-f59e0b?style=flat-square" alt="AGPL-3.0 code licence" />
  <img src="https://img.shields.io/badge/content%20license-CC%20BY--NC%204.0-f59e0b?style=flat-square" alt="CC BY-NC 4.0 content licence" />
</p>

</div>

## What is LearnDex?

LearnDex is a local-first, sentence-based language study app. Instead of multiple-choice drills and isolated word lists, it gives you real sentences: translate one yourself, reveal the natural and literal meanings, inspect every word, see the structure, then let a modern spaced-repetition scheduler decide when to bring it back.

There is no backend, no account, no ads and no subscription. Content is JSON-driven and validated at load time; your review history lives in IndexedDB on your device, separate from the content, so updating the decks never resets your progress.

| | |
|---|---|
| **380** | curated decks |
| **2,280** | sentence cards |
| **10** | target languages |
| **12** | explanation languages |
| **A1–B2** | levels per language |
| **$0** | forever |

## Features

| Feature | What it does |
|---|---|
| **Sentence-first** | Meaning, vocabulary and grammar are learned together in real context. Try a translation first, then reveal the answer — no quiz mechanics or streak pressure. |
| **Every word explained** | Tap any token for its lemma, translation, part of speech, grammatical role and morphology. Colour-coded roles make syntax visible at a glance. |
| **Sentence diagrams** | Subject, predicate, objects and complements are linked to the exact tokens they belong to, with short grammar notes anchored to the words that demonstrate them. |
| **FSRS scheduling** | A modern spaced-repetition engine (`ts-fsrs`) computes the next review after every Again / Hard / Good / Easy rating. Due reviews always come before new cards. |
| **Local-first &amp; offline** | Profile, progress, logs and settings live in IndexedDB. Installable as a PWA, with an offline app shell and exportable JSON backups. No server profile to lose. |
| **12 languages in every card** | Translations and notes are authored in all supported explanation languages, including Arabic with full RTL support. Language roles are independent and editable. |
| **Local neural pronunciation** | Optional Piper voices run on-device and are cached in OPFS. Slow / Normal / Fast playback — no browser speech synthesis, no network after download. |
| **12 UI languages** | The interface follows your main language with English fallback. Terms, Privacy, blog and every public page are localized with translated slugs and full SEO metadata. |

## How it works

1. **Read a real sentence** in your target language — no multiple choice, no word lists.
2. **Try, then reveal** the natural translation and a word-for-word gloss.
3. **Inspect the details** — tokens, grammar notes and the sentence diagram.
4. **Rate your recall.** FSRS schedules the next review and stores it locally.

Keyboard shortcuts: `Space` reveals, `1` Again, `2` Hard, `3` Good, `4` Easy, `Esc` closes the word panel.

## Languages

Ten target languages, each with 38 decks at A1–B2 (scenario decks plus a *Grammar through Sentences* deck per level, six cards per deck):

<p align="center">
  <span style="background:#f5f5f4; border:1px solid #d6d3d1; border-radius:999px; padding:3px 10px; color:#1c1917;">English</span>
  <span style="background:#f5f5f4; border:1px solid #d6d3d1; border-radius:999px; padding:3px 10px; color:#1c1917;">Romanian</span>
  <span style="background:#f5f5f4; border:1px solid #d6d3d1; border-radius:999px; padding:3px 10px; color:#1c1917;">French</span>
  <span style="background:#f5f5f4; border:1px solid #d6d3d1; border-radius:999px; padding:3px 10px; color:#1c1917;">Italian</span>
  <span style="background:#f5f5f4; border:1px solid #d6d3d1; border-radius:999px; padding:3px 10px; color:#1c1917;">Spanish</span>
  <span style="background:#f5f5f4; border:1px solid #d6d3d1; border-radius:999px; padding:3px 10px; color:#1c1917;">German</span>
  <span style="background:#f5f5f4; border:1px solid #d6d3d1; border-radius:999px; padding:3px 10px; color:#1c1917;">Polish</span>
  <span style="background:#f5f5f4; border:1px solid #d6d3d1; border-radius:999px; padding:3px 10px; color:#1c1917;">Dutch</span>
  <span style="background:#f5f5f4; border:1px solid #d6d3d1; border-radius:999px; padding:3px 10px; color:#1c1917;">Finnish</span>
  <span style="background:#f5f5f4; border:1px solid #d6d3d1; border-radius:999px; padding:3px 10px; color:#1c1917;">Swedish</span>
</p>

Explanations are authored in Romanian, English, Turkish, French, Italian, Spanish, German, Polish, Arabic, Dutch, Finnish and Swedish.

## Built with

TypeScript · React 19 · Vite · Tailwind CSS · Dexie / IndexedDB · `ts-fsrs` · Zod · Piper TTS · Vitest · PWA service worker · React SSR prerender

## Links

| | |
|---|---|
| **Website** | [learndex.app](https://learndex.app) |
| **Study app** | [learndex.app/study](https://learndex.app/study) |
| **Features** | [learndex.app/en/features](https://learndex.app/en/features) |
| **Blog** | [learndex.app/en/blog](https://learndex.app/en/blog) |
| **Pricing** | [learndex.app/en/pricing](https://learndex.app/en/pricing) |
| **Source** | [learndex-app/study](https://github.com/learndex-app/study) |
| **Terms / Privacy** | [Terms](https://learndex.app/en/terms) · [Privacy](https://learndex.app/en/privacy) |

## Contributing & licence

LearnDex is built entirely by volunteers. The application source code is licensed under [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html), while learning content is [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — free for non-commercial use with attribution to LearnDex. Third-party assets keep their own licences. Native-speaker review is welcome: the starter corpus is generated text, and a careful pass before serious study is recommended.

> A small tool for careful learners. Free to use, free to share, with no guarantee of fluency and no certificate attached.
