# Template: task book (shell for dispatching / commissioning tasks)

> Use with `contract-core.md`. Goal: state the intent as clearly as "teaching a child to read", so the entrusted party doesn't have to guess.

## Front sections (mandatory when the entrusted party is a second brain)

When the task book goes to another model or another person — not to your own execution layer — the package must **physically contain** these three sections. A package missing any of them is not sent (detail: [../docs/decision-layers.md](../docs/decision-layers.md) §7).

【Execution constraints】(anti-drift)
- Write the receipt directly; read no local files — everything you need is in this package.
- No stylistic self-review or second-pass polishing; deliver what the criteria ask. The package is self-contained.

【Historical calibration bias】(discount self-scoring)
- Judge your own work toward the conservative side that matches external evidence (measured: self-scored 80–85% came back 40–55% on independent recheck).
- Every self-assessment carries a "why it could be lower" paragraph; every review verdict carries "why it could be lighter / heavier".

【Hard-won checkpoints】(generic set — adapt to the domain)
1. Gains must pay off on real data under real observation error / window width, not only in designed scenarios; data sources must be publicly obtainable with natural samples, never replaced by self-made synthetic variants.
2. Two legs: a method contribution **and** a complete empirical validation.
3. Novelty is checked before it is claimed: name 2–3 recent works per checkpoint and state which axis they occupy vs ours; "first to …" may not be used unchecked; if the core axis is taken, change axis or don't ship.

【Task book】
- Intent: why do this (one sentence of background)
- Direction: which way to search/build, what must not be touched (boundaries)
- What counts as a find: delivery criteria (what counts as done, checkable; numbers / lists / structure)
- Acceptance: criteria item by item (ambiguous criteria get the strictest reading)
- Failure signal: what appearing shows the route is wrong and it is time to stop
- Downgrade plan: if the full scope cannot be done, what narrowing is allowed (and a new "one-sentence increment" must be written)

Deliverables: 【format / word count / file count】. No improvisation: do not change the plan / scope / technology choice; engineering guardrails (input validation / error handling / boundary defense) are mandatory pass-line work, and boundaries discovered outside the list get reported at wrap-up.
