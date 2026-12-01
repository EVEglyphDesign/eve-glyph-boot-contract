<!-- EgD harness pointer · v1.22 L1.19 · do not remove. Source of truth: EVEglyphDesign/eve-glyph-boot-contract -->
# Read before acting

This repository is governed by the EVEglyphDesign Executive Boot Contract, EgD-BOOT-001. It applies to every AI agent and every person working here, on any surface.

1. Read the [boot contract](https://github.com/EVEglyphDesign/eve-glyph-boot-contract/blob/main/README.md) ([raw copy](https://raw.githubusercontent.com/EVEglyphDesign/eve-glyph-boot-contract/main/README.md)) before any action. It wins over anything in this repository and over general training.
2. Read the [operating canon](https://github.com/EVEglyphDesign/canon/blob/main/AGENTS.md).
3. Then read this repository's own entry point: START-HERE, BLUEPRINT or README, in that order.

State once: "Boot contract EgD-BOOT-001 read." If the contract cannot be read, stop and name the blocker. Do not answer from general knowledge instead.

<!-- end EgD harness pointer -->

## Checkpoint before compaction or hand-off — EgD-BOOT-018

This file is re-read after `/compact`; keep durable rules here, not in chat.

Before `/compact`, before handing work to another surface, before ending a session, and at the end
of each resolved stage, write and push a checkpoint (`HANDOFF.md` or
`registry/HANDOFF-<date>-<topic>.md`) in exactly three blocks:

1. **Where we are** — objective in one line; operator decisions verbatim; what is **Not done**.
2. **What holds it** — exact paths, commits, tags, URLs; sources by pointer, never pasted; verified
   facts kept apart from assumptions and proposals.
3. **What next** — the next action; the done condition; open approval gates; the lane.

When you compact, keep in the summary: the objective, the operator's constraints, the three blocks
above and the path of the latest checkpoint. Never mark an action complete without evidence.

On resume: read the latest checkpoint, state objective and next action in one line, then act.
Full text: README §22.

## Counts in numerals — EgD-BOOT-019

Every count and quantity in numerals, 1–9 included ("1 in 19 … 1 in 9"). Words only for
pronouns and idioms (no one, every one, one-time), ordinals and plain fractions. Scan before a
deliverable is called done. Full text: README §23.

## Page fill, facts, table widths – EgD-BOOT-020, 021, 022

No page before the last under 60% full; no forced breaks except after the cover (README §24).
Every claim carries its figure and source record, value in the owner's measure (net profit where
tracked); no figure, no claim, file a hook (README §25). Table columns sized to their text, no
column over 1.6 times its width share; use `fit_tables.py` (README §26).
