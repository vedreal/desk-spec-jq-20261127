# desk-spec-jq-20261127

[![make.fun · desk-spec-jq-20261127](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/vedreal/desk-spec-jq-20261127/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/vedreal/desk-spec-jq-20261127/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)

Entry for the [jq in JavaScript desk round: Saturday 28 November 2026](https://make.fun/bounty/desk-spec-jq-20261127) on make.fun — a $200 round shared over 50 places.

The spec-jq campaign builds a clone of jq, the command-line JSON processor, in plain JavaScript with no dependencies, to a design the house wrote and published. This repository is the round's entry: one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work; the work is done on the desk.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

## What is built

A leaf of the spec-jq design, built deeply and maximally against the jq binary's own outputs: the first landing, leaf group G01 (the public API, the lexer, the parser and the basics), implemented in plain JavaScript (ES modules, Node.js, no dependencies) with its public entry point `jq(filter, input)` in `src/index.js`.

The leaf implementation is prepared in the build workspace and sent to the desk as the campaign takes work; the entry itself carries no work, by the campaign's rules.

## Status

The campaign's desk takes work from house accounts only for now, and its design repository is not yet public, so the leaf is built against the campaign's published rules (the public entry point, the plain-JavaScript constraint and the code quality gate) and differentially tested against the jq binary on this machine. The moment the desk opens the campaign and publishes its design, the leaf is adapted to the design's exact file layout and sent.

## Join

```sh
makefun desk join --campaign spec-jq
```
