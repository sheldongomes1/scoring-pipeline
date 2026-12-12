# Daily build idea — 2026-11-24

## Chat message (delivered in main chat)

**Build idea for today** — Commit the missing divergence leg as a slice-first Gemini judge
- Where: `sheldongomes1/scoring-pipeline` — new `explanations/score_narrative_divergence.py` (+ `divergence_prompt.py`), the Step 4 the README describes but was never committed.
- What: Google launched native file slicing in the Gemini API yesterday (Nov 23): upload each 10-Q once via the Files API, and the judge requests only the MD&A pages by page range, `page_text` layer — billed only for the tokens it inspects, instead of feeding the full MD&A to Claude as Step 4 does today. The verdict keeps the same shape (CONTRADICTS / CORROBORATES / NEUTRAL + verbatim cited passage + rationale) and lands in the same `narrative_divergence` BigQuery table, so Steps 5–7 and redink-ui need no changes.
- Novel aspect: Agent-driven evidence selection. The model is handed the filing's page count and requests the slices it needs inside `function_result` — the judge decides what evidence to look at, round by round, instead of receiving a pre-chunked blob. Every slice request (which pages, which layer, which resolution) is logged as a receipt, and qqq-eval-suite gets a slice-fidelity check: same verdict on sliced pages vs the full MD&A. Sheldon has never built an agent that chooses its own evidence window; his judges have always been handed the whole document.
- Why it matters: The divergence leg is the one pillar that has never been committed, and the filing is the most expensive input in the pipeline — 1,352 filings, full MD&A each. To a Google hiring manager it reads as: he took the feature Google shipped yesterday and used it to close the one uncommitted gap in his own three-pillar system, with the cost and the evidence selection both measured.
- Smallest next step: Take one ALERT filing (the WBD Q2 2022 demo filing, score 100), upload its 10-Q via the Files API, and run the divergence prompt twice — once on the sliced MD&A pages and once on the full MD&A — and compare verdict + cited passage. If they agree, the leg is real; then commit `score_narrative_divergence.py` with the slice loop.

GitHub issue draft saved — it'll be filed on your next tap.

## Issue draft (NOT filed — hard rule 2026-10-18)

- Title: `[build] Commit the missing divergence leg as a slice-first Gemini judge`
- Labels: `muse` + `build`
- Target repo: `sheldongomes1/scoring-pipeline`
- Pitched: 2026-11-24

### Where
`sheldongomes1/scoring-pipeline` — new `explanations/score_narrative_divergence.py` and `explanations/divergence_prompt.py` (Step 4 of the pipeline as the README describes it), reading 10-Q PDFs from GCS via the upstream `qqq-anomaly-lab` data layer and writing to the `narrative_divergence` table in BigQuery dataset `qqq_finance` (project `qqq-anomaly-lab`).

### What
Google launched native file slicing controls in the Gemini API on Nov 23, 2026 (blog.google, Rohan Doshi — verified on the primary source today). Upload a file once via the Files API, then request only the part the model should inspect: PDFs/Office docs take a page range (`start_page`, `end_page`), a resolution (low/medium/high) and a content layer (`page_text` or `page_image`); spreadsheets take a sheet index + cell range (`visible_cells`) and data/formula/visual layers; video/audio take time clips. Tokens are billed only for what the model inspects. The controls work across all Gemini 4 models, and tools can return sliced pages inside `function_result` — the model automatically receives page counts and worksheet names so it can request narrower ranges later.

The gap, verified today in the live repo via the connected GitHub account (read-only):

- The README describes a seven-step pipeline. Step 4 — narrative divergence — says: "For qualifying filings, Claude receives the full MD&A text and asks: does management's language match what the numbers show? Returns CONTRADICTS / CORROBORATES / NEUTRAL plus a verbatim cited passage and rationale. The full MD&A is passed directly — no chunking, no RAG." `CONTRADICTS` is called the highest-value signal: bad numbers, upbeat management.
- That step's code is not in the repo. The root listing has `scripts/` (only `build_review_pack.py`, `flatten_bq.py`, `flatten_gcs.py`, `score_quarterly_anomalies.py`), `src/qqq_scoring/` (`__init__`, `features`, `flatten`, `flatten_bq`, `review`, `scorer`, `upload`), and the README's own structure diagram lists `explanations/score_narrative_divergence.py`, `explanations/divergence_prompt.py`, `explanations/generate_explanations.py`, `explanations/compute_conviction.py` and `scripts/orchestrate.py` — none of which exist. A direct read of `explanations/` returns "does not exist". The README also lists a `narrative_divergence` BigQuery table (161 rows) and a `conviction_scores` table (1,352 rows), so the leg ran at some point — but its code was never committed, and the Nov 21 run already noted "commit the divergence code" as a gap with no fresh hook. Yesterday's launch is the hook.

