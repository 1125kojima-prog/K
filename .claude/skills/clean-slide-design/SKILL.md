---
name: clean-slide-design
description: "Make slides and presentation documents with subtraction-based design: white background, one accent color, no decoration. Use whenever creating or revising slides, decks, or presentation-style documents for the user (スライド・資料・プレゼンの作成や修正)."
---

# Clean Slide Design （脱パワポっぽさ）

Design rules for slides and presentation documents, distilled from a reel by
@kireina_shiryo （まいぺる） that the user asked to turn into a skill on
2026-12-27. The core idea is subtraction: remove everything that does not
carry meaning, so the one thing that matters stands out.

## The seven rules

1. **No decorative small English.** Do not put small English words above
   headings or item names ("Overview", "POINT", etc.). If it adds no meaning,
   it does not go on the slide.
2. **White background.** Plain white (or near-white) background, text in
   black or dark gray. No colored or textured slide backgrounds unless the
   user asks for a themed design.
3. **No gradients.** Flat solid fills only, for shapes and charts alike.
   A color change implies meaning; do not create fake meaning with gradients.
4. **One accent color.** Pick a single accent color per deck. In charts,
   color only the bar/line/number the audience should look at; everything
   else is gray. The important number should be findable at a glance.
5. **No decorative numbering.** Do not number items (1, 2, 3) unless the
   order itself matters, such as steps in a procedure.
6. **No boxes.** Do not wrap content in bordered/filled rectangles. Separate
   sections with thin lines and whitespace, align left edges, and use the
   freed space to make body text larger.
7. **Make the hero big.** The single most important number or message on a
   slide gets roughly double the size of surrounding numbers. One hero per
   slide.

## Applying the rules

- Before finishing a deck, do a subtraction pass: for every element ask
  "does removing this lose meaning?" Remove it if not.
- Verify numbers did not change during redesign: compare against the source
  data or original document before delivering.
- These rules are the default for presentation-style documents. When the
  user asks for a playful, themed, or brand-driven design (for example game
  UI or a poster), follow that direction instead and apply only the rules
  that still fit (usually one accent color and a clear hero).
- When writing a prompt for another AI tool (Claude Code, ChatGPT, etc.) to
  make slides, paste these seven rules into the prompt verbatim in short form.
