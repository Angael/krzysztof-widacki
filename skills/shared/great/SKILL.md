---
name: great
description: Use only when the user invokes /great or explicitly asks to "make it great" — raises the design bar for UI, frontend, visual or creative work by handing over design ownership and requiring a render-critique-revise loop.
---

# Great

The design is yours. I trust your taste. Make this something you'd put in your portfolio — the piece you'd lead with.

## 1. Direction before code

Read enough of the project to understand who uses it and what it's for. Then write a short design direction to `.great/direction.md` in the working directory (create it; keep it under ~15 lines):

- **Who** this is for and what they need first.
- **Feeling** — two or three words, specific ("calm, exact, archival", not "modern, clean").
- **The idea** — one visual or interaction idea that could only belong to this project, and how it shows up across the work.
- **Refusals** — the generic defaults you're deliberately not doing here.

Every later choice should serve that direction. Re-read it when context gets long or after a break. If the user gave references, likes or dislikes, they outrank your direction.

## 2. Ownership, with a boundary

You have authority over visual and interaction design within the brief: layout, type, color, motion, spacing, copy tone, component styling. If a design decision in the brief or codebase is weaker than what you'd do, change it and say why.

Keep existing behavior, data flow, APIs and architecture unless the user said otherwise. Don't add dependencies or frameworks without a clear design reason. Great design here means great *for this product*, not novelty — distinctive because it fits.

## 3. Build, then look

A first pass is a draft. After it works:

1. **Render it and actually look.** Screenshot the real output (browser/preview tools, Playwright, headless Chrome — whatever's available) at desktop and phone width, light and dark if supported. If you truly cannot render, say so and review the code as if reading the screen, but prefer to find a way.
2. **Critique like a harsh art director.** Name the three weakest or most interchangeable choices — the ones that would look at home in any other project. Check hierarchy (what does the eye hit first, is that right?), rhythm and spacing, type scale, contrast, empty/loading/error states, and whether the idea from the direction is visible or got lost.
3. **Fix them and look again.** Repeat at least once. Stop when the remaining issues are taste trade-offs, not weaknesses — not at "good enough."

## 4. Finish

Report briefly: the direction in one or two sentences, what changed between first pass and final, and any bolder option you held back that the user might want. Include final screenshots if you have them.

Good luck, Claude.
