# Reply card templates (2026-12-21 conventions)

> Companion to `docs/decision-layers.md` §4 and §10.1. Practice conventions, not measured claims.

## Three hard rules

1. **Conclusion first** — the first line is a verdict line from a fixed vocabulary.
2. **Details sink into files** — lists, hashes, evidence and uncovered scope go to the file; chat gets the conclusion, at most three points, and one main-file line.
3. **Fixed skeleton** — the same kind of task always gets the same card; never mix or stack layouts.

## Quick reference

- Line caps: L0 1–2 lines / L1 ≤8 lines / L2 ≤10 lines / L3 ≤6 lines.
- At most 3 blocks: what was done / key results / what you must decide; ≤3 bullets each.
- No wide tables in chat (if unavoidable: ≤3 columns, cells ≤12 characters; long sentences / paths / hashes become bullets).
- Files, hashes and URLs do not clutter the body: one line `main file name (N bytes, sha8)`; no absolute paths in chat.
- Mechanism bar (default, 1 line): `🧭 mechanism｜decision ✅/⏸｜execution ▶｜routing self/delegated｜self-check ✓○`; expanded status box only for high-risk tasks and wrap-up; no bar for trivial work.
- Background jobs are not reported one by one: aggregate into one "batch v/N done" line.
- Do not drop caveats (uncovered scope / criteria / "to verify") to look short: move them to the file and link from the card.

## L0 · one-line receipt (trivial work)

```
✅ done: <one line per item>
```

## L1 · completion / progress card (default)

```
✅ done｜<object>: <one-line conclusion>
🧭 mechanism｜decision ✅｜execution ▶｜routing self｜self-check ✓○
· done: <1–2 bullets, one line each>
· key result: <2–3 short numbers or verdicts, no long paths>
· your call: <none / one item, point to L2>
📄 <main file> (<N> B, <sha8>)
```

Verdict words: done / in progress / pending check / decision needed / failed.

## L2 · decision card (only when a real ruling is needed)

```
❓ decision needed｜<the question in one line>
1) <option A>: <consequence>
2) <option B>: <consequence>
Recommendation: <A/B>, because <one reason>
```

## L3 · risk card

```
⚠️ <object>｜<the risk in one line>
Impact: <who / what is affected>
Suggested first step: <what to do first>
Details: <file>
```

## L4 · long report (do not paste)

- Chat shows the L1 card plus the main file only.
- When the user says "expand <section>", paste that section (≤30 lines).
- Uncovered scope, evidence tables, bytes/sha8 and URLs stay in the file.

## Boundaries

- Brevity never justifies deleting "uncovered scope / criteria / to-verify" — move them to the file and say "see file".
- The evidence chain (bytes / sha8 / absolute paths) is mandatory: it moves from chat body to the product line and the file, it is not deleted.
- The mechanism bar replaces the full status box by default; high-risk tasks and wrap-up still expand the full box.
- Emoji are verdict markers only; if a terminal renders them poorly, fall back to plain `[done] [to verify] [decision needed]`.
