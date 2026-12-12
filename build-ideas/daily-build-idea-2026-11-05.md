# daily-build-idea — 2026-11-05 (05:00 EST run)

## KB scan
- Read `~/workspace/user/github/sheldon-ai-work.md` (KB last scanned
  2026-11-02; surface-ledger first recorded there, created 2026-11-01).
- Prior pitches Oct 2–Nov 4 reviewed; nothing repeated. Most recent
  anchors: Oct 31 portfolio-brief-gate, Nov 1 redink-ui, Nov 2
  qqq-eval-suite, Nov 3 surface-ledger, Nov 4 signal-intelligence-system.
  scoring-pipeline last chosen Oct 22 (Deep Review arbiter) — rested
  14 days, longest-rested RedInk anchor, and the KB itself flags its
  gap: the LLM narrative-divergence pillar runs on Claude Sonnet 4.6
  per the README but the divergence code is not committed.
- Cloned `sheldongomes1/scoring-pipeline` (depth 1) to verify anchor
  facts today. The gap is bigger than the KB's note.

## Anchor chosen: scoring-pipeline (RedInk scoring, three-pillar anomaly scoring)
Repo facts (verified in clone today):
- README architecture documents Steps 1–7. Steps 1–2 exist in the repo
  (`flatten_bq.py`, `score_quarterly_anomalies.py` → BQ
  `quarterly_scores_detailed`, 1,352 rows). Steps 3–7 do NOT exist:
  no `generate_explanations.py`, no `score_narrative_divergence.py`,
  no `divergence_prompt.py` (both named in the README tree, lines
  147–150), no `compute_conviction.py`, no `build_master_output.py`,
  no `build_trend_table.py`. `src/qqq_scoring/` is only
  scorer.py (MCD Mahalanobis), features.py, review.py (driver
  summaries, deterministic), flatten*.py, upload.py.
- Grep for anthropic/claude/gemini/divergen across src/, scripts/,
  pyproject.toml returns NOTHING — zero LLM calls anywhere in the repo.
- Yet the README documents the LLM half as shipped: Step 3 analyst
  briefs (`anomaly_explanations`, 163 rows), Step 4 narrative
  divergence (`narrative_divergence`, 161 rows), Step 5 conviction
  synthesis (`conviction_scores`, 1,352 rows; ALERT ≥65: 32 filings),
  Step 6 `filing_intelligence` view + `top_anomaly_review_pack`
  (1,037 rows, used by redink-ui and qqq-eval-suite), Step 7
  `company_trend`. All tables in GCP project `qqq-anomaly-lab`,
  dataset `qqq_finance`.
- Step 4 spec (README lines 98–99): for qualifying filings, Claude
  receives the FULL MD&A text — no chunking, no RAG — and returns
  CONTRADICTS / CORROBORATES / NEUTRAL plus a verbatim cited passage
  and rationale. "CONTRADICTS is the highest-value signal: bad
  numbers, upbeat management."
- Ripe gap confirmed: the pillar whose verdict the UI surfaces and the
  eval suite judges was produced by code that is not in the repo. The
  161 stored divergence rows are unreproducible — nobody can re-run,
  re-eval, or audit how a CONTRADICTS was earned. And the acceptance
  gate already exists: qqq-eval-suite's 47 golden traces label
  `expected_narrative_alignment` (CONTRADICTS 32 / CORROBORATES 9 /
  NEUTRAL 6, verified Nov 2) — the exact verdict Step 4 produces.
  The gate was waiting for the code.
