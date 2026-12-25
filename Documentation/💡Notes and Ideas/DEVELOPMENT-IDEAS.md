# Development ideas — AUDIO.reader

These ideas are visible in the files and the history. This page is not a plan. Roadmap items are only in the root `roadmap.htm`.

## Pure core, thin shell
The chunker and the adapters run under Node with no page. A new front end can use the same files (`src/chunker.js:2`).

## Rules as data
`FORMATTING_RULES` is one object of named steps. A new rule is one function and one line in `format`.

## Outputs to the bus
The reader publishes nothing today. A bus output of the spoken chunk would follow the Soft Apps doctrine. The wiki principles state this gap.
