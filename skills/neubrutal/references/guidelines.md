# Neubrutal guidelines

How to make a page read as the neubrutal style, and how the layer lands on each
of the four shipped design systems. Read this alongside `style.css` (the rules)
and `tokens.md` (the values).

## The composition rules

**Do — commit fully to border + shadow.** A 3px black border on every component
and a hard 4–6px offset shadow. The moment a surface is softened — a hairline,
a subtle border, a faint shadow — the style reads as an accident.

**Do — keep contrast loud.** Saturated fills carry white or black text; body
copy sits on cream at near-full black. Never grey-on-grey, never low-contrast
pastel on cream.

**Do — hold a couple of saturated colours everywhere.** Two or three loud hues,
each locked to its role. Primary on main buttons and focus, secondary on header
shadows and current nav, tertiary on kickers and the danger button. The same
hue in the same role across the whole page.

**Do — use sticker accents.** A rotated kicker, a highlighted em word in the
hero, an offset shadow that leans. These are the style's wit — use them
sparingly, one per hero, not on every block.

**Don't — soften it.** No rounded pills, no soft/blurred shadows, no gradients
as depth, no glass, no pastels. Radius is `0`.

**Don't — do half-measures.** A subdued border, a 1px shadow, an accent used
once and dropped: these read as bugs. Either the surface is committed or it is
not.

**Don't — let imagery carry the page.** No hero photos, no texture, no
ornament. The block, the border, and the offset shadow do all the work.

## How the layer lands on each shipped design system

The workflow is the same everywhere — build the design system's components
first, then apply `style.css` as the surface layer — but each system takes the
override slightly differently. In all cases the design-system components keep
their structure and semantics; only their surface changes.

### Material UI (Svelte → SMUI)

- SMUI themes via the `_smui-theme.scss` Sass partial. Set `$primary` to the
  brand's primary accent (the `@material/theme` with-config
  `$mdc-theme-primary`); SMUI's secondary and error map to the brand's
  secondary and tertiary hues.
- SMUI's elevation is the value most at odds with the style: drop every
  `@include elevation` shadow and replace with the hard offset `box-shadow`.
  Force the theme radii to `0`.
- The layer overrides SMUI's component classes (`.mdc-button`, `.mdc-text-field`,
  `.mdc-data-table`) — thick borders and offset shadows replace SMUI's filled,
  flat surfaces.

### shadcn/ui

- shadcn stores tokens as CSS variables in `globals.css` `:root` (space-
  separated HSL channels). Convert the brand's three hues to HSL and set them
  as `--primary`, `--secondary`, and `--destructive`; set `--background` to
  cream HSL and `--foreground` to `#1a1412` HSL.
- shadcn ships soft shadows and `--radius: 0.5rem` by default — force
  `--radius: 0px` and replace the shadow utilities with hard offsets.
- The layer then only has to restyle the semantic component classes — shadcn
  already exports them as variables, which makes the override small.

### IBM Carbon

- Carbon themes via the `$interactive-01` / Carbon v11 `$button-primary` theme
  tokens in the Sass theme. Set primary, secondary, and danger to the brand's
  three hues; set `$ui-background` to cream.
- Carbon ships elevation via `$shadow-*` tokens and `$radius` defaults — set
  the shadow tokens to none and the radius token to `0`, then apply the hard
  offsets in the layer.
- Carbon's structure is grid-rational; the layer's job is to replace its flat
  colour surfaces with bordered, shadowed blocks.

### GOV.UK Design System

- GOV.UK themes via `$govuk-brand-colour`, set before the `govuk-frontend`
  `@import` so the brand cascades to links, buttons, and the header. Point the
  accent at the brand's primary hue.
- GOV.UK is the most conservative of the four — panels, borders, and the
  classic blue. The layer's job here is the largest: add the thick borders and
  offset shadows to components while keeping GOV.UK's compliance features
  (strong focus styles) intact — recolour the focus outline to the brand accent
  rather than replacing it.
- Apply the style to the app's UI surfaces, not to the mandatory legal and
  accessibility text; GOV.UK's content hierarchy is a compliance feature.

## Checking your work

A page has landed the neubrutal style when:

1. It reads as a loud raw poster at a glance — thick black borders, hard offset
   shadows, saturated colours on cream, zero radius.
2. Every component carries the full border + shadow treatment; nothing is
   softened or left default.
3. The accent set is two or three saturated hues, each held in its role across
   the whole page — not scattered.
4. Text contrast is loud everywhere, and nothing animates except the press
   flattening.

If any check fails, fix the layer, not the components.