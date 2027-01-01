# Cleaning Instant-Quote + Booking — MVP demo

**Honest label:** MVP-functional demo/prototype. Fictional business, people, prices,
and reviews. No real customers, traction, sending, payments, or accounts.
Entries save **only in this browser** (localStorage) via the MVP bar at the top
of the page — use **View saved** to see saved submissions and **Clear saved
data** to wipe them. Do not enter real personal, health, or financial data.

## Run
Open `index.html` in any modern browser.

No build step, no server, no internet needed (external font links removed;
system font fallbacks). Works from disk or any static host; mobile layout included.

## Core workflow (works end-to-end)
- Step 1: service, bedrooms/bathrooms, sq-ft band, frequency discount, extras → live itemized price.
- Step 2: date/time picker with required-selection errors. Step 3: validated booking form → confirmation with copy/download summary; submission persists locally.
- ZIP service-area check.

## Accessibility / validation
Skip link, labeled fields, visible `:focus-visible` outlines, aria-live status,
`prefers-reduced-motion` support, 16px mobile inputs, inline validation with
error messages and `aria-invalid`, empty state in the saved-submissions panel.

## Known gaps before selling
Real backend/accounts, sending (email/SMS), payments, analytics/SEO, real branding/copy/photos, legal/privacy pages, and client-specific pricing/service area. Real calendar availability, card-on-file, reminders, and cleaner assignment are simulated/absent.

## Tests
From the group folder: `node tests/run-tests.mjs` (structure, labels, links,
offline/no-secrets, inline-JS syntax, persistence/validator units, quote math).
Results are recorded in `../GROUP-STATUS.md` (suite: `../../GROUP-STATUS.md`).
