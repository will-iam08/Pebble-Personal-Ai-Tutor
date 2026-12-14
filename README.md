<div align="center">

<img src="./docs/assets/icon-128.png" alt="Pebble, a smiling sprout" width="80" height="80" />

# Pebble · Personal AI Study Tutor

**Keep your lecture open. Ask for a hint, try a quiz, and save the tricky parts for later.**

<a href="https://github.com/will-iam08/Pebble-Personal-Ai-Tutor/releases/download/v2.3.0/pebble-chrome-extension-v2.3.0.zip"><img src="./docs/assets/download-chrome.svg" width="300" alt="Download Pebble v2.3.0 for Chrome as a ZIP"></a><br><sub>v2.3.0 · Manual install via Load unpacked · <a href="#quick-start">Setup instructions</a> · <a href="https://github.com/will-iam08/Pebble-Personal-Ai-Tutor/releases/latest">Latest release</a></sub>

[First study session](#first-study-session) · [Features](#features) · [AI models](#supported-ai-models) · [Architecture](#architecture) · [Roadmap](#roadmap) · [Privacy](./PRIVACY.md)

<a href="./docs/assets/screenshot-1-1280x800.png"><img src="./docs/assets/screenshot-1-1280x800.png" alt="A working memory lecture on the left and Pebble’s Chrome Side Panel on the right, ready to read the page" width="100%"></a>

</div>

## What is Pebble?

Pebble is a Chrome Side Panel extension that turns a reading, PDF, screenshot, or set of notes into study material. The original stays in view while you work through questions, check a formula, or build a review deck. Your study companion, Pebble, grows as you practise.

## First study session

Try the topic in the preview above: **working memory**. After [setup](#quick-start), open a reading and select **Read Page / YT**, or paste the sample below into **Notes** and choose **Load Notes**.

<details>
<summary>Copy a sample paragraph for Notes</summary>

```text
Working memory holds information while we use it. The phonological loop
helps us keep speech sounds in mind through mental rehearsal. The
visuospatial sketchpad holds details such as shapes and locations.
The central executive directs attention between tasks.
```

</details>

1. **Chat → Socratic.** Ask: *If I repeat a phone number while looking for a pen, which part of working memory am I using? Give me a hint first.*
2. **Quiz → Generate Quiz.** Answer without looking back. Compare the explanation with your reading.
3. **Tips → Generate Tips.** Choose **Save all to FSRS Deck** to review the flashcards later. FSRS schedules each card based on how hard it was to recall.

<details>
<summary><strong>Try a flashcard here:</strong> Which part of working memory helps you rehearse the number? Click to flip.</summary>

**The phonological loop.** Silently repeating the digits keeps the sound of the number active while you find a pen.

For a brand-new card, here's when Pebble would show it again:

| Again | Hard | Good | Easy |
| :---: | :---: | :---: | :---: |
| 10 minutes | 12 hours | 3 days | 15 days |

Later intervals depend on the card's review history. [See the scheduler](./src/utils/fsrs.ts) · [Read the tests](./tests/pebble.test.ts)

</details>

## Features

[![Release](https://img.shields.io/github/v/release/will-iam08/Pebble-Personal-Ai-Tutor?color=E86A33)](https://github.com/will-iam08/Pebble-Personal-Ai-Tutor/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Chrome MV3](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)](./chrome-extension/manifest.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-React%2019-3178C6?logo=typescript&logoColor=white)](./package.json)
[![CI](https://github.com/will-iam08/Pebble-Personal-Ai-Tutor/actions/workflows/ci.yml/badge.svg)](https://github.com/will-iam08/Pebble-Personal-Ai-Tutor/actions/workflows/ci.yml)

### Multi-Source Study Reader
- **Active Tab & YouTube Transcript Extraction:** Pulls clean article/textbook content from your current Chrome tab — and automatically extracts timestamped captions when you're watching a YouTube lecture.
- **Screenshots & Diagrams (Vision):** Capture the visible browser tab in one click (in the Chrome extension), upload `.png`/`.jpg`/`.webp` images, or press `Ctrl+V` / `Cmd+V` anywhere in Pebble to study math equations, graphs, and charts.
- **Highlight-to-Ask Context Menu:** Right-click highlighted text on any webpage to **Ask Pebble** or **Save to Pebble Vocab** directly inside the Side Panel.
- **PDF & Notes Support:** Upload lecture slide PDFs directly (native PDF reading on Gemini & Claude) or paste raw study notes.

### AI Academic Study Tools
- **Socratic Tutor Mode & Learner Profiles:** Switch between **Socratic** (guided hints & diagnostic questions with a one-click *Reveal direct answer* escape hatch) and **Direct** explanations, calibrated for **High School / AP**, **Undergrad**, or **Graduate** depth.
- **LaTeX Math & Rich Markdown Rendering:** Crisp KaTeX equations (`$...$` / `$$...$$`), tables, and formatted code blocks across Summary, Quiz, Study Tips, Flashcards, Vocab, and Tutor Chat.
- **Structured Lecture Summaries:** Generates a crisp TL;DR, difficulty rating, key concepts, formulas/formal definitions, and common exam traps with tips to avoid them.
- **Interactive Quizzes & AI Grading:** Builds 5–10 multiple-choice, short-answer, or mixed questions with step-by-step explanations and conceptual grading for written responses.
- **Study Tips & Active-Recall Flashcards:** Produces tailored study strategies, mnemonics/memory hooks, and flippable flashcards with hints.
- **Grounded Tutor Chat:** Ask follow-up questions anchored directly to your loaded reading or PDF.
- **Vocabulary Bank:** Collect terms from summaries, chat, or manually; generate plain-language definitions, analogies, and memory cues; track mastered terms.
- **Study Exports:** Download summaries, tutor chats, or combined study packs as Markdown (`.md`) or plain text (`.txt`).

### Virtual Companion & Focus Tools
- **Study Companion Pet:** Earn XP and Study Treats as you study. Evolve Pebble through 4 stages (**Seedling → Sproutling → Leafkin → Scholar**), unlock accessories on the interactive pet habitat canvas, and keep Pebble fed and happy.
- **Pomodoro Timer & Focus Mode:** Built-in focus/break timer with sound effects, light/dark themes, and distraction-free focus view.
- **Daily Missions, Streaks & Analytics:** Track 7-day study time, quiz accuracy charts, daily streaks, and unlockable achievements.
- **Gentle Check-In Reminders:** Optional Chrome desktop notifications via `chrome.alarms` & `chrome.notifications`.

---

## Supported AI Models

Choose a local model or **bring your own key (BYOK)**. The extension stores your settings, keys, and deck in your browser. Cloud requests send the study material to the provider you choose. A locally running CLI can still use a cloud service. [Read the privacy policy](./PRIVACY.md).

| Provider | Cost / Tier | Native PDF Upload | Highlights |
| :--- | :--- | :---: | :--- |
| **Google Gemini** | Free tier available | Yes | Default `gemini-2.5-flash` via [Google AI Studio](https://aistudio.google.com/apikey) |
| **OpenRouter** | Free (`:free`) & paid models | No | Access `openrouter/free`, Llama 3.3, DeepSeek R1, Gemma 3, Claude, GPT |
| **Ollama / LM Studio** | 100% Free & Local | No | Private on-device models with one-click local model discovery |
| **Local CLI Bridge** | Existing subscriptions | No | Connect Claude Code (Claude Pro/Max), Codex (ChatGPT Plus/Pro), or Gemini CLI locally via `npm run bridge` |
| **OpenAI** | BYOK API key | No | `gpt-4o-mini`, `gpt-4o`, `o4-mini`, or custom model ID |
| **Anthropic Claude** | BYOK API key | Yes | Direct browser access with `claude-sonnet-4` & `claude-3-5-haiku` |
| **Local Server (`.env`)** | Web dev mode | Yes | Uses `server/index.ts` + `GEMINI_API_KEY` for local web sandbox development |

> **Ollama connection tip:** Check that Ollama is running at `http://localhost:11434/v1`. If an origin restriction blocks the connection, allow only your installed extension’s origin rather than every website.

---

## Quick Start

### Option 1: Install the Pre-Built Chrome Extension (Fastest)

1. [Download the v2.3.0 extension ZIP](https://github.com/will-iam08/Pebble-Personal-Ai-Tutor/releases/download/v2.3.0/pebble-chrome-extension-v2.3.0.zip) and unzip it. Use the folder containing `manifest.json`, not GitHub’s source archive.
2. Open Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode** (top-right toggle) → click **Load unpacked** → select the unzipped folder.
4. Open **Pebble** from the toolbar. Select **AI Key** or the gear icon, configure a [provider](#supported-ai-models), then choose **Test Connection**. You’re ready for your [first study session](#first-study-session).

### Option 2: Build the Chrome Extension from Source

**Prerequisites:** Node.js 20+.

```bash
# 1. Clone and install dependencies
git clone https://github.com/will-iam08/Pebble-Personal-Ai-Tutor.git
cd Pebble-Personal-Ai-Tutor
npm install

# 2. Build the unified React Chrome Extension into dist-extension/ (or npm run package:extension for a .zip)
npm run build:extension
```

3. Open Chrome and navigate to `chrome://extensions/`.
4. Enable **Developer mode** (top-right toggle).
5. Click **Load unpacked** and select the **`dist-extension/`** folder.
6. Click the **Pebble** toolbar icon to open the Side Panel, click **AI Key** (or the gear icon), pick a free or BYOK provider (Gemini free tier, OpenRouter, or local Ollama), and click **Test Connection**.

### Option 3: Run the Web Workspace Locally

```bash
# Optional: configure server-side Gemini key for "Local Server (.env)" mode
cp .env.example .env

# Start the Express + Vite dev server (http://localhost:3000)
npm run dev
```

You can also switch directly to any BYOK provider (Gemini, OpenRouter, Ollama, OpenAI, Claude) inside Settings even when running the web workspace.

#### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Express + Vite dev server (`http://localhost:3000`) |
| `npm run bridge` | Start Local CLI Subscription Bridge (`http://127.0.0.1:4318`) for Claude Code / Codex / Gemini CLI |
| `npm run build` | Build the production web app to `dist/` |
| `npm run build:extension` | Build the unified React Chrome Extension (MV3) to `dist-extension/` |
| `npm run build:all` | Build both web (`dist/`) and Chrome extension (`dist-extension/`) |
| `npm run package:extension` | Build and package `release/pebble-chrome-extension-v*.zip` for Chrome Web Store |
| `npm run lint` | Run TypeScript typechecking (`tsc --noEmit`) |
| `npm test` | Run unit tests (FSRS scheduler, Anki MathJax export, JSON parser) |
| `npm start` | Run the server in production mode |

---

## Architecture

Follow a flashcard through the code:

| Step | Where to look |
| :--- | :--- |
| Read the material | The [source picker](./src/components/SourceReaderBar.tsx) accepts notes and files. For an open tab, the [extension bridge](./src/utils/extensionBridge.ts) requests the page content. |
| Generate a deck | [Tutor prompts](./src/utils/tutorPrompts.ts) define the card format. [Study Tips](./src/components/StudyTipsTab.tsx) lets you flip cards and save them for review. |
| Review or export | [Deck storage](./src/utils/deckStorage.ts) checks for duplicate question text. The [scheduler](./src/utils/fsrs.ts) handles review dates and formats Anki exports. |

One shared React + TypeScript UI compiles cleanly to **both** the Chrome Side Panel extension (`dist-extension/`) and the standalone web sandbox (`dist/`):

```text
Pebble-Personal-Ai-Tutor/
├── chrome-extension/           # MV3 manifest, icons, service worker & content script
│   ├── icons/                  # Extension icons (16x16, 32x32, 48x48, 128x128)
│   ├── manifest.json           # Permissions, side panel config & provider host permissions
│   ├── background.js           # Active-tab / LMS PDF extraction bridge + check-in alarms
│   └── content.js              # Clean DOM & YouTube transcript extractor
├── docs/
│   ├── CHROME_WEB_STORE.md     # Chrome Web Store submission guide
│   └── assets/                 # Chrome Web Store listing artwork (icon, promo tile & screenshot)
├── scripts/                    # Store validation & release zip bundler (package-extension.mjs)
├── server/
│   ├── index.ts                # Optional local Express proxy (/api/tutor/*) + Vite middleware
│   └── pebble-bridge.ts        # Optional local subscription CLI bridge (claude, codex, gemini)
├── sidepanel.html              # Chrome Side Panel HTML entry (built by vite.extension.config.ts)
├── vite.extension.config.ts    # Builds unified React Side Panel + MV3 scripts into dist-extension/
├── src/                        # Shared React 19 + TypeScript + Tailwind v4 codebase
│   ├── sidepanel.tsx           # Extension entrypoint (<App mode="extension" />)
│   ├── main.tsx                # Web sandbox entrypoint (<App mode="web" />)
│   ├── components/             # Summary, Quiz, Tips, Chat, Vocab, Analytics, Settings, Pet Habitat
│   ├── utils/                  # aiClient, fsrs, tutorPrompts, extensionBridge, storage, missions
│   └── types/                  # AI provider catalog + study, pet, and quiz TypeScript models
├── tests/                      # Automated unit tests (pebble.test.ts)
├── PRIVACY.md                  # Public Privacy Policy for Chrome Web Store review
└── .github/                    # CI workflow (with .zip artifact), issue forms, and PR template
```

---

## Roadmap

### Stage 1 — Open-Source Foundation
- [x] MIT License, README, Contributing guide, Issue/PR templates, and GitHub Actions CI
- [x] Configurable model environment variable (`GEMINI_MODEL`) and repo hygiene cleanup

### Stage 2 — Unified Extension & Multi-Provider BYOK
- [x] **Unified React Chrome Extension:** Compiles the full `src/` React Side Panel directly into Manifest V3 (`dist-extension/`) with every tab, Pomodoro timer, Vocab bank, Analytics, and Pet Habitat
- [x] **Multi-Provider BYOK (Free & Paid Models):** Direct browser support for Google Gemini (free tier), OpenRouter (free & paid), Ollama / LM Studio (local & free), OpenAI, and Anthropic Claude with built-in connection testing

### Stage 3 — Academic Tutor v1 Upgrades
- [x] **Socratic Tutor Mode & Learner Profiles:** Guide students with hints and diagnostic questions before revealing answers (with one-click *Reveal direct answer*), calibrated for High School / AP, Undergrad, and Graduate depth
- [x] **LaTeX Math & Rich Markdown Rendering:** Full KaTeX math equations, tables, and formatted code blocks across Summary, Quiz, Study Tips, Flashcards, Vocab, and Chat
- [x] **Multimodal & Video Capture:** One-click tab screenshot capture & clipboard image paste (`Ctrl/Cmd+V`), YouTube lecture transcript import, and right-click Highlight-to-Ask / Save-to-Vocab context menu

### Stage 4 — FSRS Spaced Repetition, Anki Export & Subscription Bridge
- [x] **FSRS Spaced Repetition & Anki Export:** Built-in FSRS-4.5 review queue (Again / Hard / Good / Easy with live interval previews) for flashcards & vocabulary, plus one-click Anki TSV export with MathJax LaTeX support
- [x] **Optional Local CLI Subscription Bridge:** Lightweight local bridge (`npm run bridge`, inspired by T3 Code) connecting Claude Code, OpenAI Codex CLI, and Gemini CLI subscriptions safely on `127.0.0.1:4318`
- [x] **Automated Unit Tests & CI:** Node test suite (`npm test`) covering FSRS scheduling, Anki MathJax export, deck deduplication, and resilient JSON parsing

### Up Next (Community Wishlist)
- [x] **Chrome Web Store Packaging:** Extension icons (`16`/`32`/`48`/`128`), `440x280` store promo tile, [Privacy Policy](./PRIVACY.md), [Chrome Web Store Submission Guide](./docs/CHROME_WEB_STORE.md), and automated `.zip` artifact in GitHub Actions
- [ ] **Cross-Device Deck Sync:** Optional encrypted export/import or cloud sync for study decks and companion progress

---

## Contributing

<p align="center">
  <img src="./docs/assets/promo-small-440x280.png" alt="Pebble promotional artwork: the sprout companion next to a stack of cards" width="440" />
</p>

[Chrome Web Store guide](./docs/CHROME_WEB_STORE.md) · [Listing artwork](./docs/assets) · [CI builds](https://github.com/will-iam08/Pebble-Personal-Ai-Tutor/actions/workflows/ci.yml)

Contributions, bug reports, and feature ideas are welcome! Check out [CONTRIBUTING.md](./CONTRIBUTING.md) to get started, or browse open [Issues](https://github.com/will-iam08/Pebble-Personal-Ai-Tutor/issues).

---

## License

Released under the [MIT License](./LICENSE).
