---
name: project-ifology-style-channel
description: "Goal and key decisions for the 3D stickman longform channel (IFOLOGY-style hero, RED hoodie since 2026-10-28, Remotion+Three engine, Fish voice)"
metadata:
  node_type: memory
  type: project
  originSessionId: 02ad560f-9c9c-4dbc-a8d1-5ccfbd6dc36c
  modified: 2026-10-27T00:22:08.313Z
---

The user is building a faceless YouTube channel of 3D stickman "What If" videos. They want it modelled on **IFOLOGY FILMS**, specifically its top videos "What IF You Were 10x Faster?" (y300HjYnHPw), "Stop Time" (YznR5NmI3bc) and "Shapeshift" (RxAhxw6Emec). Their main character must look like IFOLOGY's lead in their own colours. It was purple until 2026-10-28; that day the user said the hoodie must be **red from now on**. Decided on 2026-10-26:
- They explicitly asked for **Remotion + a 3D drawing kit**, so everything is drawn and animated in code with Three.js and is free per video.
- Sound effects are synthesized in **Python**.
- The voice comes from the **Fish Audio MCP**.
- Fish's AI video models were rejected: too expensive for 10-min videos, since the balance was 250k credits.
- The first deliverable was a 4 s 1080p test: the hero takes a pill and runs 100x faster.

**Why:** they want a repeatable, low-cost system they can prompt from Claude Code to produce longform videos.
**How to apply:**
- Keep the IFOLOGY look: black sphere head with a cream crescent, tiny line-art face, toon low-poly suburb, heavy vignette.
- The hero's hoodie is red (`#d1342b` in `src/cast.ts`). Keep red off the supporting cast so he stands out, and never write "purple hoodie" in narration.
- Finished videos go flat in `final/`, named by title, so the user can browse them in one folder; `thumbnails/` and `archive/` sit inside it.
- Final output is always 1080p.
- See [[feedback-review-and-fix-loop]].
