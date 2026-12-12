# Daily build idea — 2026-12-12

## Chat message (to be delivered in main chat)

**Build idea for today** — Teach the analytics agent what "conviction" means: golden queries for RedInk in Knowledge Catalog
- Where: `sheldongomes1/scoring-pipeline` — new `catalog/` (metric definitions + golden queries as versioned SQL, sourced from `src/qqq_scoring/scorer.py` and `features.py`), published to Knowledge Catalog over the BigQuery tables (`qqq_finance.narrative_divergence` and the conviction/anomaly tables), plus `catalog/golden_questions.yaml` as the eval set.
- What: Google's Dec 10 technical guide wires Knowledge Catalog into Gemini Enterprise so agents retrieve a metric's trusted formula, verified join path, and backing table in one context call instead of guessing — and its best-practices doc names the failure mode directly: "agent using the wrong definition of a metric or joining on incorrect keys," fixed by curating glossaries and golden queries (pre-verified sample SQL) in the catalog. RedInk is built for that failure: conviction score, MCD Mahalanobis distance, Beneish M-Score, and narrative-divergence verdict are four different numbers an analyst question like "which filings are most anomalous this quarter?" could silently mean, and today those definitions live only in `scorer.py` and the README — invisible to any agent querying BigQuery. Publish each as a catalog metric with synonyms ("anomalous," "flagged," "worth reading") and a golden query per question shape, so the agent grounds on your definitions before it writes SQL.
- Novel aspect: context retrieval as an agent step, with your eval discipline on top. The agent's first move is no longer text-to-SQL from schema alone — it's a catalog lookup for the trusted formula and golden query, then SQL generation constrained by both. Score it the skill-gate way: 10–15 golden questions with frozen expected result sets, binary PASS only if the returned rows match exactly, run k times — metric-definition drift becomes a counted failure, not a vibe. That's the frontier pattern Google is shipping (semantic context layer + conversational analytics) met by the one thing most demos skip: a holdout set that proves the agent used the right definition.
- Why it matters: every finance team pointing an agent at BigQuery hits definition drift first; you've already built the definitions and the golden-set discipline in separate repos. To a Google Data Cloud / Gemini Enterprise hiring manager it reads as: he took the Dec 10 context-layer launch and built its verification layer on a real financial dataset, not the Snowflake/Databricks sample data.
- Smallest next step: write the four metric definitions and 10 golden queries as SQL in `catalog/`, run them against BigQuery, and freeze the expected results — no Gemini Enterprise access needed for that step; catalog publication and the agent eval follow once the goldens exist. (Caveat: the Knowledge Catalog–Gemini Enterprise integration and context sets are preview; semantic-model ingestion itself is GA.)

GitHub issue draft saved — it'll be filed on your next tap.

## Issue draft (NOT filed — hard rule 2026-10-18)

- Title: `[build] Teach the analytics agent what "conviction" means: golden queries for RedInk in Knowledge Catalog`
- Labels: `muse` + `build`
- Target repo: `sheldongomes1/scoring-pipeline`
- Pitched: 2026-12-12

### Where
`sheldongomes1/scoring-pipeline` — new `catalog/` directory: `catalog/metrics.yaml` (conviction score, Mahalanobis distance, Beneish M-Score, narrative-divergence verdict — formula, backing table, synonyms, grain, freshness), `catalog/golden_queries/*.sql` (one pre-verified query per analyst question shape), and `catalog/golden_questions.yaml` (question → golden query → frozen expected result hash). Definitions sourced from `src/qqq_scoring/scorer.py` / `features.py` (verified live today: `src/qqq_scoring/` holds `features.py`, `flatten.py`, `flatten_bq.py`, `review.py`, `scorer.py`, `upload.py`; `scripts/` holds `score_quarterly_anomalies.py` et al.). Published to Knowledge Catalog over the existing BigQuery datasets; no change to scoring code or tables.

### What
Hook, verified on primary sources today: Google Cloud's Dec 10, 2026 technical guide ("From borderless data to borderless context") demonstrates Knowledge Catalog feeding Gemini Enterprise — the agent looks up business context through the Knowledge Catalog integration (preview), then queries through BigQuery; context sets (preview) link semantic models to tables. The Data Cloud connectors best-practices doc states the failure mode and fix verbatim in substance: wrong metric definition / incorrect join keys → curate glossaries and golden queries in Knowledge Catalog; golden queries provide certified SQL join syntax. Knowledge Catalog semantic-model/metric ingestion is GA (LookML, dbt MetricFlow, Snowflake/Databricks views, etc.); Gemini Enterprise, BigQuery conversational analytics, and custom agents retrieve a metric's trusted formula, verified join path, and backing table in one context call.

