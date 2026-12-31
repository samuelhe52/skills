# Agent skills

A collection of skills for coding agents. Each directory under `skills/` is a separately installable skill. Dependencies between them are listed below.

## Install

Install one skill with [`npx skills`](https://www.npmjs.com/package/skills), replacing `<skill-name>` with a name from the list below:

```sh
npx skills add samuelhe52/skills --skill <skill-name>
```

## Skills

- `handoff`: Write a short kick-start prompt for a successor, separating decisions from proposals and naming the first action or approval needed. Uses [`thread`](#companion-cli) for session references when available.
- `html-slides`: Build, render-check, and export 16:9 HTML slide decks from a template with math, charts, tables, figures, and in-browser highlights and notes.
- `paper-summarization`: Turn a paper or long report into a section-by-section reading guide and an analytical synthesis.
- `paper-walkthrough-slides`: Turn a paper into an HTML slide deck (English, Chinese, or both) that walks through its argument with the paper's figures, rendered math, and charts, ending in a summary and critique. Requires `html-slides`; install both.
- `review-loop`: Run a review loop on a change: independent reviewers, verified findings, fixes for issues real users would hit, re-review until it converges, and one list of decisions for the user.
- `docs-ai-research`: Keep a research project's `docs-ai/` knowledge base: one living document per topic, one section per research question, current answer first, reversals kept beside what they replaced. For research repos; `docs-ai` is the engineering counterpart. Project rules go in the repo's `docs-ai/workflow.md`.
- `docs-ai`: Read and keep a project's `docs-ai/` decision records: a plan before a substantial feature or decision-shaping fix, an action log after, and amendments for follow-ups. Project rules go in the repo's `docs-ai/workflow.md`. Adapted from onevcat/Prowl.

## Companion CLI

This skill lives in the repository of the CLI it drives. Install the CLI first, then the skill:

- `thread`: Read, search and control local Claude Code, Codex and OMP sessions, and read Antigravity CLI sessions.
  CLI: [samuelhe52/thread](https://github.com/samuelhe52/thread) (`./install.sh`).
  Skill: `npx skills add samuelhe52/thread -g`

## License

[MIT](LICENSE)
