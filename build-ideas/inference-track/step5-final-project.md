# Step 5 (Thu Dec 31): final project on paper, Track B (agent)

Course tie: final project deliverable instructions and architecture map (read Dec 19).
Inputs: step 1 numbers, step 2 decision, step 3 page, step 4 sketch.

## Workload
- 10 analysts, each opening 4 branches.
- Per call: 10-60 s, $0.05-0.20 (`service/README.md:67`; replace with step 1's measured values).
- Assumption for arrival pattern (all at once vs spread over N minutes):

## Capacity math
| Quantity | Formula | Value |
|---|---|---|
| Peak concurrent branches | | |
| Instances needed at semaphore = 2 | | |
| Instances needed at Cloud Run concurrency = 4 | | |
| Worst-case queue wait (if queueing per step 2) | | |
| Cost per analyst session (4 branches) | | |
| Cost per day at expected usage | | |
| Same, with step 4 caching | | |
| Model-provider rate limits (tokens/min) vs peak demand | | |

## Architecture
- Diagram: request path from click to verdict, with guard/admit/place/queue/warm marked (from step 3).
- Changes recommended, in order: (1) (2) (3)

## What I'd measure next
-

## Course reflection (Reflect: Wrap-up)
-
