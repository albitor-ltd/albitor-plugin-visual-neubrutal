# Albitor Neubrutal visual language plugin

A visual-language plugin for delivered Albitor web apps. It applies the
**neubrutal** style — a loud, raw, playful look — as a pure CSS and token layer
over whatever design system the app already ships, so the app's existing
components keep their structure and semantics and only their surface changes.

## What the neubrutal style is

> The loud one — playful, raw, memorable.

| Axis | Neubrutal |
|---|---|
| Personality | Bold, playful, unapologetic. |
| Type voice | Chunky grotesk; heavy; uppercase; tight tracking. |
| Colour | Saturated primaries on cream; black everywhere. |
| Layout | Blocky, offset; sticker accents; hard grids. |
| Shape & depth | 3px borders, 4–6px hard offset shadows, 0 radius. |
| Motion | Snappy; shadow flattens on press. |

Best for: creative studios, youth brands, dev tools, games.

## Contents

- `skills/neubrutal/SKILL.md` — the skill. An agent applies this when an app has
  adopted the `visual-language` capability and picked the neubrutal style.
- `skills/neubrutal/references/style.css` — the concrete CSS layer: tokens plus
  the component-agnostic rules that restyle a design system's components.
- `skills/neubrutal/references/tokens.md` — the full token set (colour, type,
  space, radius, motion), with the brand-palette substitution rule.
- `skills/neubrutal/references/guidelines.md` — the do/don't composition rules
  and how the layer lands on each of the four shipped design systems.

## How the layer is applied

The design system's own components are built first — untouched. The neubrutal
layer then overrides surface only:

1. Load the token set from `style.css`.
2. Swap the three placeholder accents (`#3a86ff` blue, `#ffd23f` yellow,
   `#ff5d8f` pink) for the app's own saturated palette.
3. Apply the component-agnostic rules (chunky uppercase type, 3px borders,
   hard offset shadows, sticker accents, zero radius).
4. Never soften any surface — the style is all-in or it reads as a bug.

The plugin carries **no preview page**: `plugin.json` declares `category:
general`, and the style is self-describing in `SKILL.md`. Pickers in the Albitor
UI therefore show the short description, not a rendered preview.

## Licence

MIT.