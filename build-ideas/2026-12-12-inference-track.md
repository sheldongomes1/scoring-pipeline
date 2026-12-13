# Inference engineering track: profile and capacity-plan RedInk's agentic investigator

**Priority: P0, top of everything until Thu Dec 31, 2026.**
Source of truth for dates and status: `~/AIProjects/inference-study-plan.md` (Maven, Abi Aryan, cohort 3).
This file covers only the hands-on track that runs on this repo. Course reading and recordings stay in the study plan.

## Why this repo
The investigator is a real agentic loop in production code: Opus generator, tools, Sonnet grounding judge,
served by Cloud Run with a concurrency gate. Every course topic (prefill vs decode, admission control,
control plane, KV cache) maps onto code that already exists here, so the final project is about a system
you built, not a toy.

## Code map (verified on main, 2026-12-12)
| What | Where |
|---|---|
| Branch entry point | `src/qqq_scoring/investigator/graph.py:187` `run_branch(...)` |
| Per-call token usage | `graph.py:138-171` `return_usage=True` returns `{input_tokens, output_tokens}` |
| Agent loop, budgets | `src/qqq_scoring/investigator/loop.py:391-395` `investigation_cap`, `repair_cap`, `max_seconds`, `on_event` |
| Per-call timing | `loop.py:106` `OpTracker` (names the call that ate the `max_seconds` budget) |
| Step-stream observer | `loop.py:193` `_emit(on_event, event)` |
| Grounding judge | `src/qqq_scoring/investigator/judge.py:31` `JUDGE_MODEL = "claude-sonnet-5"` |
| HTTP service + admission | `service/investigator_api.py:101` `INVESTIGATOR_MAX_CONCURRENT` (default 2), 429 at `:354` and `:440` (stream) |
| Cloud Run concurrency | `service/README.md:106` `--concurrency 4 --timeout 300` |
| Cost / latency claim | `service/README.md:67` about 10-60 s and $0.05-0.20 per call |
| Fan-out driver (spends real tokens) | `scripts/investigate_fanout.py` |
| Prompt caching | none: no `cache_control` anywhere in `investigator/` or `service/` |

## How each study block runs
`inference-track/tutor-protocol.md`: pretest, spaced review, confidence ratings, and the cheat sheet,
mistakes log and interview lines that build up through the course. Start a session with
"inference block, day N".

## Steps (one worksheet each in `inference-track/`)
| # | Date | Course topic | Worksheet | Output |
|---|---|---|---|---|
| 1 | Sun Dec 20 | Observability and profiling | `inference-track/step1-profile.md` | Timed trace of one branch, each turn tagged prefill- or decode-heavy |
| 2 | Wed Dec 23 (eve) | Parallelism, admission control | `inference-track/step2-admission.md` | Decision: queue vs 429 for 4 clicks; cancellation design |
| 3 | Sun Dec 27 | Control plane | `inference-track/step3-control-plane.md` | One page: budgets mapped to guard/admit/place/queue/warm, plus gaps |
| 4 | Tue Dec 29 (eve) | KV cache | `inference-track/step4-kv-cache.md` | Cache breakpoint sketch + savings estimate from step 1 numbers |
| 5 | Thu Dec 31 | Final project (paper) | `inference-track/step5-final-project.md` | Track B write-up: capacity math + steps 3 and 4 |

Each step feeds the next: step 1's token numbers drive step 4's savings estimate and step 5's capacity math.
Don't skip step 1's measurements, or steps 4 and 5 become guesses.

## Rules for this track
- Paper first. No code changes to the investigator are required to finish the course. If a step suggests a
  change (queueing, caching), write it as a follow-up build idea at the bottom of the worksheet.
- Step 1 is the only step that spends tokens. Run one branch, not a fan-out of all four, unless the first run is cheap.
- Record numbers, not impressions. Every claim in step 5 should trace to a row in step 1.

## After Dec 31
Two follow-ups this track will likely produce, to triage in product-os `ideas/INDEX.md`:
- Prompt caching on the investigator (step 4), measured against step 1's baseline.
- Queue-with-cancel admission instead of 429 (step 2).
