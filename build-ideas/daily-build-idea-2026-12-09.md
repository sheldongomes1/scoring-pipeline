# Build idea — 2026-12-09 (issue draft saved, not filed)

## GitHub issue draft

- **Title:** `[build] Rebuild the missing Step 4 in SQL — and let an event-driven agent run it on every new filing`
- **Labels:** muse + build
- **Target repo:** `sheldongomes1/scoring-pipeline`

## Pitched (2026-12-09)

**Build idea for today** — Rebuild the missing Step 4 in SQL — and let an event-driven agent run it on every new filing.

- **Where:** `sheldongomes1/scoring-pipeline` — new `sql/narrative_divergence_aiagg.sql` (the AI.AGG query writing `qqq_finance.narrative_divergence`) + new `agents/divergence_agent.py` (ADK agent whose one tool is that BigQuery query, triggered by Eventarc on new filings), wired into `scripts/orchestrate.py` as Step 4.
- **What:** Step 4 is documented in the README but the code was never committed — `explanations/` doesn't exist on main, so the narrative-divergence pillar (Claude Sonnet 4.6 over full MD&A text, CONTRADICTS / CORROBORATES / NEUTRAL + verbatim cited passage) has no implementation in the repo, even though the `narrative_divergence` table holds 161 rows from a past run. Rebuild it as a single BigQuery query: `AI.AGG` (GA Dec 2, with the new `output_schema`) aggregates the MD&A narrative per filing and returns a typed STRUCT — verdict, divergence_score 0–100, verbatim cited passage, rationale — straight into the table the conviction step already expects. No Python LLM-call layer, no chunking (AI.AGG does multi-level aggregation internally), and token-based cost controls cap the 1,352-filing backfill.
- **Novel aspect:** the agent is event-driven, not batch. ADK v2.16.0 (shipped Dec 3) promotes `EventarcToolset` / `EventarcToolConfig` to stable, so a small LlmAgent can subscribe to new-filing events — a row landing in `qqq_anomaly.filings` — and run the divergence query on arrival, scoring the third pillar within minutes of a filing landing instead of waiting for the next orchestrated run. It's the first event-driven agent in his stack: every other agent he has is request/response or batch.
- **Why it matters:** closes the one documented-but-unbuilt pillar of the RedInk stack with a GA Google feature, and teaches the event-driven agent pattern — the shape production agent platforms are converging on — while qqq-eval-suite's 47 goldens can score the new pillar the same way they score the other two.
- **Smallest next step:** write the AI.AGG query for one filing (WBD Q2 2022, the redink-ui demo case, score 100) and compare its verdict + cited passage against the existing `narrative_divergence` row in BigQuery before wiring the agent.

## Candidates considered (ranked)

1. **Chosen — scoring-pipeline Step 4 via AI.AGG + Eventarc agent** (above). Ripest gap in the inventory: a README-documented step with no committed code.
2. qqq-anomaly-lab: BigQuery `AI.PARSE_DOCUMENT` / `AI.CHUNK_DOCUMENT` (also GA Dec 2) for a SQL-native RAG over 10-K PDFs. Rejected: the data layer already ingests EDGAR text; the gap is thinner than a wholly missing pipeline step.
3. portfolio-brief-gate: Gemini 4 long-term implicit cache (prefixes kept up to 12h, reported Dec 4) to cache the brief context across gate runs. Rejected: only a secondary source (astanahub digest of the changelog) so far, no primary verification; and the gate's value is in judging, not caching.
4. coherence-gate: ADK 2.16 `GeminiDecisionsClassifier` routing for the decide_and_explain stage. Rejected: Decisions API already anchored Dec 5 (deferred tier) and Dec 8 (eval-suite Layer 2) — too close.
5. skill-gate: ADK 2.16 `load_skill_from_markdown` to load the skill under test from text at eval time. Rejected: skill-gate was already anchored Dec 1 (harness-matrix); the angle is thinner than the missing-pillar gap.

## Verification (read-only, this run)

- scoring-pipeline repo, live Dec 9: README (fetched via GitHub API) documents Step 4 `score_narrative_divergence.py` → BQ `narrative_divergence` (161 rows) and lists `explanations/` in its repo-structure section — but the root tree listing shows only `.agents/skills`, `.claude`, `output`, `scripts`, `src/qqq_scoring`, and `github.com/sheldongomes1/scoring-pipeline/tree/main/explanations` returns 404. The divergence code is not committed; the README's Steps 3–5 files (`generate_explanations.py`, `score_narrative_divergence.py`, `compute_conviction.py`, `prompt_template.py`, `divergence_prompt.py`) are all absent from the tree. Current commit `17725677`, 4 commits total, created 2026-04-04. (Unauthenticated GitHub API hit its rate limit mid-check; the tree page + 404 are the verification.)
- Hook verified: BigQuery `AI.AGG()` GA with `output_schema` structured output + token-based cost controls, Google Cloud Blog, published Dec 2, 2026 — primary source. Each group's response capped at 10,000 tokens; `NOT NULL` fields recommended.
- Hook verified: ADK v2.16.0 (Dec 3, 2026) promotes `EventarcToolset` / `EventarcToolConfig` to stable — GitHub release notes for google/adk-python 2.16.0.
- Note: the README's Step 4 says "the full MD&A is passed directly — no chunking, no RAG"; AI.AGG's internal multi-level aggregation is the direct replacement for that design choice, worth calling out in the issue — the rebuild changes the mechanism, not just the host.

## Filing status

Issue draft saved here, NOT filed — hard rule (2026-10-18). Filing is on Sheldon's tap from main chat.
