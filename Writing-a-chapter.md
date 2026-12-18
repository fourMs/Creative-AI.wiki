The book is separate from the teaching: it should read well for someone who does not take the course. Tasks, assignments, labs and the exam live in Canvas, not in the book. A chapter keeps a quiet spine, and only its closing parts are fixed.

## The spine

Each chapter pairs one data type with one AI strategy, and the table under `(the-grid)=` in `book/intro.ipynb` holds the ten pairs. Two sections carry the spine, and their wording is free:

- `## This week's strategy: <name>`, with the anchor `(<chapter>-strategy)=` on the line above the heading. It says what the strategy is in plain words, with one figure or one bundled app, and what it can and cannot do.
- `## Some reflections`, with the anchor `(<chapter>-threads)=` on the line above the heading, and the sub-headings `### Authorship`, `### Ethics` and `### Cost` where the chapter has something specific to say about them.

A chapter opens with one short paragraph that starts from something concrete and ends by saying what the chapter does. It does not name the grid or the five layers.

## The closing parts

In this order, and `scripts/check-chapters.py` checks them:

1. One `:::{admonition} Research spotlight` (class `spotlight`) on a RITMO, fourMs or MishMash project, anywhere in the chapter.
2. `## A critical look: …` with the claim, the evidence, the method, and the limits as line-start bold labels.
3. A chapter summary (a tip admonition) of 90 to 130 words; the checker fails above 150.
4. Exactly five Questions. They are exemplary and need not cover the whole chapter.
5. `:::{seealso} Further reading` with a cite key and a visible link per item.
6. `:::{tip} Explore interactively` with the app links.

Optional depth goes in `:::{note} Dig deeper` notes. A short try-it step built on one of the book's apps goes in an exercise box, with imperatives and one instruction per sentence:

    ```{exercise} A rule-based rhythm partner
    :label: exercise-rhythm-bot

    Open the Rhythm-bot app. Tap a rhythm. Listen to the answer.
    ```

Cross-references between chapters use the anchors `<chapter>.ipynb#<chapter>-strategy` and `<chapter>.ipynb#<chapter>-threads`, where `<chapter>` is the file name without its ending, for example `sound.ipynb#sound-strategy`. Labels are book-wide, so a label may appear in one file only; the chapter checker fails on a duplicate and on a link whose label is not in the file it names.

## Drafting and converting

Draft a chapter in Markdown and convert it with the converter, which makes one cell per `## ` heading, keeps a label line such as `(<chapter>-strategy)=` with the heading it names, and turns ```` ```{code-cell} python ```` fences into code cells tagged `hide-input` (a `:tags:` line directly under the fence replaces the default):

    python scripts/md2nb.py draft.md book/chapter.ipynb

Executed code cells carry the `hide-input` tag, and the prose refers to the figure a cell produces, never to the cell. Run the checkers before committing:

    python scripts/check-chapters.py
    python scripts/check-style.py --files book/chapter.ipynb

Terminology the book holds to: the running prose says data type, not modality, for a kind of data (symbols and notes, text, images, sound, video, 3D, code, motion); "sensory modality" is used for perception; models are multimodal, people are multisensory; audio and video are data, auditory and visual are perception; "audiovisual" is not used except in the project name Audiovisual Rhythms.
