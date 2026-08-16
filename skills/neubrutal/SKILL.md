---
name: neubrutal
description: The loud one — playful, raw, memorable
metadata:
  capability: visual-language
---

# Neubrutal visual language

Make the app read as a loud, raw poster. The neubrutal style is **blocky and
unapologetic**: thick black borders, hard offset shadows, saturated primaries
on cream, chunky uppercase type with tight tracking. It is applied as a
**pure CSS/token layer** over the app's existing design system — the design
system's components keep their structure and semantics; only their surface
changes.

## The six rules

| Axis | Neubrutal |
|---|---|
| Personality | Bold, playful, unapologetic. |
| Type voice | Chunky grotesk; heavy; uppercase; tight tracking. |
| Colour | Saturated primaries on cream; black everywhere. |
| Layout | Blocky, offset; sticker accents; hard grids. |
| Shape & depth | 3px borders, 4–6px hard offset shadows, 0 radius. |
| Motion | Snappy; shadow flattens on press. |

## The done-criterion (the thing that must be true)

> **A reader can tell at a glance it is a loud raw poster, not a boxed SaaS
> screen: thick black borders, hard offset shadows, saturated colours on cream,
> chunky uppercase type, zero radius.**

If the finished page still reads as the default boxed design system, the visual
language has not been applied, no matter how many tokens were renamed. Apply the
layer from `references/style.css`, then check the page against
`references/guidelines.md`.

## How to apply it (the workflow)

1. **Build the design system's components first, untouched.** Do not re-implement
   the app's buttons, inputs, tables or cards. The neubrutal layer restyles the
   surface of the components that already exist.
2. **Load the token layer.** Bring in the CSS custom properties from
   `references/style.css` (cream paper, black, the saturated accent set, border
   weights, offset shadows).
3. **Swap the brand palette in.** The token layer uses placeholder accents
   (`#3a86ff` blue, `#ffd23f` yellow, `#ff5d8f` pink). Replace them with the
   app's own saturated palette — the style is built on **a couple of saturated
   colours, held everywhere** (see `references/tokens.md`).
4. **Apply the surface rules.** Chunky uppercase type, 3px borders on everything,
   hard offset shadows, sticker accents (rotated kickers, highlighted words),
   zero radius. Full list in `references/style.css`.
5. **Check the motion.** Snappy — the only transition is the shadow flattening
   on press. Nothing else moves.

## What the style forbids

- Softening it: no soft or blurred shadows, no gradients as depth, no rounded
  "pill" surfaces, no pastels. Radius stays `0`.
- Half-measures: a subdued border with a faint shadow reads as a bug. Commit
  fully to border + shadow or the style collapses.
- Low contrast: text sits on cream or on a saturated fill, always against
  black borders. Never grey-on-grey.
- Ornament: no imagery-led heroes, no photoshopped texture. The block, the
  border, and the offset shadow do all the work.

## The references

- `references/style.css` — the concrete layer: tokens plus component-agnostic
  surface rules.
- `references/tokens.md` — the full token set and the brand-palette substitution
  rule.
- `references/guidelines.md` — do/don't composition rules and how the layer
  lands on each of the four shipped design systems.