Build it as a Gemini slice-first leg instead of re-committing the Claude full-text version:

1. **Upload once** — each qualifying 10-Q goes to the Files API once (from GCS, where `qqq-anomaly-lab` already lands it) and the URI is reused across turns; the 48-hour Files API retention fits a quarterly scoring run.
2. **Slice the MD&A** — the divergence agent requests the MD&A page range (and the risk-factors pages when the numbers point there) with the `page_text` layer at low resolution; billed only for the inspected pages, not the whole filing.
3. **Same verdict shape** — CONTRADICTS / CORROBORATES / NEUTRAL + verbatim cited passage + rationale, written to the existing `narrative_divergence` table, so Steps 5 (conviction), 6 (master output) and 7 (trend table) and `redink-ui` need no changes.
4. **Slice receipts** — log every slice request (filing, page range, layer, resolution, tokens billed) next to the verdict, so the cost saving is measured per filing, not claimed.

### Novel aspect
Agent-driven evidence selection — the judge chooses its own evidence window. The model receives the filing's page count and asks for narrower slices inside `function_result`, round by round: MD&A first, then risk factors only if the numbers point there, then a second pass at higher resolution only if the cited passage is ambiguous. That is the agentic version of "models extract and explain; code decides": the slice requests are tool calls the agent makes, and they become receipts. Sheldon has built judges that are handed the whole document (this leg), judges that are handed a pre-chunked blob, and post-hoc verifiers — he has never built an agent that decides what evidence to inspect and is then graded on whether the narrower view changed the verdict. The qqq-eval-suite pairing is the slice-fidelity check: same filing, sliced MD&A vs full MD&A, verdict + cited passage must agree — a binary PASS/FAIL over the existing 47 golden traces' filings, in his own discipline.

### Why it matters
The divergence leg is the one pillar of the three-pillar system that has never been committed, and the filing is the most expensive input in the pipeline — 1,352 filings, full MD&A each, at Claude Sonnet 4.6 rates. To a Google hiring manager it reads as: he took the feature Google shipped yesterday and used it to close the one uncommitted gap in his own system, with the cost saving and the evidence selection both measured rather than asserted — and the dual-family story survives, since the leg can run Gemini-sliced against the Claude full-text verdicts already in BigQuery.

### Smallest next step
Don't write the module yet — prove the slice first. Take one ALERT filing (the WBD Q2 2022 demo filing, score 100, already the redink-ui demo), upload its 10-Q via the Files API, and run the divergence prompt twice: once on the sliced MD&A pages (`page_text`, low resolution) and once on the full MD&A. Compare verdict + cited passage. If they agree, the leg is real and the module is worth committing; if they disagree, the disagreement itself is the first slice-fidelity eval case.

