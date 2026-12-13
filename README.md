# Xgo Local Events — v1.2

An original demo events board for Sunshine Coast local markets and community events. Single file, works offline — open `index.html` in a browser.

## v1.2 changes (13 Dec 2026) — Peak Performance upgrade
- Faster loading and smoother feel, no features changed: single cached time formatter for the demo log (was a new toLocaleTimeString options object per entry); search text precomputed per event and the search input debounced to 150 ms (was a full list rebuild on every keystroke, rebuilding the search string per event); "today" uses the day computed once per render (was a fresh `new Date()` per event); event list built in a DocumentFragment with DOM nodes instead of an innerHTML string parse per item; "what's on today / next" is now a day → events map lookup instead of repeated full-array filters, and the today/next lines are only rewritten when their text actually changed
- Single file, no external dependencies, 44px touch targets, glassy cards and demo log ("Demo log · simulated entries only") unchanged; honest limits unchanged; no price change; nothing published

## v1.1 changes (13 Dec 2026) — 2027-spec polish
- Cleaner, more professional look: rounder (18px) glassy cards with soft shadows, tighter header with a neat SVG calendar icon, tabular numbers on the event count line
- New on-screen **Demo log · simulated entries only** panel: timestamped local demo entries (day/type filters, favourites saved/removed, event detail opened), capped at 20, with a Clear button; session-only, not saved or sent anywhere
- 2027-spec polish: 44px touch targets on chips, buttons and search, visible keyboard focus, dark-mode colours (follows your system setting), responsive phone + desktop layout, no external resources so it still loads fast and works offline
- Clearer privacy note in the footer: favourites stay in this browser only; the demo log is session-only
- Honest limits unchanged: demo only, not a live events guide, no tickets/prices/bookings, demo community events labelled DEMO everywhere

## What's in it

- **4 real markets, only with the days and hours already known** — nothing else invented about them:
  - Eumundi Markets — Wednesdays & Saturdays (hours not listed in this demo)
  - Noosa Farmers Market — Sundays (hours not listed in this demo)
  - Kawana Farmers Market — Saturdays, 7am–12pm
  - Yandina Country Market — Saturdays, 6am–12pm
- **4 demo community events, each clearly labelled DEMO** — Demo Community Picnic (Sat), Demo Garage Sale (Sun), Demo Neighbourhood Book Swap (Wed), Demo Park Clean-Up Morning (Sat). Made-up samples with sample times and a sample location only, to show how the board works. Not real events.
- **What's on today** — computed from the real day of the week, plus the next day with events.
- **Filter by day** — All days, Today, or any weekday (Sun–Sat).
- **Filter by type** — All events, Markets only, Demo community only, My favourites.
- **Search** — by event name or place.
- **Detail panel** — tap (or Enter on) any event for days, hours, place and a note that no tickets are sold or listed.
- **My favourites** — save events; stored locally in the browser only (`xgo_local_events_favs_v1`), with a favourites-only view. Nothing leaves the device.

## Honest limits

Demo only — not a live events guide. Xgo is not affiliated with any market listed. No tickets, prices or bookings are shown or handled. No real event dates, times, venues or tickets are invented for real events, and the demo community events are labelled DEMO wherever they appear. Market hours can change — the app says to check with each market before going.

Original design, no copied branding, no external scripts or images.

## Files

- `index.html` — the whole app, single file, works offline. Open it in a browser.
- `README.md` — this file.

## Test

jsdom tests (see test script in `/tmp/peak-test-events.js`, jsdom from `~/workspace/test-v130/node_modules`): page loads with 8 events, market days/hours exactly as given, no invented hours for Eumundi/Noosa, Saturday/Sunday/Wednesday filtering, Today view, type filters, search, detail panel, favourites add/remove/persist in localStorage, favourites-only view, empty state, and no external script sources. Re-tested after v1.2 Peak Performance (13 Dec 2026): **23/23 jsdom checks pass, 0 JS errors**; `node --check` PASS on the extracted inline script.

Suggested price if listed on Gumroad: US$19 — unchanged in v1.1 and v1.2. Suggested GitHub repo (private, after approval): `Xgo-Local-Events`.
