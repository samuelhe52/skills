---
name: docs-ai-research
description: Maintain a research project's docs-ai/ knowledge base when a discussion, investigation or experiment changes a decision, an interpretation, a protocol or an open research question. Use for consequential findings and corrections, including negative and inconclusive results, and when asked to organize research history. Skip routine progress and findings that change nothing. Use only in projects that have docs-ai/; follow the project's docs-ai/workflow.md.
---

# Research docs

These docs let the next reader, human or agent, find out what we currently do or believe, why, and where the evidence ends, without reading the project's history. Read the project's `docs-ai/README.md` and `docs-ai/workflow.md` first; local conventions there take precedence.

## When to write

Record decisions, findings that change what we believe (negative and inconclusive ones too), protocol changes, corrections, and open questions that matter to future work. Keep serious alternatives that were rejected and why. Leave operational progress and full experimental detail in the run's own records, and operational calls too, even the user's: which machines or GPUs, when a run starts, who runs what. Those go in the run's records or the project's working conventions. A two-hour investigation may change nothing; a one-line correction from the user may change the project. Write when something changed.

## How to organize

Group related research questions into one living document per topic. Give each question a heading phrased as the question, and one authoritative section. Open the section with the current answer, then the evidence and reasoning a reader needs to trust it and see its limits. For an open question, say what would settle it. A section should make sense when read alone. Entry boundaries aren't fixed: merge, split or extract entries when the situation calls for it. Split when parts are read on their own or one part changes much more often than the rest (an open decision next to settled history). Don't fold away a question that is likely to grow. When boundaries move, move the sections whole and update links and the index, so no answer is left in two places.

Revise sections in place. When a decision is reversed or a claim corrected, rewrite the section to the current position and keep the consequential earlier position beside it: what it was, when, who changed it and why. Never leave an old position where it reads as current. Keep one account of each decision or conclusion; link to it from elsewhere. Don't copy run progress into these docs.

## How to write

Distinguish what was observed, what we infer from it, and what was decided. State the conditions and the comparison a result depends on, and its uncertainty when that affects the conclusion. Don't let a summary claim more than its source.

Say who proposed and who decided anything consequential. Quote the user when their wording carries intent or hedging. Never invent a rationale; mark inferences and say when the reason is unknown. Keep the question that an argument answers. Link primary evidence, and explain enough that the reader doesn't need to open it.

## Before finishing

Could someone reading only the section you touched mistake an old position for the current one, or apply a result beyond the conditions it was measured under? Fix that.

## Example

> **Should the 4B designer think?** Open until the trained comparison reports. The user's rule (12-13): drop thinking if off does better and reasoning can't be shortened, or if shortened reasoning "doesn't realistically improve performance". This replaced the user's earlier call for thinking on everywhere (same evening), made before the untrained comparison showed no difference: ΔR −0.19 pp [−1.46, +1.19], untrained 4B, familiar dev. Earlier SFT failures don't bear on it: all used thinking off, a switch the implementer made because the Opus targets had no reasoning.
