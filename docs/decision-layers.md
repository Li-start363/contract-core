# Decision layer / execution layer — discipline around the contract (2026-12 update)

> **Status of this document.** The 5-clause contract (`contracts/contract-core.md`) is the measured artifact; the evidence in the README is unchanged and does **not** cover anything on this page. What follows are workflow conventions accumulated after the measurement campaign: they govern *who decides what, when, and how the work reports itself*. No gain is claimed for them. Treat them as engineering discipline; measure before you attribute any lift to them.

The contract governs **what the model says**. These conventions govern **where the thinking happens**. Both are needed: a model that "plans first" inside a badly-split workflow still wastes the expensive budget on formatting and burns the deliverable's budget on scaffolding.

## 1. Two layers, and the four questions

- **Decision layer** — expensive thinking: direction, criteria, outlines, choices, what goes where. Allowed to be slow. Output is a *structured decision artifact*: outline / criteria / checklist / spec card. Multi-candidate + re-check.
- **Execution layer** — cheap, mechanical: fill content per spec, reformat, batch edits, run checks. Single pass. Input is a spec card (input/output definition + acceptance criteria); output is the artifact plus a self-check line.

Before each step of work, ask four questions — the more "yes", the more it belongs to the decision layer:

| Question | Decision step | Execution step |
|---|---|---|
| Is the error costly / irreversible? | choosing options, fixing criteria, claims | filling content, formatting, batch rewrites |
| Is the answer space open? | no standard answer, needs weighing | a spec card exists, produce to order |
| Is the result not machine-checkable? | is the wording overreaching, is the argument sound | word counts / citations / tests verifiable by machine |
| Does the output constrain every later step? | **outlines / criteria / checklists are the expensive part** | only consumes what came before |

Working posture: **outline first** (writing / design) — decision step produces the outline → fill section by section → machine gates → decision step reviews. Expensive thinking is spent only at the head and the tail.

Failure signals and what they mean:

- the execution step starts improvising beyond the spec → **send it back to the decision step to complete the spec**; do not patch in place;
- the decision step's output is packed with execution detail → wasted expensive budget, cut it;
- the execution step keeps getting reworked → usually a **bad spec (decision debt)**, not bad execution.

Cost bookkeeping: account tokens for decision and execution separately; change the split only through a controlled comparison (split vs one-pass), with pre-registered criteria and honest reporting.

## 2. Decide first, verify, then execute

For any "set the tone" work — topic choice, structure, content allocation, wording policy, big forks — treat it as a decision step:

1. produce the plan **with per-item suggested content and the reason for it** (think through *what goes where and why* before writing),
2. **re-verify**: did we get it right / is there a better way / is any slot left empty / did we rule out the trivial explanation,
3. only then execute — execution **fills in**, it does not change the tone mid-flight. If the tone must change, go back to the decision step.

The fine-grained instrument is a **content slot table** (fill-in version): for every slot — ① what belongs there ② a concrete suggestion + reason (sentence-level) ③ hard fill-in rules (sentence template / format / length / what must *not* appear) ④ source pointer. Show it to the requester before filling. Low-level failures (e.g. abstracts that just pile up numbers) are fixed at the root by deciding "what goes in each place" *before* writing — not by reviewing after.

## 3. Method first: find the craft template before planning

Before planning, look for the established craft for this kind of task. Use it if it exists; invent one only if it doesn't; feed anything invented back into the table.

| Task kind | Craft (decision artifact first) |
|---|---|
| Writing / revision | for high-stakes or structurally complex work: a fill-in version with suggestions first (per section: claim / evidence slot / suggested wording) → requester reviews → fill → machine gates → review. Small pieces (notice, short copy, ≤300 words) are written directly — measured, running the full ceremony on small tasks cost 5.3× tokens for a 1.5-point average difference ("no significant difference") |
| Coding | spec card + test cases first, then implementation |
| Experiments | pre-registered criteria first, then run |
| Batch jobs | per-unit on-disk + resumable first, then scale out |
| Any structural change | sample section / sample item first, ask, then touch the whole |

## 4. Show the mechanism: the status box

Non-trivial work (anything with a decision step) opens with a plain-text **status box**; trivial work (status check, one-line fix, pure Q&A) does not. It is a transparency device: one screen showing *the mechanism layer* (what rules are running, what self-check says) and *the decision layer* (what was decided vs what was merely executed).

