# Creative AI developer wiki

Technical documentation for the [Creative AI](https://fourms.github.io/Creative-AI/) open textbook ([source repository](https://github.com/fourMs/Creative-AI)).

- [[Building the book]]: local server, HTML builds, executed builds, git hooks
- [[Repository structure]]: what lives where
- [[Checks]]: the tests, the chapter checker, the style checker, and the three workflows
- [[Bundled apps]]: the eleven browser apps, their conventions, and the licences of their data
- [[Writing a chapter]]: the chapter template and the Markdown-to-notebook converter

The book is written with [Jupyter Book](https://jupyterbook.org/) v2 and the [MyST Markdown](https://mystmd.org/) authoring system, one notebook per chapter. The [HTML build](https://fourms.github.io/Creative-AI/) is the one most people want. The apps in `book/apps/` are part of the repository and are deployed as separate pages under `/apps/`, linked from the chapters.

Course administration (teaching notes, Canvas material, the style guide, planning documents) lives in the course team's own folder, not in this repository.
