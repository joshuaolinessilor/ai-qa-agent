---
description: "Stage 1: app-explorer checks an area of the site against the feature map"
argument-hint: "<area or page, and locale>"
---

Use the app-explorer agent for this. Do not do the exploration yourself.

Area to explore: $ARGUMENTS

Brief it with the area, the locale, and the feature map for that site in .claude/skills/qa/references/feature-maps/. If there is no feature map for the site yet, tell me before it starts. If no area was given, ask me which one. When it finishes, give me its findings: confirmed, changed, missing and new, with the risk rating per screen.
