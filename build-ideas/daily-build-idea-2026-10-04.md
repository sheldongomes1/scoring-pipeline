# Daily build idea — 2026-10-04

Source: scoring-pipeline issue #4 (filed Oct 16, 2026; no local draft file existed for this date, so this file is copied from the issue).

## [build] ADK reframe of the divergence agent

**Pitched:** 2026-10-04 (daily build idea)

**Where:** `scoring-pipeline` — the divergence-agent workstream (see also the Oct 2 narrative-divergence issue).

**What:** Reframe the scoring-pipeline divergence work as an ADK-managed agent: the narrative-divergence judge runs as a managed ADK agent with tool access rather than a local script, per the Oct 4 run's ADK reframe.

**Novel aspect:** ADK agent packaging for the eval pipeline — managed execution, tool calling, and observability instead of a CLI.

**Why it matters:** Moves the eval pipeline onto the same agentic substrate Google is standardizing; consistent with the repo's Agent Engine direction.

**Smallest next step:** Sketch the ADK agent definition (tools, session config) for the divergence judge before migrating any scoring code.

_Note: details per the Oct 4 run log; the fuller spec is the Oct 2 narrative-divergence issue._
