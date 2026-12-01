---
name: project-narrator-voice
description: "Fish Audio voices for the stickman channel — narrator Warm Storyteller 5c8dc6a6… (drama-3) with a CALM direction (user found 'energetic, quick pace' too hyper), plus house male 'Teen' and female 'Sarah' for other characters"
metadata:
  node_type: memory
  type: project
  originSessionId: 02ad560f-9c9c-4dbc-a8d1-5ccfbd6dc36c
  modified: 2026-10-28T22:29:19.474Z
---

The channel narrator is the Fish Audio voice **"Warm Storyteller"**, id `5c8dc6a69c0b4edfb32634db6384bf34`, always on model **drama-3**. The user chose it on 2026-10-26 after an audition of three voices; they picked this one themselves from a link.

On 2026-10-28 the user said the swap-pilot opening "sounds too hyper and fast".
- **Cause:** a multi-speaker Fish call came back slow (~134 wpm) and was then stretched 1.22×, about 245 wpm locally, on top of the `[energetic, playful YouTube storyteller, quick pace]` direction.
- **Fix:**
  - The house direction is now `[calm, warm storyteller, unhurried, relaxed pace, gentle pauses between sentences]`.
  - Every speaker gets their own single-speaker call.
  - Each section is evened out to ~172 wpm, stretching by at most ±10%.
- Direction words barely change this voice's speed. "Speaking slowly" even came back at 228 wpm, so control pace in post, not with tags.

On 2026-10-27 the user asked for secondary voices for other people, one male and one female. I picked these; the user has not yet approved them:
- male "Teen" `23c536451dd94b70b0d4ab0e8a630e1d`;
- female "Sarah" `933563129e564b19a115bedd57b7406a`.

Both are on drama-3, selected with `who: "male" | "female"`.

**How to apply:**
- Use the narrator voice for all narration, with the calm direction. Never go back to "energetic, quick pace" without asking.
- Avoid big time-stretches; anything over ~1.1× sounds rushed.
- Use the house male/female voices for character lines unless the user picks others.
- Don't swap voices without asking.
- Related: [[project-ifology-style-channel]].
