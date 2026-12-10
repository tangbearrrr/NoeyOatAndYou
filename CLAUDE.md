# NoeyOatAndYou — 3D Wedding Seating Demo

Single-page three.js (r128) app that turns a beach-wedding floor plan into an interactive 3D seating chart.

## Structure
- `index.html` — the whole app (HTML + CSS + one inline `<script>`). No build step.
- `lib/` — bundled three.min.js, OrbitControls.js, BufferGeometryUtils.js (global `THREE` build, not ES modules).
- `README.md` — usage notes.

## Run
Open `index.html` in Chrome/Safari (needs WebGL). Or serve: `python3 -m http.server` and visit localhost:8000.
UI font is the native OS system-sans stack (`-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,'Noto Sans Thai',Arial,sans-serif`) — no web font/network dependency, chosen for legibility across ages; `'Noto Sans Thai'` covers Thai guest/table names.

## Layout & coordinates
- World units are metres. Floor-plan pixels convert with `P2W(px,py)` (`SC=0.034`, origin `OX=680, OZ=100`).
- Beach/sea is at -z; guests face the ceremony arch at `AX=0.7, ARCH_Z=4.5`.
- `TPX` holds the 15 table positions (tables 1–7 left block, 8–15 right block); up to 10 seats each (`T<n>-S<1..10>`).
- `TABLE_NAMES` maps table id → custom display name (e.g. `1:'ญาติเจ้าสาว 1'`), via `tableName()`/`tableDisplay()`; the circular in-scene badge (`labelTex()`) auto-wraps/shrinks custom names to fit, plain numbers keep the big-digit style.
- Chairs/plates/napkins for seats with no assigned guest are hidden (not just the person) — see `refreshSeat()`'s use of `s.frame.visible`/`zeroMatrix` on the instanced plate/napkin meshes — so a table only ever shows as many chairs as it has guests.
- Other plan items: live band, 3 buffet tables, bar, photo backdrop, registration desk, welcome sign, palms, string lights.

## Data & state
- `guests[]` = `{id,name,seat|null}` — no group/category field; `seatOwner{seatId:guestId}` is derived via `indexGuests()`.
- `TABLE_GUESTS[tableIndex]` (0-based) holds the real guest list per table, sourced from the couple's actual seating chart; `sampleGuests()` flattens it in table/seat order. Table guest counts vary (1–9) and don't always reach `PER` (10).
- Seat cushion/body colors come from a fixed decorative `SEAT_PALETTE`, picked by hashing `guest.id` via `paletteIdx()` — purely cosmetic, not a category.
- Persisted to `localStorage` key `wedding3d-seating-v5`. "Reset" restores `sampleGuests()` (deterministic from `TABLE_GUESTS`). Bump the version suffix whenever `TABLE_GUESTS`/`TABLE_NAMES` change, so returning browsers load the new seed instead of a stale cached save.
- Mutate seating only through `assign()`, `unseat()`, `autoSeat()`, `clearSeats()`; they call `afterChange()` (labels, stats, panel, save).

## UI
- Right panel (Guests / Table tabs, ✕ hides it; "Guests" button restores). Bottom toolbar: Overview / Top / Aisle, Names, Sunset / Night.
- Picking: tap/click chair or table; "armed" guest flow = pick unseated guest, then tap an empty seat. Seat view via "View" on a seat row.
- Clicking a seated guest in the guest list (`locateGuest()`) flies to a close-up seat-focus camera (`seatFocus()`) over their table and shows a "Back to overview" button (`#backView`); it hides whenever another view/seat is entered.
- Lighting presets in `PRESETS` (only `sunset` and `night` are exposed in the UI; `day` still exists in code).

## Conventions
- Keep it a single self-contained HTML file; vanilla JS, no frameworks or bundler.
- Chairs/people share merged geometry; flowers are one `InstancedMesh` built by `flushBlooms()` — call `bloom()/cluster()` before it runs.
- Raycaster ignores `visible`, so `pick()` filters hidden meshes manually.
- If WebGL fails to start, the loading overlay shows an explanation; startup errors are printed there too.

## Loading screen
- `#loading` overlay with an inline `<script>` (before the three.js scripts) that draws the Noey Oat logo (`logo.png`, embedded as a data URI) on a white background; two soft light trails follow the logo outline and reveal it.
- Main app boots after a short delay (`__boot`) and calls `window.__loaderDone()` after its first frame; the loader shows for at least ~2.3s, flashes, then fades.