```
+== MECHANISM - <task name> ==+
| DECISION step: done / held  | <one line: the decision artifact>
| EXEC step:     running      | <one line: current action>
| ROUTING:       self-decided / delegated
+-- what the DECISION layer did -+-- what the EXEC layer did ---+
| - <short line>                 | - <short line>               |
| - <short line>                 | - <short line>               |
+--------------------------------+------------------------------+
+-- SELF-CHECK -------------------+
| self-check:  <per item: ok / fail / NOT DONE>
| final check:<done - what / none>
| by the rules:<yes / no + which rule is missing>
| consulted:   <what references were actually read>
| losses:      <none / list>
| confirmed:   <result + evidence>
+----------------------------------+
```

Hard style rules (learned by getting them wrong): plain text, **no color codes** (terminals and chat UIs swallow or mangle them anyway); keep lines short enough not to wrap; when two columns are shown, keep each cell short and wrap by hand.

One hard content rule: the checklist is honest — anything not actually done is marked **NOT DONE**, never "ok". A checkmark that hasn't been earned is worse than no box. At the end of the task, output the whole-process box once more (what the mechanism did across the task, the self-check, the important log lines) — the box is not a decoration at the start only.

## 5. Repeat-offender weighting

Pitfall lists decay because every entry looks equally important. Weight them by how often *you* have committed each one:

- **1st offense** — log it (it enters the pitfall library, `knowledge/pitfalls-general.md`);
- **2nd offense** — it goes to the **top of the mandatory check list** for its domain and is called out at wrap-up;
- **3rd and beyond** — "watch item": first check of every task, a machine gate that **hard-fails** the run, wrap-up is not allowed to close without naming it, and it appears in every self-check round.

Detection order everywhere (pre-run and wrap-up) is **by offense count descending** — watch items first, then second-time, then logged — and within the same count, by domain relevance. Each recurrence bumps the count and re-sorts the order **on the spot**, not "next task". Every wrap-up report carries a "repeat-offender check results" section. Domains map to their own check surfaces (writing → spec card + lint; engineering → shell pitfalls + deploy verification + liveness checks; machine runs → hard pre-flight gates; configuration → snapshot first; display → plain-text box rules; delegation → self-contained package + evidenced receipt).

## 6. Claims carry evidence

- Any "written / ready / located at X" claim carries three elements: **machine + absolute path + byte count**. Without write-back evidence you may not say "written". "It's in the chat" is not on disk.
- Never trust a script's own `*_DONE` / `ALL_DONE` / `BUILD_OK`; trust only artifacts (exists + non-zero bytes + all fields present + numbers match the criteria). Measured reality: a pipeline reported `ALL_DONE` while all three of its steps had failed.
- Before saying "all / none / 0 remaining", run `grep` / `find` and **state the search scope**.
- Criteria must match a string **unique to the verdict** — guarding against always-true greps (a scoring regex once matched noise lines).
- After transferring files, verify both sides (e.g. md5 both sides).

## 7. Dispatching to a second brain

The contract is **internalized**: it applies to all non-trivial work by default, in layers —

- **L0 (every turn)**: plan before acting; the plan must state the trivial explanations excluded, the failure signal, and the downgrade route;
- **L1 (default, non-trivial work)**: falsification triple (threshold + degradation plan + refuse-to-judge), pre-registration (rules frozen before results), claims carry evidence, costs booked;
- **L2 (forks / high risk, on request)**: a full decision package to an external brain.

Risk split (measured once: routing small tasks through the full decision pipeline cost +11.7% tokens and +2.5 min wall-clock for no gain): **light tasks with clear acceptance run locally**; only high-risk / direction-blurry / expensive-to-rework work goes to a decision package. When an external brain is asked for by name, just do it; otherwise remind only at three moments — a fork the requester hasn't noticed, a wrong turn that costs a lot, or a judgment beyond your own reach.

When the entrusted party is a second brain (another model, or another person), the package must **physically contain three front sections** — a package missing any of them must not be sent:

