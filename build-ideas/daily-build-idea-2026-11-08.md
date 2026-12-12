# daily-build-idea — 2026-11-08 (05:00 EST run)

## KB scan
- Read `~/workspace/user/github/sheldon-ai-work.md` (KB last scanned
  2026-11-02; surface-ledger first recorded there, created 2026-11-01).
- Prior pitches Oct 2–Nov 7 reviewed; nothing repeated. Most recent
  anchors: Oct 31 portfolio-brief-gate, Nov 1 redink-ui, Nov 2
  qqq-eval-suite, Nov 3 surface-ledger, Nov 4 signal-intelligence-system,
  Nov 5 scoring-pipeline, Nov 6 skill-gate, Nov 7 pm-confessional.
  scoring-pipeline last chosen Nov 5 (Step 4 rebuild) — re-anchored
  today because the gap is a different, independent capability (read/
  query over live tables, not a rebuild of missing pipeline code).

## Anchor chosen: scoring-pipeline (RedInk scoring, three-pillar anomaly scoring)
Repo facts (verified in a fresh clone today, read-only):
- README architecture documents Steps 1–7; only Steps 1–2 code is
  committed (`scripts/flatten_bq.py`, `scripts/score_quarterly_anomalies.py`
  plus `build_review_pack.py`, `flatten_gcs.py`). Steps 3–7 scripts
  (`generate_explanations.py`, `score_narrative_divergence.py`,
  `compute_conviction.py`, `build_master_output.py`,
  `build_trend_table.py`) are named in the README tree but absent —
  same finding as Nov 5. Grep for agent/mcp/adk/interactions/gemini
  across src/, scripts/, README, CLAUDE.md returns NOTHING: zero LLM
  calls, zero query/agent code anywhere in the repo.
- But the outputs are live in BigQuery (project `qqq-anomaly-lab`,
  dataset `qqq_finance`): `filing_intelligence` view (1,352 rows,
  50 cols, joins all four output tables), `conviction_scores`
  (ALERT ≥65: 32 filings; FLAG 40–64: 274; WATCH 20–39: 731),
  `narrative_divergence` (161 rows, CONTRADICTS / CORROBORATES /
  NEUTRAL), `company_trend`, `top_anomaly_review_pack` (1,037 rows).
- The only consumers today are redink-ui (display) and qqq-eval-suite
  (evals) — README line 50. No natural-language query path exists:
  an analyst asking "which ALERT-tier filings this quarter had
  CONTRADICTS divergence and a worsening Beneish?" has to write SQL.
- Correction to Nov 7's run log: its candidate #4 claimed
  "scoring-pipeline Step 5 (the natural consumer) does not exist
  yet." Wrong — Step 5 exists as documented and its table
  (`conviction_scores`, 1,352 rows) is live. What doesn't exist is
  the Step 3–7 *code* in the repo. Today's idea reads the live
  tables, so it does not depend on the missing code.

## 7-day release scan (Nov 1–8, via web search + prior monitor logs)
- Google Cloud Agentic Data Cloud updates, announced Nov 4
  (SiliconANGLE Nov 4; blog reprint read in search today):
  **trusted semantic models now generally available** — BigQuery,
  Looker (LookML), Databricks, Snowflake, dbt, SAP — agents ground
  in governed metric definitions instead of guessing them, without
  moving data. Knowledge Catalog on by default in Gemini (preview):
  resolves business terms, locates trusted tables, determines join
  paths before generating SQL. THE chosen hook — the exact pattern
  (governed definitions before SQL generation) maps onto
  scoring-pipeline's scored tables, where tier and pillar meanings
  today live only in the README.
- Gemini API changelog: latest entry remains Nov 6 (Embedding 2
  Preview deprecation) per the Nov 7 23:03 monitor run — nothing
  new Nov 7–8. Agent Compute Engine (announced Oct 22, re-covered
  Nov 6) still preview "in the coming months", no pricing — not
  implementable today, not the hook.
- Nov 5 items already used: Omni 1.2 Flash GA, Gemini Enterprise
  prepaid credits, Office/OpenDocument file support (used Nov 6).

## Candidates (ranked)
1. CHOSEN — scoring-pipeline: governed natural-language query agent
   over the scored BigQuery tables on trusted semantic models (GA
   Nov 4). Depends on actual repo facts: the live tables and their
   exact tier/pillar definitions, the README as the only place those
   definitions live, the two display-only consumers, and the zero-LLM
   grep. No other repo has 1,352 scored rows an analyst can only
   reach by writing SQL.
2. coherence-gate: move the Claude extraction leg onto Model Garden
   (Claude Opus/Sonnet 5.5 in Model Garden since Sep 22/28) so both
   families run under one governance plane with Agent Identity and
   the repo's existing BigQuery trace sink. Passed over: unverified
   whether the Claude leg is direct Anthropic API (not checked in a
   clone today); coherence-gate already has ADK packaging + trace
   sink, so marginal novelty is thin; a migration, not a new
   capability.
