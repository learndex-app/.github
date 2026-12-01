<style>
  .ld-hero {
    background: #0a0a0a;
    border: 1px solid #fbbf24;
    border-radius: 16px;
    padding: 32px 24px;
    margin-bottom: 24px;
  }
  .ld-hero img { max-width: 100%; height: auto; }
  .ld-tagline { color: #ffffff; font-size: 1.35rem; font-weight: 600; margin: 18px 0 8px; }
  .ld-sub { color: #a8a29e; max-width: 620px; margin: 0 auto 22px; line-height: 1.6; }
  .ld-btn, .ld-btn-ghost {
    display: inline-block;
    border-radius: 8px;
    padding: 9px 18px;
    font-weight: 600;
    margin: 4px;
    text-decoration: none;
  }
  .ld-btn { background: #fbbf24; color: #0a0a0a; }
  .ld-btn-ghost { border: 1px solid #57534e; color: #ffffff; }
  .ld-badges img { margin: 4px 3px; }
  .ld-stats { display: flex; flex-wrap: wrap; gap: 12px; justify-content: center; margin: 8px 0 28px; }
  .ld-stat {
    flex: 1 1 150px;
    min-width: 140px;
    background: #fffbeb;
    border: 1px solid #fcd34d;
    border-radius: 12px;
    padding: 14px 10px;
    color: #1c1917;
  }
  .ld-stat b { display: block; font-size: 1.7rem; color: #92400e; line-height: 1.2; }
  .ld-stat span { font-size: 0.85rem; }
  .ld-grid { display: flex; flex-wrap: wrap; gap: 12px; justify-content: center; }
  .ld-card {
    flex: 1 1 230px;
    min-width: 210px;
    background: #fffaf0;
    border: 1px solid #e7e5e4;
    border-radius: 12px;
    padding: 16px;
    color: #1c1917;
    text-align: left;
  }
  .ld-card h3 { margin: 0 0 8px; font-size: 1rem; color: #78350f; }
  .ld-card p { margin: 0; font-size: 0.9rem; line-height: 1.55; }
  .ld-chips { display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; }
  .ld-chip {
    display: inline-block;
    background: #f5f5f4;
    border: 1px solid #d6d3d1;
    border-radius: 999px;
    padding: 4px 12px;
    font-size: 0.85rem;
    color: #1c1917;
  }
  .ld-note { font-size: 0.9rem; opacity: 0.8; }
</style>

<div align="center">

<div class="ld-hero">
  <img src="https://raw.githubusercontent.com/learndex-app/.github/main/profile/assets/logo-full-dark.svg" width="360" alt="LearnDex" />
  <p class="ld-tagline">Learn a language one real sentence at a time.</p>
  <p class="ld-sub">Annotated real-life sentences, word-by-word detail, visible grammar and spaced repetition — in a free app that keeps your progress on your device.</p>
  <p>
    <a class="ld-btn" href="https://learndex.app/study">Start learning free</a>
    <a class="ld-btn-ghost" href="https://github.com/learndex-app/study">Explore the code</a>
  </p>
</div>

<div class="ld-badges">
  <img src="https://img.shields.io/badge/price-Free-16a34a?style=flat-square" alt="Free" />
  <img src="https://img.shields.io/badge/privacy-local--first-2563eb?style=flat-square" alt="Local-first" />
  <img src="https://img.shields.io/badge/offline-PWA-7c3aed?style=flat-square" alt="Offline PWA" />
  <img src="https://img.shields.io/badge/code%20license-AGPL--3.0-f59e0b?style=flat-square" alt="AGPL-3.0 code licence" />
  <img src="https://img.shields.io/badge/content%20license-CC%20BY--NC%204.0-f59e0b?style=flat-square" alt="CC BY-NC 4.0 content licence" />
</div>

</div>

## What is LearnDex?

LearnDex is a local-first, sentence-based language study app. Instead of multiple-choice drills and isolated word lists, it gives you real sentences: translate one yourself, reveal the natural and literal meanings, inspect every word, see the structure, then let a modern spaced-repetition scheduler decide when to bring it back.

There is no backend, no account, no ads and no subscription. Content is JSON-driven and validated at load time; your review history lives in IndexedDB on your device, separate from the content, so updating the decks never resets your progress.

<div class="ld-stats">
  <div class="ld-stat"><b>380</b><span>curated decks</span></div>
  <div class="ld-stat"><b>2,280</b><span>sentence cards</span></div>
  <div class="ld-stat"><b>10</b><span>target languages</span></div>
  <div class="ld-stat"><b>12</b><span>explanation languages</span></div>
  <div class="ld-stat"><b>A1–B2</b><span>levels per language</span></div>
  <div class="ld-stat"><b>$0</b><span>forever</span></div>
</div>

## Features

<div class="ld-grid">

<div class="ld-card">
  <h3>Sentence-first</h3>
  <p>Meaning, vocabulary and grammar are learned together in real context. Try a translation first, then reveal the answer — no quiz mechanics or streak pressure.</p>
</div>

<div class="ld-card">
  <h3>Every word explained</h3>
  <p>Tap any token for its lemma, translation, part of speech, grammatical role and morphology. Colour-coded roles make syntax visible at a glance.</p>
</div>

<div class="ld-card">
  <h3>Sentence diagrams</h3>
  <p>Subject, predicate, objects and complements are linked to the exact tokens they belong to, with short grammar notes anchored to the words that demonstrate them.</p>
</div>

<div class="ld-card">
  <h3>FSRS scheduling</h3>
  <p>A modern spaced-repetition engine (via <code>ts-fsrs</code>) computes the next review after every Again / Hard / Good / Easy rating. Due reviews always come before new cards.</p>
</div>

<div class="ld-card">
  <h3>Local-first &amp; offline</h3>
  <p>Profile, progress, logs and settings live in IndexedDB. Installable as a PWA, with an offline app shell and exportable JSON backups. No server profile to lose.</p>
</div>

<div class="ld-card">
  <h3>12 languages in every card</h3>
  <p>Translations and notes are authored in all supported explanation languages, including Arabic with full RTL support. Language roles are independent and editable.</p>
</div>

<div class="ld-card">
  <h3>Local neural pronunciation</h3>
  <p>Optional Piper voices run on-device and are cached in OPFS. Slow / Normal / Fast playback on a standard audio element — no browser speech synthesis, no network after download.</p>
</div>

<div class="ld-card">
  <h3>12 UI languages</h3>
  <p>The interface follows your main language with English fallback. Terms, Privacy, blog and every public page are localized with translated slugs and full SEO metadata.</p>
</div>

</div>

## How it works

1. **Read a real sentence** in your target language — no multiple choice, no word lists.
2. **Try, then reveal** the natural translation and a word-for-word gloss.
3. **Inspect the details** — tokens, grammar notes and the sentence diagram.
4. **Rate your recall.** FSRS schedules the next review and stores it locally.

Keyboard shortcuts keep it fast: `Space` reveals, `1` Again, `2` Hard, `3` Good, `4` Easy, `Esc` closes the word panel.

## Languages

Ten target languages, each with 38 decks at A1–B2 (scenario decks plus a *Grammar through Sentences* deck per level, six cards per deck):

<div class="ld-chips">
  <span class="ld-chip">English</span>
  <span class="ld-chip">Romanian</span>
  <span class="ld-chip">French</span>
  <span class="ld-chip">Italian</span>
  <span class="ld-chip">Spanish</span>
  <span class="ld-chip">German</span>
  <span class="ld-chip">Polish</span>
  <span class="ld-chip">Dutch</span>
  <span class="ld-chip">Finnish</span>
  <span class="ld-chip">Swedish</span>
</div>

<p class="ld-note" align="center">Explanations are authored in Romanian, English, Turkish, French, Italian, Spanish, German, Polish, Arabic, Dutch, Finnish and Swedish.</p>

## Built with

TypeScript · React 19 · Vite · Tailwind CSS · Dexie / IndexedDB · `ts-fsrs` · Zod · Piper TTS (`@mintplex-labs/piper-tts-web`) · Vitest · PWA service worker · React SSR prerender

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
