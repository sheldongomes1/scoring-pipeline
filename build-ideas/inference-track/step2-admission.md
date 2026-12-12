# Step 2 (Wed Dec 23, evening): admission control and cancellation

Course tie: Week 5 codelab, parallelism and admission control; concurrency readings.
Time: 30-45 min. Reading only, no tokens.

## Read
- `service/investigator_api.py:99-101`: `INVESTIGATOR_MAX_CONCURRENT` (default 2), the cost-guard semaphore.
- `service/investigator_api.py:354` and `:440`: the 429 rejections (POST and stream paths).
- `service/README.md:106`: Cloud Run `--concurrency 4 --timeout 300`.

## Current behavior (fill in)
- An analyst clicks all 4 branches at once. Per instance, what happens to clicks 3 and 4?
- How do the semaphore (2) and Cloud Run concurrency (4) interact when Cloud Run scales to 2 instances?
- When the analyst switches branch mid-stream, does the worker keep spending tokens? (trace the stream handler)

## Decision
| Option | User sees | Cost risk | Complexity |
|---|---|---|---|
| Keep 429 | | | |
| Bounded queue (depth N, timeout T) | | | |
| Queue + priority for the branch in view | | | |

Choice and why:

## Cancellation design
- Signal (client disconnect / explicit cancel):
- Where the loop checks it (between turns? inside `OpTracker`?):
- What partial result, if any, is saved:

## Follow-up build idea (post Dec 31)
-
