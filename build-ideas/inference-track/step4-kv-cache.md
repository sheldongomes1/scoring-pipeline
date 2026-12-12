# Step 4 (Tue Dec 29, evening): prompt-cache breakpoints for the investigator

Course tie: Session 7 codelab, KV cache management. Uses step 1's token numbers.
Premise (verified 2026-12-12): no `cache_control` anywhere in `investigator/` or `service/`, so every
generator turn re-sends and re-prefills the whole growing transcript.

## Prompt layout per generator turn (fill from `graph.py` / `loop.py`)
| Segment | Stable across turns? | Stable across branches of the same flag? | Approx tokens (step 1) |
|---|---|---|---|
| System prompt | | | |
| Tool definitions | | | |
| Flag summary | | | |
| Earlier turns | grows | no | |
| New turn | no | no | |

## Proposed breakpoints
1. After system prompt + tools (shared by all 4 branches):
2. After flag summary (shared within a flag):
3. Rolling, after the last completed turn:

## Savings estimate
- Repeated input tokens per branch (step 1):
- Cacheable share:
- Estimated cost change per branch (cached reads vs fresh input; check current pricing, don't guess):
- Latency effect on later turns (prefill skipped):
- Caveats: minimum cacheable length, cache TTL vs the 10-60 s branch duration, the judge as a separate prompt.

## Follow-up build idea (post Dec 31)
- Add caching, re-run step 1's branch, compare tokens, cost and wall time.