### Caveats (from the primary source)
- Slicing does not relax upload limits: 50 MB per file, 1,000 pages per PDF — a 10-Q fits comfortably, but the limit applies to the whole upload even when only a slice is inspected.
- Files API uploads are stored for 48 hours; a scoring run that spans longer must re-upload.
- The feature is live in Google AI Studio and the Gemini platform (and Vertex AI per the launch post's description); it covers Gemini 4 models, with the document/spreadsheet controls also supporting Gemini 3.
- Slicing is not redaction: the whole file is uploaded to Google even though only the slice is billed and inspected.

### Eval for the build itself
Slice-fidelity over the golden filings: sliced-MD&A verdict vs full-MD&A verdict (binary agree/disagree), cited-passage overlap, and tokens billed per filing (sliced vs full). The honest measure is the disagreement count and the measured token saving, not the launch-day claim.

## Candidates considered and ranked

1. **scoring-pipeline + Gemini file slicing on the uncommitted divergence leg (CHOSEN).** Gap verified live today (no `explanations/` dir; README Step 4 describes full-MD&A-to-Claude; divergence code uncommitted — a gap the Nov 21 run already named but had no hook for). Hook verified on the primary source (blog.google, Nov 23, 2026, live in AI Studio + Gemini platform). New agentic pattern for Sheldon (agent-chosen evidence slices via `function_result`, slice receipts), exact new files named, measurable on the existing `narrative_divergence` table and the WBD demo filing. Anchor area (RedInk stack) last used Nov 18–21 for adjacent ideas, but this is a different repo in the stack (scoring-pipeline) and a different, verified-absent file.
2. **qqq-eval-suite + slice-fidelity eval (folded into the chosen idea).** The eval for the leg above: sliced vs full verdict agreement over golden filings. As a standalone pitch it is second-order — it evaluates a leg that does not exist yet — so it rides as the chosen idea's eval rather than its own idea.
3. **coherence-gate + file slicing on term-sheet PDFs.** Slice only the economics pages (coupon, barrier, maturity) instead of the whole term sheet. Passed over: coherence-gate's extraction is deliberately dual-family (Gemini + Claude, fields auto-clear only where both agree); slicing is Gemini-only, so it breaks the symmetry that is the repo's core design. Coherence-gate was also the Nov 21 rejected anchor (tool-free by design); the same discipline applies.
4. **pm-confessional + audio slicing of podcast episodes.** Clip Lenny's episodes by time offset and let the agent request only the confessional segments. Passed over: repo stale since May 30, the RAG runs over transcripts not audio, so the rebuild is larger than a leg; and the Nov 23 run already passed over the pm-confessional Sessions/Memory Bank variant on staleness grounds.
5. **surface-ledger + file slicing.** No documents in the loop — the ledger works on JSON surface records and BigQuery evidence; no fit.
6. **Antigravity Carbon-for-Pro (Nov 23) / AI Mode Personal Intelligence to Wallet + Drive (Nov 23).** Real launches, no repo anchor — neither is implementable as a build in Sheldon's repos today. Noted in the release scan only.

## Release scan (Nov 17–24 window)
- **Gemini API file slicing controls + native Office/OpenDocument upload (Nov 23, blog.google — THE hook, verified on the primary source today).** Page ranges, sheet/cell ranges, media time clips, content layers, resolution; billed only for inspected tokens; `function_result` slice requests; all Gemini 4 models. Pre-announced in the public API spec Nov 16–17 (leak stage, unverified then); now launched and documented.
- Antigravity: Gemini 4 Carbon opens to paid AI Pro subscribers, Hydrogen to all users, quotas reset (Nov 23, Varun Mohan on X / 9to5Google — already alerted by the Nov 23 23:03 monitor run). No repo anchor.
- Semantic governance policies AgentDojo results (Nov 23, Google Developers Blog — already alerted Nov 23 23:03; used for yesterday's build idea). Not reused.
- AI Mode Personal Intelligence expands to Wallet (rolling out), Drive + Gemini app (coming weeks) (Nov 23, blog.google — already alerted Nov 23 17:03). No repo anchor.
- "Google officially launches Gemini 3" (en.45ux.com, re-dated) — discarded: content-farm re-coverage inconsistent with the established timeline (Gemini 4 family launched Nov 10–18, 2026; Gemini 3.x is the prior generation with a Jan 1, 2027 price doubling already recorded). Not a new launch.
- No new harness/eval frameworks in the window; no new deprecations; watch items unchanged (Dec 2 Kilpatrick harness-subscription teaser, Antigravity third-party removal Nov 30, Dec 1 Gemini 2.5 auto-route, Nov 30 Argon/Carbon intro-pricing end).

## Run notes
- Research read-only. No GitHub writes of any kind during this run (hard rule 2026-10-18). No issue filed; draft saved here and in today's memory entry.
- Repo state verified live: scoring-pipeline via the connected GitHub account (`/opt/hatch/bin/github`, `get_file_contents`, read-only). Root listing, `src/qqq_scoring/` listing, `scripts/` listing, full README read; `explanations/` confirmed absent. Note: the connector's `search_code` rejected the call on argument validation (`query` vs `q`) — not used; all gap claims rest on the direct directory/file reads.
- The Jev bakeoff decision thread is untouched by this idea: no entrant, no re-run, no promotion-gate change. The Nov 4 Jev promotion-gate draft + Jev identity question remain blocked on Sheldon's decision, as before.