The gap: RedInk's four scores are precisely the kind of overloaded vocabulary that drifts — "anomalous" could mean conviction, Mahalanobis, Beneish, or a CONTRADICTS divergence verdict, each at a different grain. Those definitions exist only as Python in `scorer.py`/`features.py` and README prose. Any conversational-analytics agent pointed at the BigQuery tables today invents the definition at query time.

Build:
1. **Metric definitions** — one catalog entry per score: exact formula/pillar weights, backing table + column, grain (company-quarter), synonyms an analyst would actually say, and explicit non-synonyms ("conviction is not the Beneish M-Score").
2. **Golden queries** — 10–15 analyst questions ("most anomalous filings this quarter," "CONTRADICTS verdicts with conviction above X," "Beneish flags that Mahalanobis missed") each with certified SQL and frozen expected results.
3. **Agent eval** — ask the questions through BigQuery conversational analytics / Gemini Enterprise (or an ADK agent retrieving catalog context), binary PASS only on exact result-set match, k runs per question, counts only. Hold out ~30% of questions from anything the agent sees during curation.

### Novel aspect
Context retrieval as a first-class agent step: catalog lookup (trusted formula + golden query) before SQL generation, instead of text-to-SQL from raw schema. The eval layer is the differentiator — golden questions with frozen results turn "the agent used the right definition" into a binary, repeatable measurement, extending the skill-gate/qqq-eval-suite discipline to the semantic layer Google just shipped.

### Why it matters
Definition drift is the first failure every enterprise analytics agent hits, and Google's own docs now prescribe golden queries as the fix. Building that fix on a real SEC-filing dataset — with a holdout eval proving it works — is a Data Cloud / Gemini Enterprise signal, not a sample-data demo.

### Smallest next step
Write `catalog/metrics.yaml` + the first 10 golden queries, run them in BigQuery, freeze expected results (hash + row count). Catalog publication comes after; the goldens are the asset either way.

## Candidates considered (ranked)
1. **Chosen — scoring-pipeline Knowledge Catalog golden queries** (above). Fresh Dec 10 hook, GA semantic layer, definitions-drift gap is real and repo-specific.
2. coherence-gate: migrate Gemini extraction leg to Gemini 4 Hydrogen at Jan 1 Flash-price parity, with `cache_control` policy per stage before the Jan 12 cache-write tax (Dec 11 changelog; SDK opt-out shipped Dec 9). Rejected for today: cost theme already anchored Dec 5 (deferred tier) and coherence-gate Dec 5–6; strong candidate closer to Jan 1.
3. portfolio-brief-gate: publish as a skill in Gemini Enterprise Workflow Builder (Dec 9 release notes: add skills to a Gemini Agent step). Rejected: needs Gemini Enterprise access to implement today; repo is skill-only, thinner code surface.
4. ProductMangementOS: expose its MCP server as a grant-scoped connector for Gemini minis (300+ MCP connectors announced Dec 10). Rejected: "psis" anchor still unconfirmed, repo untouched since Feb 2026.
5. pm-confessional: `cacheControl: OFF` via @google/genai v3.9.0 (Dec 9) on rerank calls. Rejected: rerank prompts likely under the 4,096-token cache minimum, and pm-confessional anchored Dec 7.

## Verification (read-only, this run)
- Inventory read first (`~/workspace/user/github/sheldon-ai-work.md`, scanned 2026-12-07, 16 repos); last 7 pitches (Dec 5–11) checked to avoid repeats.
- scoring-pipeline structure verified live via connected GitHub account, read-only (`src/qqq_scoring/scorer.py`, `features.py` present).
- Hook verified on Google Cloud primary sources: Dec 10 Knowledge Catalog–Gemini Enterprise guide; Data Cloud connectors best-practices doc (golden queries); What's new with Google Data Cloud (semantic ingestion GA, context sets preview).
- No GitHub write made. Issue draft saved here only.
