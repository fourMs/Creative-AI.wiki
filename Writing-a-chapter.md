Every chapter follows the same template, in this order, and `scripts/check-chapters.py` enforces it:

1. Front matter with the title `N. Title`.
2. An opening that names the week's data type and AI strategy and links the grid, `intro.ipynb#the-grid`, and that names the chapter's layer or layers (data, model, interface, practice, culture) and links `intro.ipynb#five-layers`.
3. Prose sections, with `:::{note} Dig deeper` notes for optional depth, and one `:::{admonition} Research spotlight` (class `spotlight`) on a RITMO, fourMs or MishMash project, placed before the lab. The book is standalone: it does not refer students to other courses, and the sibling courses at the department are named only in the course administration documents.
4. `## This week's strategy: <name>`, with the anchor `(<chapter>-strategy)=` on the line above the heading, anywhere before the threads section.
5. `## Threads: authorship, ethics and cost`, with the anchor `(<chapter>-threads)=` on the line above the heading, as the last section before the lab.
6. `## This week's lab: Explore, Reflect, Create` with `### Explore (about 30 min)`, `### Reflect (about 15 min)`, `### Create (about 45 min)`.
7. `## A critical look: …` with the claim, the evidence, the method, and the limits as line-start bold labels.
8. Chapter summary (a tip admonition), five Questions, `:::{seealso} Further reading` with a cite key and a visible link per item, and `:::{tip} Explore interactively` with the app links.

## The grid

Each week pairs one data type with one AI strategy, and the table under `(the-grid)=` in `book/intro.ipynb` holds the ten pairs, the thread case of each week, and its lab. The pairing is a teaching simplification, and the final piece of the portfolio must use at least two data types and at least two strategies, so the grid is also the menu students choose from. A chapter's title, opening, strategy section, threads section, lab, and summary all follow its row.

## The strategy section

The section says what the strategy is in plain words, with one figure or one bundled app. It says what the strategy is good at and what it cannot do, and how big and how hungry it is compared with the strategy of the week before. Its closing paragraph starts with the line-start label `**Elsewhere.**` and says in two or three sentences where the same strategy is used on other data types. Where the chapter already explains the strategy, the section is built from that material and not written beside it.

## The threads section

The section has three paragraphs with the line-start labels `**Authorship.**`, `**Ethics.**` and `**Cost.**`, each of 80 to 150 words and each about the week's data type and strategy, using the thread case in the grid. The cost paragraph names what the students measure or estimate in the lab and write in their log (time, price, energy with the [energy estimator](https://fourms.github.io/Creative-AI/apps/energy-estimator/), model size), and compares it with the week before. Where a longer section of the chapter already covers a thread, the paragraph summarises it and links to it. The frame for the three threads is `introduction.ipynb#three-threads`.

The rest of the chapter carries the two sections through:

- The lab's Explore has at least one step that uses the week's strategy by name, Reflect has one prompt from the threads, and the log entry asked for after Create includes one line on cost.
- The chapter summary names the data type, the strategy, and one sentence per thread.
- Milestone callouts (an assignment that starts or is due) follow the table under Assessment in the overview. Dates are not written in the book; the course calendar holds them.

Cross-references between chapters use the anchors `<chapter>.ipynb#<chapter>-strategy` and `<chapter>.ipynb#<chapter>-threads`, where `<chapter>` is the file name without its ending, for example `sound.ipynb#sound-strategy`. Labels are book-wide, so a label may appear in one file only; the chapter checker fails on a duplicate and on a link whose label is not in the file it names.

## Drafting and converting

Draft a chapter in Markdown and convert it with the converter, which makes one cell per `## ` heading, keeps a label line such as `(<chapter>-strategy)=` with the heading it names, and turns ```` ```{code-cell} python ```` fences into code cells tagged `hide-input` (a `:tags:` line directly under the fence replaces the default):

    python scripts/md2nb.py draft.md book/chapter.ipynb

Executed code cells carry the `hide-input` tag, and the prose refers to the figure a cell produces, never to the cell. Run the checkers before committing:

    python scripts/check-chapters.py
    python scripts/check-style.py --files book/chapter.ipynb

Terminology the book holds to: the running prose says data type, not modality, for a kind of data (symbols and notes, text, images, sound, video, 3D, code, motion); "sensory modality" is used for perception; models are multimodal, people are multisensory; audio and video are data, auditory and visual are perception; "audiovisual" is not used except in the project name Audiovisual Rhythms.
