# Kijani House — Architecture and design

## Product shape
A single-page, mobile-first restaurant website with no framework or build step. The experience is intentionally light: one `index.html`, a small `images/` and `videos/` asset convention, and browser-native APIs for theme, form state, sliders, lazy loading, and image zoom.

## Design movement
**Night Market Modern**: cinematic hospitality editorial with intimate evening light, restrained copper warmth, and tactile food-and-land imagery.

## Core principles
- Make the restaurant feel human and local before it feels polished.
- Use contrast and spacing to make booking feel obvious without shouting.
- Let photography carry appetite and atmosphere; never hide it under decorative overlays.
- Keep every factual detail replaceable from one config object.

## Color philosophy
Ink-green surfaces create a calm evening room. Warm cream keeps long copy readable and makes food photography feel tactile. Copper is reserved for the primary action so the eye learns one clear conversion cue.

## Layout paradigm
An editorial sequence of asymmetric two-column moments: copy and action sit beside a strong image, while sliders and wide story bands interrupt the rhythm. On mobile, the visual comes first and content follows in natural reading order.

## Signature elements
1. A small copper rule and circular mark that behave like a house seal.
2. Tall uppercase eyebrow labels with generous tracking.
3. Thin hairline borders and rounded 14px surfaces rather than heavy shadows.

## Interaction philosophy
Interactions are calm and reversible. Filters, sliders, accordion panels, modal zoom, and the booking form preserve context, announce state changes, and never hijack touch scrolling.

## Animation
Only transform and opacity are animated. Sliders use gentle movement and stop when off-screen, hovered, touched, or when the user prefers reduced motion. Theme changes use the View Transitions API when available and fall back to an instant state change.

## Typography system
Montserrat is loaded at 400, 500, 600 and 700 with a system fallback. Body copy is 16–17px at 1.65 line-height. Display headings use fluid `clamp()` sizing and are kept under 12 words where possible.

## Brand essence
A Nairobi dining room for people who like their food seasonal, their evenings unhurried, and their hospitality sincere. Personality: grounded, generous, quietly confident.

## Brand voice
Short, warm, specific sentences. The brand says what is on the plate, how the evening works, and what the guest should do next.

Example lines:
- “Dinner shaped by what the growers brought in this morning.”
- “Keep the evening open. We’ll take care of the table.”

## Wordmark and mark
The wordmark is set with a compact stacked lockup and a custom CSS seal: two leaf-like strokes inside a circular frame. The mark is deliberately simple so a future logo file can replace it without changing the layout.

## Signature brand color
Copper `#D08C4A`, used only for the main booking action and its focus/hover states.

## Technical architecture
- `index.html`: semantic markup, inline CSS, JSON-LD, and one main JavaScript block at the end of `<body>`.
- `images/` and `videos/`: user-replaceable media convention; generated demo image URLs are centralized in `CONFIG.media` and each photo tile has a missing-media fallback.
- `public/manus-routes.json`: route manifest for the single `/` page.
- `requirements.md`: product requirements and acceptance checks.
- No server or database is required for the demo. Web3Forms and WhatsApp remain client-side integration points until the owner replaces the placeholder key and number.
