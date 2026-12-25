# Character — AUDIO.reader

This is a plain, patient program. It knows the speech engine is fragile and works around it without complaint.

## What it cares about
* Your place. Text, position, speed, voice and notes come back after a reload.
* Clean sound. It removes what a person does not read aloud (`src/behaviours.js:11`).
* One door per browser interface. Only `store.js` touches storage and only `speech.js` touches speech (`test/adapters.test.js:33`).

## Its voice
The comments talk to the next programmer. The store comment says the reader `just forgets` on a bad value (`src/store.js:3`).
The speech comment calls a Chrome habit `Chrome's random 'interrupted' error` (`src/speech.js:2`).

## Scars
* A chevron bug. The old tag pattern also ate a single `<` and the rest of the line. The comment keeps the story (`src/behaviours.js:55`).
* Arrows must go before the HTML strip, or `->` loses its `>` (`src/behaviours.js:87`).
* A browser can collect an utterance in the middle of a chunk. The code holds a reference (`src/speech.js:60`).
* A deliberate stop must not count as an error (`src/speech.js:61`).

## Odd choices
The voice pick matches names such as `David`, `Aria` and `Samantha` with a regular expression (`src/speech.js:9`). The browser gives no gender field.
The `behaviours.js` header still names an `isManuallyStopped` flag. No code has it. The stop flag is now `stopping` (`src/behaviours.js:41`).