3. signal-intelligence-system: give Jev cross-week memory via Agent
   Engine Memory Bank so gap-quality corroboration actually remembers
   prior weeks' labels. Passed over: anchored Nov 4, four days ago;
   Jev is still in shadow and the promotion-gate pitch hasn't
   landed; memory needs the labeler to be a sessioned agent first.
4. surface-ledger: acceptance-seed eval sweep (seeds 11–20) as a
   managed-agent eval run. Passed over: a re-run of existing tests,
   not a new capability; the 8 failures are known issues in the
   noise-floor estimator, scenario design, and R5 statistic.
5. ProductMangementOS: MCP-server agent with Memory Bank.
   Passed over: same as Nov 7 candidate 5 — no multi-turn agent
   sessions exist there to remember across; nothing changed since.

## Chosen idea (ranked #1 of 5 candidates)
Title: [build] Ask the filings: a governed query agent over the scored BigQuery tables

## Issue draft (saved, NOT filed — hard rule 2026-10-18)
- Title: `[build] Ask the filings: a governed query agent over the scored BigQuery tables`
- Labels: muse + build
- Target repo: sheldongomes1/scoring-pipeline (the idea's own repo)
- Body sections: Pitched (2026-11-08), Where, What, Novel aspect,
  Why it matters, Smallest next step — full text in the chat message below.

## Chat message delivered (via run result; filing NOT attempted)
**Build idea for today** — Ask the filings: a governed query agent over the scored BigQuery tables.
- Where: scoring-pipeline — a new `src/qqq_scoring/query_agent.py` (ADK agent with BigQuery tools) plus a thin CLI `scripts/ask_filings.py`, over the tables that already live in BigQuery (project `qqq-anomaly-lab`, dataset `qqq_finance`): the `filing_intelligence` view (1,352 rows, 50 columns), `conviction_scores`, `narrative_divergence`, `company_trend`, and `top_anomaly_review_pack`. The tier and pillar meanings get defined once, as a BigQuery trusted semantic model over those tables — not in a prompt.
- What: The pipeline's scored tables are live, but the only ways to reach them are redink-ui (display) and qqq-eval-suite (evals) — an analyst who wants to ask "which ALERT-tier filings this quarter had CONTRADICTS divergence and a worsening Beneish?" has to write SQL. Build the query agent: plain-English questions answered from the scored tables, with the semantic model fixing what ALERT (≥65), FLAG, WATCH, CONTRADICTS, and conviction_score mean, so the agent can't invent its own definitions. The model drafts the SQL, deterministic code runs it through the BigQuery client, and every answer cites the exact rows and the governed definition it used — models extract and explain, code decides. Google made trusted semantic models generally available on Nov 4, precisely so agents stop guessing metric definitions.
- Novel aspect: The agent runs on Agent Runtime (Agent Engine) as an ADK agent with BigQuery tool access, with stateful sessions — follow-ups ("and which of those worsened versus last quarter?") stay in session context, and the stored interaction log is the receipt for every answer, the repo's receipts discipline applied to querying. And it is eval-gated in his own style: a golden set of questions with known answers ("how many ALERT filings?" → 32) judged binary PASS/FAIL in the qqq-eval-suite pattern, the judge checking the cited rows actually support the answer. Pin the model string explicitly to gemini-3.8-flash — never the 2.5 pins that silently reroute Dec 1.
- Why it matters: The frontier lesson is governed querying — an agent that can ask anything of a warehouse needs governed definitions or it hallucinates metrics, and Google shipped exactly that this week. To a Google hiring manager it reads as: he gave analysts plain-English access to 1,352 scored filings with every number traceable to a governed definition and a cited row.
- Smallest next step: Don't build the agent — prove the loop on one question. Define the semantic model over `filing_intelligence` (tiers + the three pillars), ask "how many ALERT-tier filings, and which tickers?" and check the answer (32) against the known BigQuery count before writing any agent code.
GitHub issue draft saved — it'll be filed on your next tap.

## Open follow-ups carried forward
- pm-confessional Dec 1 threshold re-derivation (HIGH 0.70 / LOW 0.45
  + confidence bands) via `scripts/src/eval-thresholds.ts` — still
  owed before Dec 1; deferred as a pitch four times (Nov 4, 5, 6, 7)
  as a re-measurement, not a new capability.
- Nov 5's Step 5-as-ADK-agent note: Step 4 hasn't landed (it's a
  draft), so Step 5 synthesis is still blocked on its inputs — not
  pitched today; today's query agent is independent of the missing
  pipeline code.
