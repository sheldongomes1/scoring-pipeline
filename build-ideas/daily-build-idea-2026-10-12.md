# daily-build-idea run — 2026-10-12

Anchor area: RedInk stack (scoring-pipeline + qqq-eval-suite).

Repo verification (read-only `git clone --depth 1` of all four RedInk repos into /tmp):
- README of scoring-pipeline documents Step 4 `score_narrative_divergence.py`
  → `narrative_divergence` BQ table and a `divergence_prompt.py` prompt builder
  (MD&A vs numbers: CONTRADICTS/CORROBORATES/NEUTRAL + verbatim cited passage,
  no chunking, no RAG, LLM = Claude Sonnet 4.6). Neither file exists in
  `src/qqq_scoring/` or `scripts/` — confirmed missing, not just relocated.
  Zero `anthropic`/`claude` imports anywhere in src/scripts: the documented
  third pillar is entirely uncommitted.
- `qqq-eval-suite/evals/judge_evals.py`: judges are scripted `anthropic` API
  calls (`JUDGE_MODEL = "claude-sonnet-4-6"`), prompt files in
  `evals/judge_prompts/`. No agents, no memory, no Agent Engine anywhere in
  the four repos.
- redink-ui: Next.js analyst UI already surfaces scored filings; a divergence
  verdict + cited passage slots into the existing per-filing explanation panel.

Fresh Google AI context (web search, week of Oct 5–12, 2026): Google Cloud's
"Gemini at Work 2026" (Oct 8) announced the universal Gemini agent — persistent
cloud agents with four memory types (session, semantic, procedural, episodic)
via Memory Bank, a skills registry, MCP/tool registry, Agent Gateway
governance, per-agent audit trails, smart routing across Gemini + Claude, and
financial-services specialization in preview. Private preview; GA expected
end of Oct 2026 in North America. Underlying ADK + Agent Engine + Agent Studio
(GA platform pieces from April) are what Sheldon can build against today.

Chosen idea: implement the missing Step 4 as an ADK agent on Agent Engine —
agent-as-judge with GCS MD&A + BigQuery anomaly tools and Memory Bank session
memory of prior quarters' verdicts, reasoned on Gemini and gated by the
eval-suite's existing Claude Sonnet 4.6 binary judges (his dual-family /
judge-in-a-different-model discipline).

Rejected candidates (ranked out):
- Persistent quarterly EDGAR "watch" agent for re-flagged companies — good,
  but depends on Step 4 existing first; natural follow-up issue.
- Memory-Bank calibration replay for eval-suite judges — frontier, but
  anchored in eval-suite alone and needs the divergence agent to be worth
  gating.
- BigQuery agent-trace sink — folded into the chosen idea rather than a
  standalone.

"psis" area still unconfirmed; not used as an anchor. Nothing filed anywhere
(no GitHub writes; per explicit boundary).
