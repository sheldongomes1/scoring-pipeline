# daily-build-idea — 2026-10-22 (05:00 EDT run)

## KB scan
- Read `~/workspace/user/github/sheldon-ai-work.md` (12 repos; KB last scanned 2026-10-19).
- Prior pitches Oct 2–21 reviewed; nothing repeated. Most recent anchors: Oct 19 scoring-pipeline
  (single ADK divergence agent on Gemini 4 Argon), Oct 20 coherence-gate (Harness²),
  Oct 21 portfolio-brief-gate (standing watchdog + memory profiles).
- Cloned `sheldongomes1/scoring-pipeline` (depth 1) to verify anchor facts today.

## Anchor chosen: scoring-pipeline (RedInk stack)
Repo facts (verified in clone today):
- `src/qqq_scoring/scorer.py`, `features.py`, `review.py`, `flatten_bq.py`; CLI in
  `scripts/score_quarterly_anomalies.py`, `scripts/build_review_pack.py`.
- README documents Step 4 ("score_narrative_divergence.py → MD&A divergence → BQ
  narrative_divergence", lines 44/98/147; table schema at line 124: label + cited
  passage + rationale) — but `score_narrative_divergence.py` and `divergence_prompt.py`
  are NOT in the repo. The tree still lists them; the gap found on Oct 2 is still open.
- Ripe gap confirmed: the entire narrative-divergence pillar of the three-pillar system
  is README-spec, no committed code.

## 7-day release scan (Oct 15–22, via memory + web search today)
- Deep Review (Google Research, launched Oct 14 at Research@ Mountain View, verified Oct 15):
  autonomous MULTI-AGENT verification for technical documents — structure/notion extractor →
  specialized sub-agents (math verification, logical flow/fallacy detection, empirical
  grounding/citation audit) → cross-verification arbiter emitting severity-ranked findings.
  Benchmarks: 84.6% proof-error detection (vs 63.8% single-pass, 71.4% human reviewers),
  false-positive alarm rate suppressed to 6.2% by the arbiter (vs 28.5% single-pass).
  Officially covers "financial reports." Free 2 reviews/week; developer API = own Gemini key
  at standard Gemini 4 Argon pricing ($2/M input, $12/M output).
- Gemini 2.5 models retired on Vertex AI Oct 20 (platform now "Gemini Enterprise Agent Platform");
  Gemini Enterprise Agent GA expected end of Oct — below the GA bar as an anchor.
- No other material GA developer features in the window (Gemini 4 Argon was Oct 13; Harness²
  used Oct 20; VeriHarness surfaced Oct 20).

## Candidates (ranked)
1. CHOSEN — scoring-pipeline: Deep Review–style multi-sub-agent Step 4. Distinct from Oct 19's
   pitch (single ADK agent rehost of divergence on Argon): this is a different architecture —
   role-specialized sub-agents + a cross-verification arbiter with explicit false-positive
   suppression, patterned on Deep Review, producing the README's exact schema
   (label + cited passage + rationale) into BigQuery `narrative_divergence`. Depends on actual
   repo code: `features.py`/`flatten_bq.py` for numeric grounding, `scorer.py` scores,
   `review.py` review packs, README lines 44/98/124/147 as the spec, WBD Q2 2022 as the demo
   filing.
2. pm-confessional — Deep Review arbiter pattern for RAG answer auditing (quote-fidelity +
   grounding sub-agents + arbiter). Discarded: weaker on the must-depend-on-anchor-code rule
   (any RAG app could do it); anchor already healthy and #4 still open.
3. qqq-anomaly-lab — pre-ingest "Deep Review lite": XBRL-vs-HTML-vs-accession consistency
   sub-agents blocking precompute on gaps. Discarded: adjacent to Oct 6's durable-agent pitch;
   weaker frontier signal this week.
4. skill-gate — discarded: Nov 17 Gems→Skills verification is commissioned live work; a separate
   pitch adds noise.
5. "psis" — still unconfirmed (likely ProductMangementOS); Sheldon closed its backfill issue
   Oct 17. Not anchored.

## Issue draft (NOT filed — per 2026-10-18 hard rule: no GitHub writes during the 5am run)

- Target repo: `sheldongomes1/scoring-pipeline`
- Title: `[build] Deep Review–style multi-agent narrative divergence: sub-agent ensemble + cross-verification arbiter for Step 4`
- Labels: `muse`, `build`

### Body

**Pitched:** 2026-10-22 (daily build idea)

**Where:** `sheldongomes1/scoring-pipeline` — new `src/qqq_scoring/divergence/` module:
`extractor_agent.py` (maps MD&A claim hierarchy + verbatim passages),
`numeric_grounding_agent.py` (each claim checked against `features.py`/`flatten_bq.py`
financial features via BigQuery tool access — binary PASS/FAIL per claim, verbatim evidence),
`consistency_agent.py` (MD&A claims vs risk factors/footnotes of the same filing),
`arbiter.py` (cross-verification arbiter: resolves sub-agent disagreements, suppresses
false positives, emits severity-ranked divergence findings → BigQuery `narrative_divergence`
in the README's exact schema: label + cited passage + rationale, line 124).
Entry point: `scripts/score_narrative_divergence.py` — the README-named file the tree
already references but nobody has committed. Gated by golden traces in the qqq-eval-suite
style: planted discrepancies (catch rate) + clean fields (false-flag rate held flat —
the arbiter is the explicit false-positive budget, Deep Review's 6.2% lesson).

**What:** Finally commit Step 4 — but not as a single LLM call. Google Research's Deep
Review (launched Oct 14, covers financial reports) decomposes document verification into
role-specialized sub-agents adjudicated by an arbiter, beating single-pass prompting
84.6% vs 63.8% on error detection while cutting false alarms 28.5% → 6.2%. Implement
that pattern in-repo with ADK agents: extractor → numeric grounding + internal consistency
sub-agents → cross-verification arbiter. The arbiter is the frontier mechanism — it's
what turns three noisy judges into one trustworthy divergence label per filing.

**Novel aspect:** a sub-agent ensemble with a disagreement-resolving, false-positive-
suppressing arbiter. Sheldon's nearest pattern is coherence-gate's dual-family extraction
(two models doing the SAME task); he has never built role-specialized sub-agents
adjudicated by an arbiter, nor an explicit false-positive budget as architecture. This is
Deep Review's exact design — verification decomposed by role, not replicated by model —
implemented against his own 94-company, 1,352-filing corpus.

**Why it matters:** closes the repo's largest committed hole (README-spec Step 4) using
Google Research's own document-verification pattern. Reads to a Google hiring manager as
"he re-implements a Google Research system against his own golden data" — and it hits
the "Did it finish?" thesis directly: the arbiter exists because single-pass judges cry
wolf.

**Smallest next step:** read README lines 98–147 for the Step 4 spec; write
`divergence/numeric_grounding_agent.py` first and hand-verify its claim-vs-features
rulings on one filing (WBD Q2 2022, the repo's own demo case) before adding the arbiter.

---
Filing: standing-approved 2026-10-16; files from main chat on Sheldon's tap.

## Notes
- Cleaned up /tmp/repo-scan after verification.
