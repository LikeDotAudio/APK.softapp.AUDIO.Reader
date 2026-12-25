# Contracts — AUDIO.reader

The reader has no bus topic, HTTP route, port or environment variable. It keeps these contracts.

## Browser storage
| Key | Holds | Kept by |
|---|---|---|
| `synthesize_savedText` | the text | `src/store.js:7` |
| `synthesize_savedIndex` | the chunk number | `src/store.js:8` |
| `synthesize_notes` | a JSON array of kept lines | `src/store.js:9` |
| `synthesize_textSize` | the size value | `src/store.js:10` |
| `synthesize_rate` | the speed | `src/store.js:11` |
| `synthesize_voice` | the voice name | `src/store.js:12` |

The names do not change. Every access is guarded, so a full or blocked store never throws (`src/store.js:15`).

## Exported functions (CommonJS under Node)
* `parseTextToChunks(text)` returns `{ chunks, toc }` (`src/chunker.js:51`). `CHUNK_MAX` is 150 (`src/chunker.js:6`).
* `splitLongSentence`, `splitSentences` and `headingSize` (`src/chunker.js:82`).
* `STORE_KEYS` and `createStore(backend)` (`src/store.js:40`).
* `sortVoices`, `isPremiumVoice`, `pickAlternateVoices`, `speechProblem` and `createSpeech(engine, Utterance)` (`src/speech.js:94`).
* `FORMATTING_RULES.format(text)` (`src/behaviours.js:53`).

## Chunk format
A chunk is `{ text, isHeading, level }`. A TOC entry is `{ title, level, chunkIndex }` (`src/chunker.js:66`).

## Text rules
A heading is a line with one to six `#` characters and a space (`src/chunker.js:61`).

The formatter applies these rules in order (`src/behaviours.js:89`).
1. Remove dash runs, pipes and arrows.
2. Remove HTML tags and the marks `* _ ` ~ >`. Keep `#`.
3. Read `ms` after a digit as "milliseconds".
4. Remove numbers of 1,000,000 or more.
5. Fix spaces and blank lines.
6. Add a space after `? ! , ; :`.

## Speech errors to problem codes
| Web Speech error | Code |
|---|---|
| `not-allowed` | `permission_denied` |
| `audio-busy`, `audio-hardware` | `device_busy` |
| `synthesis-unavailable`, `synthesis-failed`, `unsupported`, `language-unavailable`, `voice-unavailable` | `unsupported_browser` |
| `text-too-long` | `bad_input` |
| `invalid-argument` | `out_of_range` |
| `network` | `fetch_failed` |
| other | `script_error` |

`interrupted` moves to the next chunk. The mapping is `src/speech.js:35`.

## App description
The page declares inputs, outputs, controls and problems with `describe()` (`src/script.js:14`).

## Manifest
`display.json` has `id` `Read`, group `Pipeline`, sub-group `01 · Event` and `app` pointing at `src/index.html`. It has no `topic` (`display.json:9`).

## Deploy
`.apk.deploy.ini` names the site `Reader`. It runs `node --test`, then copies `src` over FTPS (`.apk.deploy.ini:9`).
The `env` lines name secret slots. The values are not in the repository (`.apk.deploy.ini:13`).

## Tests
`node --test` runs the four files in `test/`.
