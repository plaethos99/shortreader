# ShortReader — handoff

What ShortReader is, everything the app does, where the repository stands, what
was pushed last, and how to work on it. Written 2026-12-29 against commit
`d50795a` (release `shortreader-v0.1.9`).

| Read this | For |
| --- | --- |
| [1. In short](#1-in-short) | The project in one minute |
| [2. Where the repo stands](#2-where-the-repo-stands) | Last push, releases, tests, open problems, what to do next |
| [3. What the app does](#3-what-the-app-does) | Every feature, in detail |
| [4. How the code is laid out](#4-how-the-code-is-laid-out) | Which file does what |
| [5. Working on it](#5-working-on-it) | Setup, running, testing |
| [6. Building and releasing](#6-building-and-releasing) | Local builds, GitHub releases, signing |
| [7. Troubleshooting](#7-troubleshooting) | Symptoms and fixes |

---

## 1. In short

ShortReader is an ebook reader that offers every book two ways: the **original
pages**, or a **curated view** in which an AI model retells each chapter as a
scroll of short cards, about 60% of the chapter's length, with read-aloud and
pictures.

- It is built on [Readest](https://github.com/readest/readest) (AGPL-3.0,
  Next.js 16 + Tauri v2), so the original-book reader has Readest's features.
- **Readers bring their own AI key.** No key ships with the app, and there is no
  ShortReader server or account.
- **Pictures** come from Google Flow or Grok Imagine, on the reader's own
  account, by driving the site in a real window.
- It runs on Windows, macOS, Android, iOS (unsigned, for sideloading) and as a
  web app you host yourself.

---

## 2. Where the repo stands

### 2.1 The last push

**`d50795a` — "feat(feed): curated cards and Listen keep 60% of each chapter"**,
pushed to `main` on 2026-11-24 (IST) and released as `shortreader-v0.1.9`.

- The curated cards and the Listen story now keep **60%** of a chapter, up from
  40%, so nothing feels cut short.
- Cards stay about 100 words each. A chapter gets **more** cards (one per 170
  words of the chapter, was one per 250), not longer ones.
- The checks for replies that are too short, too long or copied from the book
  are unchanged; they now measure against 60%.
- Cached cards, Listen scripts and Read all recordings are **made again**, because
  the format number went up (`FEED_FORMAT` and `AUDIO_FORMAT` are both 5). For a
  reader that means new calls on their AI key for books already opened.
- Nine files changed: `cards.ts`, `audiostory.ts`, `types.ts`,
  `AudioStoryPanel.tsx`, three test files, `README.md` and `HANDOFF.md`.

Nothing has been pushed to `main` since. The only later activity on GitHub is
automated (Dependabot and scheduled jobs).

### 2.2 How it got here

The whole public history is 14 commits.

| Release | Date | What changed |
| --- | --- | --- |
| v0.1.0 | 2026-10-19 | First public version: bring-your-own-key AI, Markdown replies, new Edge voice token, pictures that wait for sign-in |
| v0.1.1 | 2026-10-19 | Flow pictures no longer get stuck after sign-in |
| v0.1.2 | 2026-10-19 | Original or curated, chosen per book; window buttons in the curated view; first Android build |
| v0.1.3 | 2026-10-19 | Android: make pictures in the Flow or Grok app and add them back |
| v0.1.4 | 2026-10-19 | Android: pictures made automatically in a window inside the app |
| v0.1.5 | 2026-10-22 | No long pause before each card is read aloud |
| v0.1.6 | 2026-10-22 | Cards default to English for any book; **Read all** |
| v0.1.7 | 2026-11-02 | Cards and Listen keep about half of each chapter, with its voice |
| v0.1.8 | 2026-11-03 | About 40%, in the model's own words, checked for copying. The iOS file was added on 2026-11-11, after `54335df` fixed that build |
| **v0.1.9** | 2026-11-24 | 60% of each chapter. **Latest** |

v0.1.9 has all five files: Windows installer, Windows portable, universal macOS
dmg, Android arm64 APK and unsigned iOS ipa. It is the first tag whose release
run passed on every platform. All releases are marked **pre-release**.

### 2.3 Health, checked 2026-12-29

| Check | Result |
| --- | --- |
| `main` against GitHub | Level, no unpushed work |
| Typecheck (`tsc --noEmit`) | Passes |
| Lint (`biome lint`) | Passes, one style note in a test |
| ShortReader's own tests (23 files) | 306 pass, 1 skipped |
| Full unit suite | 3 test files fail, all inherited; the rest pass, given the Node setting in §5.4 |
| Not checked | Rust tests, browser and device tests, and running the app itself |

### 2.4 Known problems

**In ShortReader**

1. **The Linux build doesn't compile.** `launch_image_browser` in
   `src-tauri/src/image_browser.rs:71` takes a plain `AppHandle`; Linux builds use
   the CEF runtime, so it needs `AppHandle<R>` with `R: tauri::Runtime`, like the
   commands in `dir_scanner.rs` and `cover_thumbnail.rs`. The nightly job shows the
   error. No Linux file is released, so no reader is affected.
2. **`README.md` is behind.** It says pictures on Android need a computer (not
   since v0.1.3) and leaves iOS out of the platforms and downloads. The release
   notes written by the workflow leave out Android.
3. **The app still says Readest in places**: "About Readest", "Download
   Readest", "Upgrade to Readest Premium", the web page title, and the legal and
   support links.
4. **The app reports version `0.12.8`**, Readest's, not ShortReader's.
5. **Auto-update does nothing.** The updater looks for a `latest.json` that no
   release publishes.
6. **Whole-book AI Insights read only the start of a long book**: the first
   100,000 characters for the summary and chat, 80,000 for one chapter.
7. **Leftovers in the code**: `explainText` and `translateText` in `luminaAI.ts`
   are not used by any screen, and some comments still describe the old card
   length ("about a third") or language default.

**In the GitHub setup**

8. **Readest's own workflows are still on, and mostly fail.** Nightly Readest
   runs every day and has never passed here; it needs Readest's signing keys and
   storage. Deploy to vercel, Build with Nix and PR checks have never passed
   either. Publish Docker image succeeds, and pushes a container to
   `ghcr.io/plaethos99/readest`. They bury the results that matter. §6.5 has the
   command to turn them off.
   Android E2E is different: it passed daily until 2026-11-19 and has failed
   every day since, with the emulator refusing to install the app. No commit was
   pushed around that date, so look at the GitHub runner or emulator first.
9. **Code-scanning alerts haven't been reviewed.** They are under the
   repository's **Security** tab, for maintainers only. Go through them before
   hosting the web app publicly, and keep the details out of this file.
10. **One open pull request**, #5, from Dependabot: 19 GitHub Actions updates.
11. **Readest has moved on.** This is based on Readest 0.12.8; Readest is at
    v0.12.26. Nothing has been merged from it since the fork.

### 2.5 Suggested next steps

1. Turn off the inherited workflows (§6.5).
2. Fix the Linux command signature (one line, problem 1).
3. Bring `README.md` and the release notes up to date (problem 2).
4. Decide about names and version numbers before a release that isn't marked
   pre-release (problems 3 and 4).
5. Plan a merge of newer Readest work; it gets harder the longer it waits.

---

## 3. What the app does

### 3.1 Getting a book in

- **Formats**: EPUB, PDF, MOBI, AZW, AZW3, FB2 (also zipped), CBZ, TXT,
  Markdown and HTML.
- **From**: files, a folder, drag and drop, a web page, a web novel, an RSS
  feed, OPDS catalogs, or an Audiobookshelf server.
- **Library**: covers, groups, search, reading status, recent books, refreshing
  a book's details from Google Books or Open Library, backup and restore.

### 3.2 Choosing how to read

The first time a book is opened, a screen asks **Original book** or **Curated
view**. The answer is remembered for that book on that device. The reader can
switch later: from the original with the *Curated Feed* button in the top bar,
from the curated view with **⋯ → Original book**.

The curated view needs an AI key and model. Without them it shows **Set up AI**
and a way back to the book.

### 3.3 The curated view

The first screen lists the book's chapters under three tabs: **Feed**,
**Listen** and **Read all**.

**What a card is.** Each chapter becomes a run of full-screen cards, swiped one
at a time. Read in order they cover the whole chapter. What is on a card depends
on the book's **style**, which the AI picks once per book and the reader can
change:

| Style | For | A card holds |
| --- | --- | --- |
| Story | Fiction, poetry, drama | One paragraph of narrative that continues the last card, in the book's own point of view |
| Core concepts | Technical books, textbooks | A named concept, an explanation, 2–4 key details, perhaps a short example |
| Techniques | Self-help, business advice | A named technique, why it works, steps to apply it |
| Key ideas | History, biography, essays | A named idea, argument, event or person, with the evidence |

Any card may also have:

- **a quote** from the author, on about one card in four. It is checked against
  the chapter word for word and dropped if it isn't really there;
- **a "Key insight" mark**, on about one card in eight, for the biggest moment;
- **equations**, drawn properly from LaTeX;
- **a picture**, when the reader presses *Illustrate this* (§3.7).

**How long it is.** About 60% of the chapter, in the model's own sentences.
Each reply is checked and asked for once more if it:

- has under 70% or over 130% of the words asked for;
- has more than a quarter of its words lifted from the book in runs of six or
  more;
- is in the wrong language, judged by its script;
- comes back with under half the cards expected.

The better of the two answers is kept.

**When chapters are made.** Only when needed: a chapter is retold when it is
opened, and the next one is started when the reader is within three cards of the
end. Finished chapters are kept on the device, so reopening one costs nothing. A
long chapter is split at sentence ends into parts of up to 24,000 characters,
one AI call each.

**Languages.** 31, English by default whatever language the book is in. Ten are
listed first: English, Hindi, Bengali, Telugu, Marathi, Tamil, Gujarati,
Kannada, Malayalam and Urdu. The choice is kept per book. Quotes stay in the
book's language, so they appear only when the cards are in it too. A language
is offered only if Microsoft Edge has a voice for it.

**Finding the chapters.** The book's table of contents is used when it is good.
When it is missing or broken, the app looks for chapter headings in the text
itself, drops front matter such as copyright pages, and splits oversized
chapters.

**Scanned books.** Pages that are pictures of text are read by the reader's
model, which must accept images. This happens per chapter as it is opened, and
each page is read only once.

**Read-along.** The play button reads the current card aloud, then moves to the
next one, to the end of the chapter. Speeds are 0.75×, 1×, 1.25×, 1.5× and 2×,
with a choice of narrator. Code examples are skipped and equations are spoken as
words. The next two cards' audio is fetched early, so there is no gap.

**The end of a chapter** has its own card: chapter complete, a one-line teaser
of what is left open, and a button for the next chapter.

**Look.** Five ways for text to arrive (Rise, Sentence cascade, Word bloom, Ink
sweep, Spotlight), seven backgrounds (Plain, Aurora, Breathing glow, Paper
grain, Drifting motes, Ink waves, Focus black), colours from the book's mood and
cover, and sound and vibration on or off. E-ink screens get a still version.

**Keeping your place.** The view reopens on the card where reading stopped.
Holding a card down saves it to **Highlights**, a list across all books. Days
read in a row and minutes this week are shown above the chapters; a day counts
after a minute of reading.

### 3.4 Listen

The book as an **audio story**, written to be heard rather than read: flowing
paragraphs, no headings or lists, code described in words. It keeps about 60% of
each chapter, with the same checks as the cards.

A chapter's script is written when it is first played, and the next one is
written while it plays, so the book carries on by itself. The place is
remembered by paragraph. Scripts are kept on the device.

### 3.5 Read all

Every chapter's **cards**, read as one continuous recording.

- **Prepare the whole book** retells any chapter not done yet (on the reader's
  key), then records everything into one MP3. The screen says beforehand how many
  chapters still need the AI.
- Each chapter is announced, and listed with the time it starts.
- **It keeps playing with the phone locked or the window minimised**, with
  play/pause and next/previous chapter on the lock screen or media keys. This is
  its purpose: read-along and Listen are run by the app's own page, which phones
  slow down when locked.
- Desktop and phone apps keep the recording for next time. The web app keeps it
  only until the page is closed. Changing voice, style or language means
  recording again; changing speed doesn't.

### 3.6 AI Insights

A panel about the book, opened from a book in the library, from the curated
view, or for one chapter with **Ask AI**. It has eight tabs:

| Tab | What it gives |
| --- | --- |
| Summary | Whole book: overview, takeaways, genre. Per chapter: overview, themes, key quotes, concepts, detailed breakdown |
| Chat | Questions about the book or the selected chapter |
| Converse | Four suggested questions to start a conversation |
| Audio | Reads the chapter overview or book summary aloud, or the book's opening if neither has been made |
| Mind Map | A mind map of a chosen theme, concept, scene or quote |
| Visuals | An illustration of one |
| Comic | A comic panel of one |
| Stored | Summaries and pictures made earlier for this book |

Replies are formatted (headings, lists, tables, equations). Only **Stored** is
kept: chat and chapter analyses start fresh each time the panel opens, and the
oldest stored items are dropped when browser storage fills up.

### 3.7 Pictures

Neither Google Flow nor Grok Imagine has a public API for this, so the app makes
pictures the way a person would: it opens the site in a real window, waits up to
10 minutes for the reader to sign in, types the prompt, presses generate and
collects the picture. Signing in is needed once. One picture is made at a time
per site, and if Flow shows a CAPTCHA the app stops and asks the reader to
answer it.

| Where | How |
| --- | --- |
| Windows, macOS | Opens Edge or Chrome with a separate profile |
| Web app | The same, through the web app's own server, only on the same computer |
| Android (default) | A window inside ShortReader. Google may refuse Google sign-in there; Grok works with email or X |
| Android, iOS: *I paste the prompt* | Copies the prompt, opens the Flow or Grok app or website, and the reader adds the finished picture. The only option on iOS besides a computer |
| Android, iOS: *A computer* | Uses the image bridge running on a computer on the same network |

The **image bridge** (`tools/image-bridge`) is also an MCP server, so AI agents
such as Claude Code can make pictures with it.

### 3.8 AI Keys

**Settings → AI Keys**, also in the library menu.

- **Text AI**: OpenRouter (nearly every model with one key), OpenAI, Anthropic,
  Google Gemini, xAI, DeepSeek, Groq, Mistral, Together, Ollama on the reader's
  computer, or any other OpenAI-compatible service. Key and model are kept
  separately for each. **Load models** lists what the key can use; **Test** sends
  a tiny request.
- **Answer without thinking**, on by default: faster and cheaper on reasoning
  models.
- **Pictures**: Flow or Grok Imagine, and on phones where to make them.

Keys are stored on the device and sent only to the chosen service.

> **AI Keys is not the "AI Assistant" tab.** That one is Readest's own
> chat-with-your-book feature, with its own settings (Ollama, AI Gateway or
> OpenRouter), and is off by default. The curated view, Listen, Read all and
> AI Insights use only AI Keys.

### 3.9 Reading the original book

All of this comes from Readest.

- **Layout**: pages or scrolling, one or two columns, fonts (including your
  own), margins, themes, dark mode, right-to-left and vertical text, PDF zoom,
  contrast and text reflow, webtoon mode.
- **Marking up**: highlights, notes, bookmarks, search, export to Markdown,
  importing annotations.
- **Looking things up**: Wiktionary, Wikipedia, your own dictionary files
  (StarDict, MDict, DICT, Slob, BGL), web search; translation with DeepL, Azure,
  Google or Yandex; Word Lens hints for difficult words.
- **Reading aids**: text to speech with word highlighting, a reading ruler,
  paragraph mode, speed reading (RSVP), auto-scroll, page-turn keys.
- **Audiobooks**: played beside the book, including from Audiobookshelf.
- **Sync**: WebDAV, S3, Google Drive, OneDrive, iCloud, KOReader sync,
  BookOrbit; notes to Readwise and Notion; progress to Hardcover; sending books
  between nearby devices.
- **Also**: reading statistics, app lock with a PIN or biometrics, keyboard
  shortcuts, several books side by side, screen-reader support, plugins.

`NEXT_PUBLIC_SELF_HOSTED=true` in the build unlocks what Readest charges for.

### 3.10 What leaves the device

| Data | Goes to |
| --- | --- |
| Chapter text, questions, scanned pages | The AI service the reader chose, with their key |
| Text to be read aloud | Microsoft Edge's read-aloud service |
| Picture prompts | Google Flow or Grok Imagine, on the reader's account |
| Anything after **Sign In**, plus book sharing and Send to Readest | **Readest's servers.** The Readest account, its cloud and `web.readest.com` are still the built-in defaults |
| Usage statistics | PostHog, under the key inherited from Readest, only if the reader agrees. One new user in ten is asked; the rest are opted out |

---

## 4. How the code is laid out

### 4.1 Folders

```
ShortReader/
├─ apps/
│  ├─ readest-app/                 ← THE app (Next.js front end + Tauri shell)
│  │  ├─ src/                      ← all TypeScript and React code
│  │  ├─ src-tauri/                ← Rust side of the desktop and mobile apps
│  │  │  ├─ shortreader.conf.json         ← desktop name and app id
│  │  │  ├─ shortreader.android.conf.json ← Android name
│  │  │  ├─ capabilities/          ← Tauri permissions
│  │  │  ├─ plugins/               ← native plugins (native-bridge has PictureWindow.kt)
│  │  │  └─ gen/android/           ← customised Android files kept in git
│  │  ├─ docs/DEPLOYMENT.md        ← env vars, Android, troubleshooting
│  │  └─ .env.web.example, .env.tauri.example
│  ├─ readest.koplugin/            ← Readest's KOReader plugin (inherited)
│  └─ readest-calibre-plugin/      ← Readest's Calibre plugin (inherited)
├─ packages/                       ← vendored dependencies (foliate-js, tauri, …)
├─ tools/image-bridge/             ← pictures for phones, and the MCP server
├─ docs/screenshots/               ← README pictures
└─ .github/workflows/
   └─ shortreader-release.yml      ← THE release workflow; the rest are Readest's
```

`packages/*` are ordinary files here, not git submodules, though `.gitmodules`
still lists them.

Paths below are relative to `apps/readest-app/src/`.

### 4.2 AI text

| File | What it does |
| --- | --- |
| `services/byok/providers.ts` | The list of AI services: address, dialect, key link, suggested model |
| `services/byok/aiConfig.ts` | The reader's AI settings. `resolveTextConfig()`, `textConfigProblem()`, `isTextAIConfigured()` |
| `services/llm.ts` | The one text client all of this uses: `chatText`, `chatJson`, `chatImage`, `listModels`, `testTextModel`. Speaks OpenAI's and Anthropic's formats. If a service rejects the optional extras (HTTP 400 or 422) it tries once more without them |
| `services/luminaAI.ts` | AI Insights prompts, and `generateMindMap` / `generateBookVisual` |
| `app/library/components/AiPanel.tsx` | The AI Insights panel, opened by the `show-ai-panel` event |
| `components/settings/AIKeysSettings.tsx`, `components/AIKeysDialog.tsx` | The AI Keys screen, and `showAIKeys()` to open it from anywhere |
| `components/MarkdownText.tsx`, `MathText.tsx`, `utils/mathText.ts` | Showing Markdown and equations, and turning them into speech |

### 4.3 The curated view

In `services/scrollfeed/`:

| File | What it does |
| --- | --- |
| `chapters.ts`, `structure.ts` | Finds the chapters, from the contents list or the text |
| `ocr.ts` | Reads scanned pages |
| `genre.ts` | Picks the book's style and mood |
| `language.ts`, `script.ts` | The 31 languages, and checking a reply is in the right script |
| `segments.ts` | Splits long chapters at sentence ends |
| **`generate.ts`** | The card prompts and the retry logic: `generateChapterFeed` |
| **`cards.ts`** | Length target (`RETELLING_RATIO`, `WORDS_PER_CARD`), copy and length checks (`checkRetelling`), quote check (`verifyQuote`) |
| `types.ts` | Card shape, and `FEED_FORMAT` |
| `feedCache.ts`, `store.ts` | What is reused or made again; saving to IndexedDB |
| `audiostory.ts` | Listen: prompts, checks, `AUDIO_FORMAT` |
| `bookAudio.ts`, `bookAudioPlayer.ts`, `bookAudioStore.ts` | Read all: recording, playing, keeping the file |
| `playback.ts`, `engagement.ts`, `ambience.ts`, `typography.ts` | Voices and speeds, streaks, looks, text size |

Screens are in `app/reader/components/scrollfeed/`, starting from
`ScrollFeedView.tsx`; backgrounds and text motion are in
`app/reader/components/ambience/`. The original-or-curated choice is
`services/readingMode.ts` and `app/reader/components/ReadingModeChooser.tsx`.
`FeedWindowBar.tsx` draws the window buttons on desktop, because the curated view
covers the reader's own title bar.

**If you change the prompts, the length or the card shape**, raise
`FEED_FORMAT` (cards) or `AUDIO_FORMAT` (Listen). Otherwise readers keep seeing
the old cached chapters. Raising it makes everyone's chapters again, on their
key, so group such changes together.

### 4.4 Pictures

| File | What it does |
| --- | --- |
| `services/imageBridge.ts` | What the screens call. Picks the route for this device |
| `services/imagegen/core.ts` | **The engine**: opens the site, waits for sign-in, makes the picture. Holds the page scripts `FLOW_DRIVER` and `GROK_DRIVER` |
| `services/imagegen/tauriPlatform.ts`, `nodePlatform.ts` | Running it from the desktop app, or from Node (web app and bridge) |
| `services/imagegen/androidWindow.ts` | Running it in the Android in-app window |
| `services/pictureHandoff.ts`, `components/PictureHandoffDialog.tsx` | "I paste the prompt" |
| `app/api/imagegen/route.ts` | The web app's route; refuses anything but localhost |
| `src-tauri/src/image_browser.rs` | Starts Edge or Chrome. Site addresses and ports are fixed here and must match `SITES` in `core.ts` |

**When Flow or Grok change their pages**, pictures stop working and the page
scripts in `core.ts` need updating. They find things by label, not class name.
Two traps: Flow's "New project" button has no `offsetParent`, and a `\n` inside a
comment in a page script breaks the whole script.

### 4.5 Voices

`libs/edgeTTS.ts` speaks to Microsoft's read-aloud service and
`libs/edgeTTSToken.ts` makes the token it requires, ported from
[edge-tts](https://github.com/rany2/edge-tts). If voices fail with 403,
Microsoft has probably changed the token again: compare with edge-tts's
`constants.py` and `drm.py`. `services/tts/aiSpeaker.ts` plays the curated view's
speech.

### 4.6 Where things are saved

| What | Where |
| --- | --- |
| AI keys, models, picture settings | localStorage `shortreader.ai-config` |
| Original or curated, per book | localStorage `shortreader.reading-mode` |
| AI Insights "Stored" items | localStorage `readster-ai-artifacts:<book>` |
| Cards, card pictures, Listen scripts, scanned text, places, highlights, looks, streaks | IndexedDB `readster-scrollfeed` |
| Read all recordings | App cache folder, `read-all/` |
| Flow and Grok sign-ins | A browser profile of their own: the app's data folder on desktop, `%LOCALAPPDATA%\ShortReader\image-browser` (or `~/.shortreader/image-browser`) for the web app and bridge |

The `readster-` names are from the project's earlier name. Renaming them would
lose readers' saved data.

### 4.7 Names and ids

| Where | Value |
| --- | --- |
| Desktop | `ShortReader`, `com.shortreader.app`; installs beside Readest with separate data |
| Android | `ShortReader`, `com.shortreader.app`, Android 8 or newer. The Tauri identifier stays `com.bilingify.readest`, because `MainActivity.kt` is in that package |
| Still Readest's | Rust crate `Readest`, `readest.exe`, npm package `@readest/readest-app`, version `0.12.8` |

---

## 5. Working on it

### 5.1 What you need

| Tool | Version | For |
| --- | --- | --- |
| Node.js | 22.18 or newer (GitHub uses 24) | Everything |
| pnpm | 11.1.1 (`corepack enable`) | Everything |
| Rust | stable | Desktop and mobile builds |
| Edge or Chrome | current | Pictures |
| Windows builds | Visual Studio Build Tools, "Desktop development with C++" | |
| macOS builds | Xcode Command Line Tools | |

A desktop release build uses 10–15 GB of disk under `target/`.

### 5.2 First time

```bash
git clone https://github.com/plaethos99/shortreader.git
cd shortreader
pnpm install
pnpm --filter @readest/readest-app setup-vendors
cd apps/readest-app
cp .env.web.example .env.web
cp .env.tauri.example .env.tauri
```

The env files hold no AI keys; readers enter theirs in the app.

### 5.3 Running

From `apps/readest-app`:

```bash
pnpm dev-web                                             # http://localhost:3000
pnpm tauri dev --config src-tauri/shortreader.conf.json  # desktop; first run compiles for 10–30 min
```

Both use port 3000, so run one at a time. The image bridge runs from the
repository root:

```bash
node tools/image-bridge/bridge.mjs          # for phones, port 7531
node tools/image-bridge/bridge.mjs --mcp    # as an MCP server
```

To let a phone reach it, set `SHORTREADER_BRIDGE_HOST=0.0.0.0` and a
`SHORTREADER_BRIDGE_TOKEN`; see its [README](tools/image-bridge/README.md).

### 5.4 Checking

```bash
node_modules/.bin/dotenv -e .env -- node_modules/.bin/vitest run <paths>
node_modules/.bin/tsc --noEmit
pnpm lint
pnpm test:rust
```

ShortReader's own tests, in `src/__tests__/`: `services/scrollfeed-*`, `llm`,
`lumina-ai`, `imagegen-core`, `image-bridge`, `utils/mathText` and
`libs/edge-tts-token`. All of these should pass.

**On a newer Node, switch off its web storage first.** Under Node 26 the full
suite shows 55 failing files, nearly all with "Cannot read properties of
undefined (reading 'getItem')" or `'clear'`. Nothing is wrong with the code:
Node's own `localStorage` gets in the way of the test browser's. This fixes 52
of the 55:

```bash
export NODE_OPTIONS=--no-experimental-webstorage
```

The three that still fail are inherited: `edgeTTS-audio-data` and
`edgeTTS-word-boundaries` call an address that doesn't exist, and
`share-extension-activation-rule` needs the iOS project, which isn't in the
repository. The full suite is about 1,050 files and takes around 10 minutes.

### 5.5 House rules

- Never commit keys, keystores or `keystore.properties`.
- Stage files by name, not `git add -A`.
- Format only the files you changed. On Windows, `biome format --write` on a
  folder rewrites line endings in hundreds of files.
- Use only public-domain books in screenshots and tests (*Alice's Adventures in
  Wonderland*).
- Release from GitHub Actions, not from a local build.

---

## 6. Building and releasing

### 6.1 Make a release

```bash
git checkout main && git pull
git tag shortreader-v0.1.10
git push origin shortreader-v0.1.10
```

Any tag starting with `shortreader-v` works. Or use **Actions → Release
ShortReader → Run workflow** and enter a tag. It takes about 55 minutes.

`.github/workflows/shortreader-release.yml` creates a pre-release, then builds in
parallel and uploads:

| Job | File |
| --- | --- |
| Windows | `ShortReader_<tag>_x64-setup.exe`, `ShortReader_<tag>_x64-portable.exe` |
| macOS | `ShortReader_<tag>_universal.dmg` |
| iOS | `ShortReader_<tag>_unsigned.ipa` |
| Android | `ShortReader_<tag>_arm64.apk` |

If one job fails, re-run it from the Actions page; uploads replace the old file.
The tag is only the release's name. The version shown in the app comes from
`apps/readest-app/package.json`.

### 6.2 What readers run into

- **Windows** warns "Unknown publisher". Fixing that needs a code-signing
  certificate.
- **macOS** blocks the first open until `xattr -cr /Applications/ShortReader.app`
  is run. Fixing that needs an Apple Developer ID and notarization.
- **iOS** needs Sideloadly or AltStore, which sign the app with the reader's own
  Apple ID.

### 6.3 Android signing key

Android installs an update only if it is signed with the same key as the
installed app. The key is in the repository secrets `ANDROID_KEY_BASE64`,
`ANDROID_KEY_ALIAS` and `ANDROID_KEY_PASSWORD`, and the owner has a private
backup. **If it is lost, no one can update; they must uninstall first.** Never
replace it unless it is lost or leaked.

Signer SHA-256, to check with `apksigner verify --print-certs <apk>`:
`D0:86:79:D3:59:43:2C:8B:D4:F5:D0:6F:94:9C:46:44:57:48:D3:CF:AA:70:0F:67:44:37:87:41:DF:58:36:2E`

If the secrets are missing, the job signs with a throwaway key: that APK
installs, but can't update an earlier one.

### 6.4 Building on your own computer

From `apps/readest-app`.

```bash
# Web
pnpm build-web && pnpm start-web

# Windows installer → ../../target/x86_64-pc-windows-msvc/release/bundle/nsis/
pnpm tauri build --target x86_64-pc-windows-msvc --bundles nsis --config src-tauri/shortreader.conf.json

# macOS → ../../target/universal-apple-darwin/release/bundle/dmg/
rustup target add aarch64-apple-darwin x86_64-apple-darwin
pnpm tauri build --target universal-apple-darwin --bundles dmg \
  --config src-tauri/shortreader.conf.json \
  --config '{"bundle":{"macOS":{"signingIdentity":"-"}}}'
```

For the Windows portable app, add `NEXT_PUBLIC_PORTABLE_APP=true` to
`.env.tauri`, build with `--no-bundle` instead of `--bundles nsis`, and take the
line out again afterwards.

**Android** needs the Android SDK, NDK 28.2.13676358, Java 17 and `rustup target
add aarch64-linux-android`. The project is generated, then our files are put back
over it:

```bash
cp src-tauri/shortreader.android.conf.json src-tauri/tauri.android.conf.json
rm -rf src-tauri/gen/android
pnpm tauri android init --ci
git checkout -- src-tauri/gen/android
```

Then put `keystore.properties` (`keyAlias=`, `password=`, `storeFile=`) in
`src-tauri/gen/android/` and run `pnpm build-android`. More in
[DEPLOYMENT.md](apps/readest-app/docs/DEPLOYMENT.md).

### 6.5 Turning off Readest's workflows

This leaves **Release ShortReader**, CodeQL, Scorecard and Dependabot on. It can
be undone with `gh workflow enable`.

```bash
for w in "Deploy to vercel on merge" "PR checks" "Build with Nix" "Publish Docker image" \
         "Nightly Readest" "Release Readest" "Upload Release Assets to R2" "Try Linux AppImage" \
         "Android E2E (CDP)" "Check Nix Dependency Hashes" "Update Nix Dependencies"; do
  gh workflow disable "$w" --repo plaethos99/shortreader
done
```

---

## 7. Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| "AI is not set up", or the feed asks for a key | Settings → AI Keys: add a key and model, then **Test** |
| A model fails on long chapters | Its reply limit may be too low. Pick one that can write longer replies |
| Scanned books show no text | The model must accept images |
| A chapter comes out too short or too close to the book | One retry is made, then the better answer is kept. Try a stronger model |
| A picture waits forever after sign-in | Flow or Grok changed its page: update the page scripts in `core.ts` (§4.4) |
| "Pictures are made in Microsoft Edge or Google Chrome…" | Install one, or set `SHORTREADER_BROWSER` for the web app or bridge |
| Google won't sign in on Android | Use Grok, or switch to *I paste the prompt* or *A computer* |
| Flow shows a CAPTCHA | Answer it in the Flow window |
| Voices fail with 403 or 500 | Microsoft changed the token (§4.5) |
| `Cannot find module '@pdfjs/pdf.min.mjs'` | Run `pnpm --filter @readest/readest-app setup-vendors` |
| "Symlink … points out of the filesystem root" | `node_modules` belongs to another checkout: run `pnpm install` here. The same goes after moving the folder |
| Port 3000 is busy, or odd `.next` errors | Stop the other dev server; delete `apps/readest-app/.next/dev` |

---

## 8. Licence and credits

- AGPL-3.0, like Readest. Anyone who distributes a version must publish its
  source.
- The Edge voice token is ported from rany2/edge-tts; the Flow and Grok page
  scripts come from the BookShorts project.
- Use Google Flow and Grok Imagine within their terms, with your own accounts.
