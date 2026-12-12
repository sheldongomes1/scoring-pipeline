# Step 3 (Sun Dec 27): map the investigator onto a control plane

Course tie: Session 6 codelab, control plane. Output is one page.

## Map existing controls
| Control-plane function | What exists in RedInk today | File:line | Gap |
|---|---|---|---|
| Guard (per-request limits) | `investigation_cap` (12), `repair_cap` (2), `max_seconds`, per-call deadlines | `loop.py:391-395` | |
| Admit (accept / reject) | semaphore, 429 | `investigator_api.py:101` | |
| Place (which replica / model) | Cloud Run routing; Opus generator, Sonnet judge | `README.md:106`, `judge.py:31` | |
| Queue | none (see step 2) | | |
| Warm (cold start, caches) | | | |

## What's missing (one paragraph each, max three)
1.
2.
3.

## Which gap would hurt first at 10 analysts? (input to step 5)
-
