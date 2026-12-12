# daily-build-idea — 2026-10-19 (05:00 EDT run)

## Research notes
- KB: `~/workspace/user/github/sheldon-ai-work.md` (12 repos; last scanned 2026-10-12). Prior pitches Oct 2–18 reviewed; nothing repeated.
- Verified read-only via GitHub MCP: `sheldongomes1/scoring-pipeline/src/qqq_scoring/` contains only `__init__.py, features.py, flatten.py, flatten_bq.py, review.py, scorer.py, upload.py` — the README's third pillar ("Narrative transparency | LLM (Claude Sonnet 4.6)") has no committed code. Gap confirmed live.
- Verified read-only: `sheldongomes1/HiringCandidateStrategicFitAnalyzer/openai_service.py` pins `model="gpt-4o"` with a "Do not change this" comment — his last OpenAI dependency (not pitched today; kept as a future anchor).
- Release scan (Oct 12–19): Gemini 4 Argon GA Oct 13 (`gemini-4-argon`, paid API + AI Studio, intro $2/$10 per 1M through Nov 30, then $4/$20); headline capability = 1M output tokens via a continuation protocol for long agent runs (sync calls cap ~65,536; longer runs need background execution); Google's developer guidance pairs long runs with verification (test suite / measurable target the agent checks against). Oct 8 quiet changes: gemini-3.7-flash → 3.8-flash and 3.5-flash → 3.6-flash auto-routing (reinforces served-model verification, already pitched Oct 13). ADK Java v1.12.0 (Oct 14) context-cache manager — noted, not used. Nothing in the window was used in any prior pitch.
- Candidates considered: (1) scoring-pipeline divergence agent on Argon (chosen); (2) HiringCandidateStrategicFitAnalyzer gpt-4o → Gemini migration (fresh anchor, but novel twist would retread Oct 13 served-model or Oct 3 stateful-sessions twists); (3) pm-confessional context-cached corpus (optimization, not agentic); (4) redink-ui on-demand analyst memos (shares continuation twist with #1, weaker anchor). Chosen idea is anchor-specific (depends on scoring-pipeline's missing divergence module), implementable today (GA'd model id + public pricing), and completes the Oct 17→18 arc: investigator judge → trajectory evals → the long-horizon run those evals will gate.

## GitHub issue draft (NOT filed — per 2026-10-18 hard rule: no GitHub writes during the 5am run)

- Target repo: `sheldongomes1/scoring-pipeline`
- Title: `[build] Long-horizon divergence agent on Gemini 4 Argon with per-segment judge gates`
- Labels: `muse`, `build`

### Body

**Pitched:** 2026-10-19

**Where:** `sheldongomes1/scoring-pipeline` — new module `src/qqq_scoring/divergence_agent.py` (the README's Step 4 slot). Verified 2026-10-19: the README claims a third pillar "Narrative transparency | Management MD&A language | LLM (Claude Sonnet 4.6)" but no divergence code is committed — `src/qqq_scoring/` holds only `features.py`, `flatten.py`, `flatten_bq.py`, `review.py`, `scorer.py`, `upload.py`.

**What:** Implement the missing narrative-divergence pillar as a long-running agent on `gemini-4-argon` (GA Oct 13 on the paid Gemini API; intro $2/$10 per 1M input/output tokens through Nov 30, then $4/$20). The job — comparing MD&A language against risk-factor disclosures across multi-year 10-Ks per issuer — is exactly the long-context/long-output workload Argon's continuation protocol was built for (1M output tokens; background execution past the ~65k synchronous output cap). After each continuation segment, a binary PASS/FAIL judge in the qqq-eval-suite style verifies that segment before the run continues, and each segment emits a SHA-256 receipt into BigQuery.

**Novel aspect:** Argon's continuation protocol for long agent runs — the frontier pattern Google's own developer guidance describes (pair a long-running model with verifiable checks the agent can test against: a measurable target, a test suite, concrete signals). This is "Did it finish?" applied to each segment of the model's own trajectory — one level above the Oct 18 trajectory golden evals, which will gate this agent.

**Why it matters:** Frontier lesson: the week's Argon analysis frames the frontier as "can the model sustain a useful trajectory across an entire document set?" — this run is that question, instrumented. Hiring-manager read: shipped on the frontier model in its first week of GA, with the newsletter's verification standard built into the run itself.

**Smallest next step:** Scaffold `src/qqq_scoring/divergence_agent.py` with one single-filing MD&A-vs-risk-factors comparison on `gemini-4-argon` plus a per-segment binary judge stub; run it red first, then wire the continuation loop.

---
Filing: standing-approved 2026-10-16; files from main chat on Sheldon's tap.
