# Step 1 (Sun Dec 20): profile one investigator branch

Course tie: Week 5 codelab, inference engine + observability and profiling. Homework 1's agentic loop.
Time: 30-45 min. **Spends real tokens** (about $0.05-0.20 per branch).

## Do
1. Run `scripts/investigate_fanout.py` on ONE branch (read its args first).
2. Capture the `on_event` stream (`loop.py:193`) and the `OpTracker` timings (`loop.py:106`).
3. Get per-call tokens via `return_usage=True` (`graph.py:138-171`).
4. Fill the table. Tag each generator turn: prefill-heavy (input grows, short output) or decode-heavy (long output).

## Run details
- Date / commit:
- Ticker / quarter / branch:
- Total wall time:            Total cost:            Final verdict:

## Per-call trace
| # | Call (generator turn / tool / judge) | Model | Input tok | Output tok | Wall s | Prefill- or decode-heavy | Note |
|---|---|---|---|---|---|---|---|
| 1 | | | | | | | |
| 2 | | | | | | | |
| 3 | | | | | | | |

## Read-outs (feed steps 4 and 5)
- Input tokens per generator turn: does it grow linearly with turn number?
- Share of total input tokens that are repeated prefix (system prompt + flag summary + earlier turns):
- Share of wall time in model calls vs tools vs judge:
- p50 / max single-call latency:

## Surprises / follow-up ideas
-
