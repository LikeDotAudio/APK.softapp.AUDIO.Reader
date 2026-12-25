# Read.Like.audio

## What it is
Read.Like.audio is a minimalist teleprompter and screen reader built purely with vanilla web technologies (HTML, CSS, and JS). It takes plain text or Markdown, cleans it up for speech, splits it into sentences of at most 150 characters, and reads them with the browser's native Speech Synthesis API while the prompter follows along.

In APK.audio it is the Launch Pad entry **Read** (🗣, group `Pipeline`, sub-group `01 · Event`), declared by `display.json`.

## Features
- **Teleprompter View**: As the voice reads, the active sentence is scrolled to the centre of the view and the word being spoken is highlighted (from the speech engine's `onboundary` events).
- **Dynamic Table of Contents**: Automatically parses Markdown headings (`#` to `######`) and builds an interactive sidebar tree. As the prompter reads, the current chapter glows to show your position. You can also click any chapter to instantly jump the audio to that section.
- **Hierarchical Line Numbering**: Prompter lines are intelligently numbered based on the chapter depth (e.g., `8.1`, `8.2`).
- **Voice Toggling (opt-in)**: With **Change voice every chapter** ticked, it alternates between a male and a female English voice at every `#` or `##` heading, picked best-effort by name (e.g. David/Alex vs. Aria/Zira/Samantha) with fallbacks to any two English voices. Unticked, it uses the voice chosen in the list.
- **Bookmark Notes**: Every line in the prompter features a checkbox. Checking the box saves that sentence to a persistent "Notes" modal, where you can easily review and copy all of your highlighted takeaways to your clipboard.
- **Persistence**: Your text, current reading position, text size, speed, chosen voice and bookmarked notes are saved to your browser's LocalStorage (`synthesize_savedText`, `synthesize_savedIndex`, `synthesize_textSize`, `synthesize_rate`, `synthesize_voice`, `synthesize_notes`) so you keep your place across sessions. Speed starts at 1.3× until you move the slider; a saved voice the browser no longer offers falls back to the first in the list.
- **Voice Ordering**: The voice list puts English voices first and, within each language group, voices named Google/Premium/Enhanced first (marked ⭐ "Best for High Speed"), so the default pick is the clearest one at high speed.
- **Auto-Formatting**: On paste (and on **Format Text**) it strips HTML tags and the Markdown marks `* _ ` ~ >` (keeping `#` for headings), drops arrows, pipes and runs of dashes, reads `6.7ms` as "6.7 milliseconds", deletes numbers of a million or more (serials, IDs), and fixes spacing. The full list is in `src/behaviours.js`.

## Markdown Header Hierarchy & Depth
The prompter uses specific Markdown headers to control the visual Table of Contents, line numbering, and voice-alternating engine:
- **`#` (H1) File Level**: Represents the overall document or meeting. Resets the chapter number to 0 and, with voice toggling on, switches the voice.
- **`##` (H2) Chapter Level**: Represents Phases or Chapters. Increments the chapter number (e.g., Chapter 8), restarts the line count, and, with voice toggling on, switches the voice.
- **`###`–`######` Sub-chapter Levels**: Represent sub-sections. They appear in the TOC (with depth) and count as an ordinary line; they neither switch the voice nor restart the line numbers.

## Why it is needed
Traditional screen readers and text-to-speech apps are often visually overwhelming, full of unnecessary GUI clutter, or technically unstable. Browsers commonly crash or cut out when their speech synthesis engines are fed massive blocks of text, especially at high playback speeds (e.g. 1.3x and beyond).

**Read.Like.audio** solves these problems by:
1. Implementing a sentence-level chunking algorithm (sentences split only where punctuation is followed by a space, so `NAME.DN` stays whole; anything over 150 characters broken at the last `,` `;` `:` or space) that keeps each utterance short enough for Chrome's speech engine, and skipping past Chrome's spurious `interrupted` errors to the next chunk.
2. Providing a clean, ultra-minimalist dark mode interface that maximizes screen real estate and minimizes distractions.
3. Bridging the gap between a reading tool and an active study tool by allowing users to effortlessly bookmark important lines and navigate huge documents via an auto-generated Table of Contents.

## Architecture
The application logic is modularized inside the `src/` directory for maintainability:
- **`Header.js`**: Manages the top-level UI controls, sliders, and format buttons.
- **`Prompter.js`**: The prompter: builds the lines with depth-based line numbers and the Table of Contents, and reads them chunk by chunk through `speech.js` (including Voice Alternation).
- **`chunker.js`**: The pure chunker (`parseTextToChunks`): sentences of at most 150 characters and the TOC.
- **`speech.js`**: The one door to `speechSynthesis` — voice ordering, the alternate-voice pick, and Chrome's `interrupted` skip.
- **`store.js`**: The one door to LocalStorage — every key name, every read and write guarded.
- **`NoteBook.js`**: Manages the interactive notes modal, handling clipping sentences, clearing, and copying to the clipboard.
- **`script.js`**: Handles basic initialization, local storage binding, and `formatText` (auto-format on paste), which applies `FORMATTING_RULES`.
- **`behaviours.js`**: The list of every formatting, chunking and speech special case, and `FORMATTING_RULES` — the one copy of the formatting rules. `index.html` loads it before `script.js`, whose `formatText` runs `FORMATTING_RULES.format`; the chunking rules live in `chunker.js`.

The scripts are classic (non-module) scripts sharing globals, loaded in the order `store.js`, `speech.js`, `chunker.js`, `behaviours.js`, `script.js`, `Prompter.js`, `Header.js`, `NoteBook.js` by `src/index.html`.

## Running Locally & Deployment
It has no build step, framework or package dependency, and makes no network request (Inter is used if installed, else the system font). Open `src/index.html` in any modern web browser. Tests: `node --test` from the repo root.

Inside APK.audio the page is served by the portal at `/APK:Softapps/AUDIO/AUDIO.reader/src/index.html` (the `app` field of `display.json`). `display.json` declares no `topic`: nothing publishes, so the OS gives the display its default identity (`APK.audio/Gui/Display/<name>`).

For deployment, `.apk.deploy.ini` is read by the APK.audio deploy script. It runs `node --test`, then copies `src/` to the server over FTPS. This repository uses the `main` branch.

Remote: https://github.com/LikeDotAudio/APK.softapp.AUDIO.Reader.git. (The header link in `src/index.html` points at `github.com/LikeDotAudio/Read.Like.audio`.) In the parent repository it is the submodule `PODS/POD.THIN/Softapps/AUDIO/AUDIO.reader`. (The `AUDIO.Reader` symlink beside it was removed in PLAN-3418.01: it collided with this folder on case-insensitive checkouts.)

## Philosophy
The principles the code follows, and where it shows them:

- **The speech engine is fragile, so feed it small pieces.** Nothing longer than 150 characters is ever handed to `speechSynthesis`; long sentences are broken at punctuation, then at a space, then hard at 149. — `src/chunker.js` (`parseTextToChunks`)
- **Keep going on an error.** Chrome's `interrupted` error advances to the next chunk instead of stopping the read; a deliberate stop is silent. — `src/speech.js` (`say`, `stop`)
- **Never lose the reader's place.** Text, position, text size, speed, voice and notes are written to LocalStorage as they change and restored on load, through `src/store.js`, which never throws. — `src/store.js`
- **Clean text for the ear, not the eye.** Markup, arrows, pipes and dash runs are removed and units expanded so the voice says what a reader would; periods are left alone so filenames survive. — `src/script.js` (`formatText`), `src/behaviours.js`
- **No machinery.** Plain HTML, CSS and eight classic scripts; no build, no framework, no server, no network fetch. — `src/index.html`
- **Where it does not hold:** it is a standalone site that knows no broker. The APK.audio Soft Apps doctrine says a soft app's door out is the bus and this app has none (so `display.json` declares no `topic`); everything stays in the browser.

## Documentation
The wiki — principles, architecture, delivery, known issues — starts at [Documentation/README.md](Documentation/README.md).

## Manual and references
* [User manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md)
* [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md)
* [Character of the code](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md)
* [Development ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 13:37 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
