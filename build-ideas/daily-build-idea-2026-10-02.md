# Daily build idea — 2026-10-02

Source: scoring-pipeline issue #3 (filed Oct 16, 2026; no local draft file existed for this date, so this file is copied from the issue).

## [build] Implement the missing narrative-divergence pillar (Vertex Gemini agent-as-judge)

**Pitched:** 2026-10-02 (daily build idea)

**Where:** `scoring-pipeline` — implement the missing `score_narrative_divergence.py` (LLM narrative-divergence pillar; README describes Claude Sonnet 4.6 but the divergence code is not committed).

**What:** Build the third scoring pillar: LLM narrative-divergence on Vertex Gemini 3.8, hosted as an Agent Engine agent-as-judge, with verdicts and receipts landing in BigQuery alongside the MCD Mahalanobis + Beneish M-Score pillars.

**Novel aspect:** Agent-as-judge on Agent Engine — the judge leaves a local CLI and becomes provisioned agent infrastructure.

**Why it matters:** Completes the three-pillar conviction score; a Google hiring manager sees end-to-end eval-first AI in finance.

**Smallest next step:** Draft `score_narrative_divergence.py` against the golden 10-Q set with binary divergence checks before any agent hosting.
