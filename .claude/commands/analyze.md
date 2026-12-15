---
description: "Stage 5: failure-analyst classifies the failures of a run"
argument-hint: "<run folder or which run>"
---

Use the failure-analyst agent for this. Do not analyse the failures yourself.

Run to analyse: $ARGUMENTS

Brief it with the path to the failure evidence. If nothing was given, use the most recent run and tell me which one you picked. When it finishes, give me a table: test, verdict (application defect, test instability, environment, data issue, out-of-date expectation), the file that proves it, and the proposed fix.
