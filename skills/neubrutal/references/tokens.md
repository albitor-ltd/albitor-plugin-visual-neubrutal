# Neubrutal tokens

The full token set for the neubrutal style. `style.css` is the working copy of
these; this file documents the *roles*, so the layer keeps its logic when values
change.

## Colour roles

| Role | Token | Placeholder | Purpose |
|---|---|---|---|
| Paper | `--vs-paper` | `#fff4e0` | Page background — the cream the colours sit on. |
| Surface | `--vs-surface` | `#ffffff` | Cards, inputs, tables, tags, secondary buttons. |
| Ink | `--vs-ink` | `#111111` | Borders, shadows, header bar, block labels. |
| Body | `--vs-body` | `#1a1412` | Body text. |
| **Primary** | `--vs-blue` | `#3a86ff` | **Primary accent — main buttons, focus, em words, empty shadow.** |
| **Secondary** | `--vs-yellow` | `#ffd23f` | **Secondary accent — header shadow, current nav, focus shadow, table head.** |
| **Tertiary** | `--vs-pink` | `#ff5d8f` | **Tertiary / danger accent — kickers, danger button, card shadow.** |
| Zebra | `--vs-zebra` | `#fff1cf` | Table even-row fill. |

Status tones map onto the accent set:

| Tone | Value | Used on |
|---|---|---|
| Success | `#28c16b` | `.tag--green`, `.notify--success` |
| Warning | `#ffb703` | `.tag--amber` |
| Danger | `#ff5d8f` | `.tag--red`, `.notify--error` (same as tertiary accent) |
| Info | `#3a86ff` | `.tag--blue`, `.notify--info` (same as primary accent) |

### Brand-palette substitution (the rule that must be followed)

The placeholder values are cream, black, and three saturated hues. When applying
the layer to a delivered app:

1. **The three accents (`#3a86ff`, `#ffd23f`, `#ff5d8f`) are always replaced by
   the app's own saturated palette.** Neubrutal is built on **a couple of
   saturated colours, held everywhere** — the brand should supply two or three
   loud hues. Primary goes to main buttons and focus; secondary to header
   shadows, current nav, and table heads; tertiary to kickers, the danger
   button, and card shadows. Keep the same hue across all of a role's
   occurrences.
2. **The cream paper and the black stay.** Replacing cream with white is allowed
   (it is the "neutral" of the style); replacing black with a softer dark reads
   as a bug.
3. **Two or three accents maximum.** More hues and the page stops being loud and
   becomes noisy. One hue held everywhere is the floor, not the ceiling.

## Type

| Role | Token | Value | Notes |
|---|---|---|---|
| UI | `--vs-font-ui` | system-ui, -apple-system, "Segoe UI", Roboto, sans-serif | Chunky grotesk; heavy weights; uppercase; tight tracking. |

- Display: hero `clamp(40px, 6vw, 60px)`, line-height `0.95`, uppercase,
  tracking `-0.01em`, capped at `12ch`. Card titles `18px`, empty titles
  `18px`, header brand `18px`.
- **Uppercase is the system**: kickers, block labels, nav, buttons, labels,
  table headers, tags, notify titles. Sizes `12–15px`, tracking `0.02em`.
- Body copy `14–16px`, weight `500`, line-height `1.55`. A slightly heavier
  weight than default keeps the poster feel at body sizes.

## Space

- Blocky and offset: header `12px 16px` padding with `48px` margin after;
  hero kicker rotated `-2deg`; cards and empty states `20px`/`32px 24px`
  padding; buttons `12px 22px`; inputs `10px 12px`.
- Offset is a feature: stickers rotate `1–2deg`, shadows sit `4–6px` off their
  shape. Nothing floats evenly.

## Radius

`--vs-radius: 0`. Zero radius everywhere — the sharper, the louder.

## Shape & depth

- Borders: `--vs-border-w: 3px` on components and inputs, `--vs-border-w-med:
  2px` on tags.
- Shadows are **hard offset shadows, never soft or blurred**:
  `--vs-shadow: 5px 5px 0` (buttons), `--vs-shadow-strong: 6px 6px 0` (header,
  cards, empty), `--vs-shadow-med: 4px 4px 0` (kickers, notify, focus).
- Disabled buttons drop their shadow entirely.

## Motion

- `--vs-duration-snap: 60ms`, `--vs-ease: ease`.
- The only transition is the press: `transform` and `box-shadow` flatten when a
  button is active. Nothing else animates — no fades, no slides, no parallax.