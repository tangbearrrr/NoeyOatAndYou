# NoeyOatAndYou — 3D Wedding Seating Demo

Single-page three.js (r128) app that turns a beach-wedding floor plan into an interactive 3D seating chart.

## Structure
- `index.html` — the whole app (HTML + CSS + one inline `<script>`). No build step.
- `lib/` — bundled three.min.js, OrbitControls.js, BufferGeometryUtils.js (global `THREE` build, not ES modules).
- `README.md` — usage notes.

## Run
Open `index.html` in Chrome/Safari (needs WebGL). Or serve: `python3 -m http.server` and visit localhost:8000.
Google Fonts are optional (system-font fallback).

## Layout & coordinates
- World units are metres. Floor-plan pixels convert with `P2W(px,py)` (`SC=0.034`, origin `OX=680, OZ=100`).
- Beach/sea is at -z; guests face the ceremony arch at `AX=0.7, ARCH_Z=4.5`.
- `TPX` holds the 16 table positions (tables 1–8 left block, 9–16 right block); 10 seats each (`T<n>-S<1..10>`).
- Other plan items: live band, 3 buffet tables, bar, photo backdrop, registration desk, welcome sign, palms, string lights.

## Data & state
- `guests[]` = `{id,name,group,seat|null}`; `seatOwner{seatId:guestId}` is derived via `indexGuests()`.
- Groups: vip, bride, groom, friends, work (`GROUPS`, `GORDER`).
- Persisted to `localStorage` key `wedding3d-seating-v1`. "Reset" restores `sampleGuests()` (seeded, deterministic).
- Mutate seating only through `assign()`, `unseat()`, `autoSeat()`, `clearSeats()`; they call `afterChange()` (labels, stats, panel, save).

## UI
- Right panel (Guests / Table tabs, ✕ hides it; "Guests" button restores). Bottom toolbar: Overview / Top / Aisle, Names, Sunset / Night.
- Picking: tap/click chair or table; "armed" guest flow = pick unseated guest, then tap an empty seat. Seat view via "View" on a seat row.
- Lighting presets in `PRESETS` (only `sunset` and `night` are exposed in the UI; `day` still exists in code).

## Conventions
- Keep it a single self-contained HTML file; vanilla JS, no frameworks or bundler.
- Chairs/people share merged geometry; flowers are one `InstancedMesh` built by `flushBlooms()` — call `bloom()/cluster()` before it runs.
- Raycaster ignores `visible`, so `pick()` filters hidden meshes manually.
- If WebGL fails to start, the loading overlay shows an explanation; startup errors are printed there too.