1. **Execution constraints** (anti-drift): write the receipt directly; read no local files — everything needed is in this package; no stylistic self-review or second-pass polishing; the package is self-contained.
2. **Historical calibration bias** (discount self-scoring): self-assessed probabilities are discounted toward the conservative side that matches external evidence (measured: self-scored 80–85% came back 40–55% on independent recheck); every self-assessment must carry a "why it could be lower" paragraph; every review verdict must carry "why it could be lighter / heavier".
3. **Hard-won checkpoints** (adapt to the domain; the generic set): ① gains must pay off on **real data under real observation error / window width**, not only in designed scenarios; data sources must be publicly obtainable with natural samples, never replaced by self-made synthetic variants; ② two legs — a method contribution **and** a complete empirical validation; ③ novelty is checked before it is claimed — name 2–3 recent works per checkpoint and state which axis they occupy vs ours; "first to …" may not be used unchecked; if the core axis is taken, change axis or don't ship.

Division of labor in the other direction: the external brain may be the **judge or the idea generator**, but the drafting stays with the writing side (delegated drafts read like nobody and drift); its checklist items are executed as ordered, but its judgment / probability / quality opinions are **not** taken wholesale — co-judge them (blind independent verdicts first, then a scoring card: evidence anchored / falsifiable / risk-honest / actionable / compliant; outcomes: take theirs / take ours / merge / neither) and always take the more conservative, evidence-closer side on probabilities.

## 8. One-screen summary

| Layer | Buys | Costs |
|---|---|---|
| Contract (5 clauses) | think-before-write, no fabrication, falsifiable claims | measured: lifts creative/research work; **hurts finished prose** — see the failure map |
| Decision/execution split | expensive thinking only where it pays; specs that survive execution | a spec step up front |
| Status box + honest self-check | you can see where the thinking went; unearned ✓ is impossible | a few lines per task |
| Repeat-offender weighting | the pitfall list stops being decoration | bookkeeping per offense |
| Claims carry evidence | no phantom deliverables | write-back discipline |
| Three front sections for a second brain | delegated decisions stay on rails | package prep |

Rules before results: freeze the rules (criteria, thresholds, check order) **before** the run, and let the results be what they are.

## 9. Six patches for the decision layer (2026-12-08, from a dual-brain review)

> Source: a decision package reviewed by a second brain; both sides scored the proposal with the five-dimension card (5/5/5/5/5). These are **practice conventions, not measured claims**.

1. **Decision artifacts and overturn conditions.** Every claim that constrains downstream work leaves one structured line: `id / choice and reason / evidence location / what would overturn it / acceptance condition`. When new evidence triggers the overturn condition, return to that id and re-decide. If a single error would change the paper-level claim, escalate directly — no need to collect votes.
2. **Independent review and a "pending" exit.** Both brains first lock their own judgment, evidence location, and reason; then co-judge item by item. If a disagreement on "must fix" lacks key evidence, mark it **pending** and state what is missing; that item is deferred while the rest proceed.
3. **Execution acceptance gate.** Machine checks verify version, location, fields, and back-links. The question "does the revised claim still stand on the evidence" is re-checked by a reviewer against the original evidence. Machine + absolute path + byte count prove that a **file exists**; a section/line or figure anchor lets a human check the **specific claim**. Both layers are required.
4. **Cross-session recovery.** The status box / handoff note keeps four fields: `current manuscript version / last effective ruling / open items / next action`. On resume, check the version first; if the relevant section has changed, re-open only the affected ruling.
5. **Failure statistics.** Reuse the repeat-offender log. Tag every rework with its cause (spec omission / execution deviation / evidence change). Escalate by **independent occurrence count**; multi-round churn on one still-open defect counts as rework cost but **is not counted twice** (this prevents a false third-strike hard fail).
6. **Pre-registration for decision/execution mix changes.** In daily work, keep the two accounts separate. If the decision/execution mix is to be changed, pre-register comparable tasks, a quality floor for rulings, total tokens including rework, and a rollback condition. If the quality floor breaks, roll back even when the first round saved tokens. No such comparison is run by default.

**Not doing:** no weighted total over the four routing questions; no sixth scoring dimension; no standing third reviewer; no elevation of journal-style phrases into hard submission rules; no filling of cross-language/field quotas; no double-blind pre-registration for cheap word edits.

**Already landed elsewhere:** the review framework v1.3 carries two of these as concrete patches — a "how to judge it after the fix" acceptance line for every "must fix", and the blind-first ordering with sample-library positioning.
