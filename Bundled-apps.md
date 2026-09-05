# Bundled apps

Eleven single-page apps ship with the book. They run in the browser, need no account, and send no data anywhere. Each lives in its own folder under `book/apps/`, and the deploy workflow copies them to `/apps/` on the site.

| App | Chapter | What it shows |
| --- | --- | --- |
| [training-loop](https://fourms.github.io/Creative-AI/apps/training-loop/) | 2 | A tiny model's loss falling step by step as it trains |
| [next-token-sampler](https://fourms.github.io/Creative-AI/apps/next-token-sampler/) | 2, 4 | Greedy, temperature, and top-p sampling on one distribution |
| [diffusion-explorer](https://fourms.github.io/Creative-AI/apps/diffusion-explorer/) | 2, 5 | An image dissolving into noise, and the reverse |
| [evolve](https://fourms.github.io/Creative-AI/apps/evolve/) | 2, 9 | Breeding a drawing by choosing favourites, biomorph style |
| [energy-estimator](https://fourms.github.io/Creative-AI/apps/energy-estimator/) | 3 | Energy and water per query, with the assumptions exposed |
| [provenance-inspector](https://fourms.github.io/Creative-AI/apps/provenance-inspector/) | 3 | What metadata a generated file carries, and what it proves |
| [tokeniser-explorer](https://fourms.github.io/Creative-AI/apps/tokeniser-explorer/) | 4 | How a sentence splits into tokens, and why Norwegian costs more |
| [word-vectors](https://fourms.github.io/Creative-AI/apps/word-vectors/) | 4 | How embeddings place related words near each other |
| [markov-melody](https://fourms.github.io/Creative-AI/apps/markov-melody/) | 6 | A short melody generated from a Markov chain |
| [agent-loop](https://fourms.github.io/Creative-AI/apps/agent-loop/) | 11 | An agent's plan, act, and observe loop, one call at a time |
| [rhythm-bot](https://fourms.github.io/Creative-AI/apps/rhythm-bot/) | 12 | A tapped rhythm mapped onto a generative pattern, live |

## Conventions

Each app is a single `index.html` with inline CSS and JavaScript: no external scripts, no fetches except for its own bundled JSON, `lang="en-GB"`, the same CSS variables and light and dark palette as the apps in *Sensing Sound and Music*, system font, maximum width 780 px, one intro paragraph stating what the app shows and that nothing leaves the browser. Controls are real buttons and labelled inputs, toggles carry `aria-pressed`, status text lives in an `aria-live` region, canvases scale with `devicePixelRatio`, and the script is one `'use strict'` closure. Literal control bytes are not allowed in the file; write them as backslash-u escapes inside JavaScript strings (the HTML parser turns a literal NUL into U+FFFD).

## Bundled data and licences

| App | Bundled data |
| --- | --- |
| next-token-sampler | Alice (Project Gutenberg, public domain); Et dukkehjem (Norwegian Wikisource/Runeberg transcription, public domain) |
| tokeniser-explorer | vocab.json trained on Gutenberg (public domain) and Wikipedia (CC-BY-SA 4.0) text, built by `scripts/build-tokeniser-vocab.py` |
| diffusion-explorer | sample.jpg (course cover render, CC-BY-4.0) |
| energy-estimator | none (defaults cite Luccioni et al. 2024) |
| word-vectors | vectors.json from GloVe 6B 50d (PDDL), first 7 000 words, built by `scripts/build-word-vectors.py` |
| all others | none |

## Adding an app

Create `book/apps/<name>/index.html`, add a row to `book/apps/README.md` and to this page, link it from the chapter's `Explore interactively` box, and run `./scripts/verify-book-build.sh` to confirm it is copied into the built site. Chapters may link apps that do not exist yet by adding "(in preparation)" after the link; remove the marker when the app lands. Five such apps are still planned: grid-viewer, frame-consistency, splat-viewer, cross-modal-sketchpad, sensor-mapper.
