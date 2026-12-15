# Kijani House — Requirements

## User goal
A first-time visitor on a phone should understand the offer, trust the restaurant, and make a reservation or contact the team within about 60 seconds.

## Audience
Nairobi diners, couples, small groups, visitors looking for a relaxed evening meal, and mobile-first users who may arrive from Instagram, search, or WhatsApp.

## Primary action
Reserve a table.

## Secondary actions
Call, WhatsApp, get directions, and view the sample menu.

## Required sections
1. Sticky header with wordmark, navigation, booking CTA, theme toggle, and mobile menu.
2. Hero with restaurant positioning, atmosphere image, Nairobi opening-status badge, trust points, and booking/contact CTAs.
3. Filterable offer cards with individual image references, descriptions, starting prices, and preselection buttons.
4. Four-step dining experience.
5. Proof: rating summary, three clearly marked replaceable review placeholders, and a farm-to-table story.
6. Team portraits, roles, credentials, and biographies.
7. Prices and payment methods.
8. Gallery and lazy-loaded muted video-tour placeholder.
9. Accessible FAQ accordion.
10. Three-step booking flow with progress, validation, time slots constrained to configured opening hours, consent, Web3Forms placeholder, WhatsApp fallback, and confirmation state.
11. Visit section with address, highlighted current day hours, contact details, map placeholder/link, and directions.
12. Footer with auto-updating year and privacy note.

## Quality requirements
- Single-file HTML/CSS/JS, no framework or build step.
- Mobile-first and responsive at phone, tablet, and laptop widths.
- Montserrat typography with readable fallbacks.
- WCAG AA-conscious contrast, semantic labels, visible focus states, skip link, live status, and no keyboard traps.
- Light/dark theme follows system preference initially and persists manual toggle in guarded localStorage.
- No emoji as icons; use one inline SVG line-icon set.
- Sliders use scroll-snap, keyboard controls, gentle autoplay, and pause when off-screen, hovered, touched, or reduced motion is enabled.
- Gallery zoom supports click/tap, wheel, drag/pan, and pinch-like pointer gestures up to 4x.
- Keep editable content, hours, prices, image names, integration keys, and links in the commented `CONFIG` object at the top of the script.
- No unsupported awards, guarantees, claims, statistics, or personal credentials.

## Demo assumptions to replace
The business is fictional and the content is demonstration content for Kijani House, Nairobi. Replace the name, contact details, hours, menu, photos, team information, Web3Forms key, map link, and legal/privacy copy before launch.

## Acceptance checks
- `node --check` passes for the extracted script.
- Preview serves `/` and `/manus-routes.json` with HTTP 200.
- The main booking form validates and creates a client-side confirmation state.
- Closed days and times are not offered in the booking slots.
- Missing image files show “Photo coming soon” rather than another item’s photo.
