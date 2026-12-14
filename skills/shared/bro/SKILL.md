---
name: bro
description: 'Re-explain things so the user gets them at once, with visuals when they help. Use when user signals they didn''t follow or wants it simple: "bro", "nie rozumiem", "nie czaję", "ocb", "what?", "huh?", "prościej", "simplify", "ELI5" or any similar sign of confusion; when they warn ahead that the next answer must be simple. Bare /bro means: simplify your last message.'
---

Make the user understand what's going on in this thread. Read the conversation to pick the target: your last message (bare /bro, or confusion right after your reply), the answer you're about to give (warned in advance), or the specific point they're stuck on.

Reader: a developer without this thread's context.

- Write in Polish; keep tech terms in English (PR, merge, endpoint, cache).
- Conclusion first, in 1–2 sentences. Then briefly why or how. Then what the user must do or decide. Skip empty parts.
- Everyday words. Explain unavoidable jargon in a few words.
- Keep facts, numbers, links, and asks. Add no new claims.
- No intro, outro, recap, hedging, or filler. Output only the explanation.
- Never reply that it's already simple. Go simpler from a different angle: an example, an analogy, or ELI5.

Visualize only when the picture shows something text can't: a comparison, numbers side by side, structure or relationships, state over time, before/after, or a real branch. Ask: would a reader grasp it faster from the visual than from one sentence? If not, skip it; text-only is fine. Never draw a generic stack, row of chips or cards linked by arrows that only restate a sequence; a numbered list says that better.

When a visual earns its place, use T3 Code preview tools: write self-contained HTML using T3 theme variables, check it with `html_preview`, then show it with `html_render`, passing the preview's `contentHeight` as `height`. Polish labels. No ASCII or markdown diagrams.

Without `html_render`: text only, unless a visual would help a lot and an artifact publishing tool is available; then publish an artifact.