- Also verified today in a pm-confessional clone (candidate #3):
  `lib/integrations-gemini-direct/src/client.ts` line 20 pins
  `FLASH_MODEL = "gemini-2.5-flash"` (line 23 pins
  `FLASH_LITE_MODEL = "gemini-2.5-flash-lite"`). The Dec 1 reroute
  to gemini-3.5-flash-lite lands directly on that repo's tuned
  rerank-skip threshold — noted as a follow-up, not today's pitch.

## 7-day release scan (Oct 29–Nov 5, via web search today)
- Gemini API changelog, Nov 4, 2026: Voice remixing for Gemini 3.8
  TTS — not relevant to any repo; below the bar.
- Gemini API changelog, Nov 2, 2026: Gemini 2.5 Pro/Flash deprecated;
  Dec 1 reroute (2.5 Pro → gemini-3.8-flash, 2.5 Flash →
  gemini-3.5-flash-lite). Used as Nov 4's hook; not repeated as the
  hook today, but it sets a build constraint: the rebuilt Step 4
  pins its model string explicitly (gemini-4-argon) so no silent
  reroute can move its baseline later.
- Gemini API changelog, Oct 30, 2026: Computer Use GA — used Nov 1.
- Gemini API changelog, Oct 27, 2026: `gemini-api` CLI beta — used
  Nov 1–4 as runner, not the idea.
- Gemini 4 Argon (`gemini-4-argon`), GA Oct 13: 1M-token context —
  the full-MD&A-no-chunking pass the README specifies is exactly
  what a 1M context makes cheap — and introductory $2/$10 per 1M
  tokens through Nov 30, doubling to $4/$20 on Dec 1. THE timing
  hook: run the 47-trace acceptance sweep this month at half price.
  (Honest note: the same price deadline was Nov 2's hook, but for a
  different build — a generator sweep in qqq-eval-suite. Here it
  prices the acceptance run of a rebuilt pipeline step, not a sweep.)
- ADK Python 2.12.0 (Oct 13, covered Oct 26, never used as a chosen
  pitch): `require_confirmation` on workflow graph nodes, Model Armor
  tool-output screening, runtime service accounts for Agent Engine
  deploys. The confirmation-gate piece is the novel aspect's gate.
- No other new GA feature in the window beats the repo's own gap.

## Candidates (ranked)
1. CHOSEN — scoring-pipeline: rebuild the missing Step 4 (narrative
   divergence) in-repo as a Gemini managed-agent judge, gated by the
   47 golden traces. Depends on actual repo facts: the README's own
   Step 4 spec and tree names, the 161 stored rows as the regression
   baseline, the 47-trace suite as the acceptance gate, the zero-LLM
   grep as the proof the step is missing. No other repo has a
   documented-but-uncommitted pillar with a pre-built eval gate.
2. scoring-pipeline: rebuild Step 5 conviction synthesis as an ADK
   agent with BigQuery tools + confirmation gate before ALERT
   publishes. Passed over: Step 5's inputs (the LLM pillars) don't
   exist in-repo yet — you can't synthesize what isn't committed.
   Step 4 first; Step 5 is the natural next pitch once it lands.
3. pm-confessional: re-derive the rerank-skip threshold (cosine ≥
   0.70) and confidence bands against the Dec 1 rerouted model, since
   `FLASH_MODEL` pins gemini-2.5-flash (verified today). Passed over:
   same news hook as Nov 4's pitch, and a re-measurement is not a
   new capability. Logged here as a real follow-up: the pin is
   verified and the threshold was tuned on Flash behavior.
4. skill-gate: sweep Gem/skill instructions for 2.5 model strings
   ahead of Dec 1. Passed over: same as Nov 4's candidate #3;
   unverified whether skill-gate references 2.5 at all.
5. qqq-anomaly-lab: MD&A narrative-bundle quality gate for the
   agent's session input. Passed over: Oct 24 pitch recent; the gap
   is in scoring-pipeline, not the data layer.

## Chosen idea (ranked #1 of 5 candidates)
Title: [build] Rebuild the missing divergence pillar: Step 4 as a Gemini managed-agent judge, gated by the 47 golden traces

## Issue draft (saved, NOT filed — hard rule 2026-10-18)
- Title: `[build] Rebuild the missing divergence pillar: Step 4 as a Gemini managed-agent judge, gated by the 47 golden traces`
- Labels: muse + build
- Target repo: sheldongomes1/scoring-pipeline (the idea's own repo)
- Body sections: Pitched (2026-11-05), Where, What, Novel aspect,
  Why it matters, Smallest next step — full text in the chat message below.

## Chat message delivered (via run result; filing NOT attempted)
**Build idea for today** — Rebuild the missing divergence pillar: Step 4 as a Gemini managed-agent judge, gated by the 47 golden traces.
- Where: scoring-pipeline — two new files the README already names, `scripts/score_narrative_divergence.py` and `src/qqq_scoring/divergence_prompt.py`, writing to the existing BigQuery table `narrative_divergence` in project `qqq-anomaly-lab`, dataset `qqq_finance`. The acceptance gate is qqq-eval-suite's 47 golden traces, which already label `expected_narrative_alignment` (CONTRADICTS 32 / CORROBORATES 9 / NEUTRAL 6).
- What: The README documents Step 4 — full MD&A in, CONTRADICTS / CORROBORATES / NEUTRAL plus a verbatim cited passage and rationale out — and BigQuery holds 161 divergence rows it produced, but the code isn't in the repo: zero LLM calls anywhere in src/, scripts/, or pyproject.toml. The pillar whose verdict the UI surfaces and the eval suite judges is unreproducible. Rebuild it in-repo on Gemini 4 Argon, whose 1M-token context makes the README's full-MD&A-no-chunking pass cheap, and pin the model string explicitly so the Dec 1 reroute can't silently move the baseline. Run the 47-trace acceptance sweep this month while Argon's intro pricing ($2/$10 per 1M tokens) still holds — it doubles Dec 1.
- Novel aspect: The divergence judge runs as a Gemini managed agent on the Interactions API / Agent Engine — one stateful session per filing, the full MD&A held in session context, the verdict a turn in that session, and the stored interaction log as the receipt for every verdict, in the repo's own receipts style. And the consequential verdict is gated: a CONTRADICTS call — bad numbers, upbeat management, the highest-value signal in the stack — is held by an ADK 2.12 workflow confirmation node (`require_confirmation`) before it lands in BigQuery, and deterministic code verifies the cited passage appears character-for-character in the MD&A before the row writes. Agent proposes, human confirms, code verifies the citation — models extract and explain, code decides.
- Why it matters: The frontier lesson is that an eval gate is only as strong as the code it gates — qqq-eval-suite has judged divergence outputs for months while the step that produces them couldn't be re-run. To a Google hiring manager it reads as: he found the reproducibility hole in his own flagship pipeline, closed it with a managed agent whose every verdict carries a session receipt and a human-confirmed CONTRADICTS, and did it on the model whose 1M context makes the no-chunking design real.
- Smallest next step: Don't write the module yet — prove the loop on one filing. Take one of the 161 already-scored rows, pull its MD&A from GCS, run gemini-4-argon once with a draft prompt, and check the verdict and verbatim passage against the stored BigQuery row. One matching CONTRADICTS proves the rebuild before a line of pipeline code is written.
GitHub issue draft saved — it'll be filed on your next tap.
