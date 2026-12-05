# Agent skills

A collection of skills for coding agents. Each directory under `skills/` is a separately installable skill. Dependencies between them are listed below.

## Install

Install one skill with [`npx skills`](https://www.npmjs.com/package/skills), replacing `<skill-name>` with a name from the list below:

```sh
npx skills add samuelhe52/skills --skill <skill-name>
```

## Skills

- `experiment-infra-design`: Design or review experiment infrastructure, including failure handling, recovery, observability, and evidence retention.
- `html-slides`: Build, render-check, and export 16:9 HTML slide decks from a template with math, charts, tables, figures, and in-browser highlights and notes.
- `paper-summarization`: Turn a paper or long report into a section-by-section reading guide and an analytical synthesis.
- `paper-walkthrough-slides`: Turn a paper into an HTML slide deck (English, Chinese, or both) that walks through its argument with the paper's figures, rendered math, and charts, ending in a summary and critique. Requires `html-slides`; install both.
- `remote-gpu-experiments`: Inspect remote GPU hosts, run and monitor workloads, and retrieve results over SSH or a scheduler.
- `review-loop`: Run a review loop on a change: independent reviewers, verified findings, fixes for issues real users would hit, re-review until it converges, and one list of decisions for the user.
- `test-value-audit`: Assess tests' defect-detection value, maintenance cost, redundancy, and meaningful coverage gaps.

## Companion CLIs

These skills live in the repositories of the CLIs they drive. Install the CLI first, then the skill:

- `codexctl`: Delegate work to Codex sessions on the local app-server daemon.
  CLI: [samuelhe52/codexctl](https://github.com/samuelhe52/codexctl) (`./install.sh`).
  Skill: `npx skills add samuelhe52/codexctl --skill codexctl`
- `c3tl`: Delegate work to Claude Code background sessions, using codexctl's JSON protocol.
  CLI: [samuelhe52/c3tl](https://github.com/samuelhe52/c3tl) (`./install.sh`).
  Skill: `npx skills add samuelhe52/c3tl --skill c3tl`

## License

[MIT](LICENSE)
