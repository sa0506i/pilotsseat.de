# pilotsseat.de

Website of the Pilot’s Seat app, served by GitHub Pages from `main` (root), custom domain `pilotsseat.de` (`CNAME`). No build step, no third-party requests, and JavaScript only on the product page, a few inline lines: for the two Free/Pro comparison sliders (without it they stay at 50 %) and to open the answer a link points to (`#faq-…`; without it the page scrolls to the closed question): the B612 fonts (SIL OFL, `assets/fonts/OFL.txt`) are self-hosted and the icons (Lucide, ISC) are inlined as SVG.

| Path                 | Content                                                                                                         |
| -------------------- | --------------------------------------------------------------------------------------------------------------- |
| `index.html`         | Product page along a flight: at the gate, in the air, after landing; then Free and Pro, FAQ (answers with an id `faq-…` are linked from the support page), contact |
| `privacy/index.html` | Privacy policy (English `#privacy`, German `#datenschutz`, deletion `#delete-data`) and terms of use (`#terms`) |
| `support/index.html` | Support contact and common questions                                                                            |
| `imprint/index.html` | Imprint (§ 5 DDG) of Sapifex UG (haftungsbeschränkt)                                                            |
| `404.html`           | Page not found (absolute paths, GitHub Pages serves it at any depth)                                            |
| `assets/site.css`    | Styles from the Pilot’s Seat design system (skin "classic")                                                     |
| `assets/img/`        | Store screenshots (PNG, 2272 × 1278), their WebP copies for the page, the Free/Pro pairs (`compare-*.webp`), icon |

## Editing rules

- Colours, type, spacing and lines follow the app's design system (PilotsSeat repo: `docs/design/design-system.md`, `docs/design/tokens.json`). Change the tokens there first, then the custom properties at the top of `assets/site.css`. Dark only, like the app; lists are lines, not boxes; `accent` only for links and buttons.
- Icons: Lucide only, from the app's fixed mapping, inlined as `<svg class="ic" viewBox="0 0 24 24">`.
- Every content change on a legal page bumps its "Last updated" / "Stand" date in the same commit. The privacy policy must match the app and the store privacy forms (Play data safety, App Store App Privacy).
- Screenshots and the icon come from the PilotsSeat repository (`docs/release/store-screenshots/<date>/web/`, `assets/pilotsseat-icons/`); copy them over when they change. The page shows WebP copies without the black bars (rows 128 to 1150): `<name>.webp` (2272 × 1022) and `<name>-1136.webp` for phones; make both again from a new PNG. Four pictures are in no store set (2027-01-01): `glass-wide-climb` and `hud-combiner-turn` come from `docs/release/store-screenshots/2026-12-29/raw/`, `gate-ready` (the live panel at the gate with the checklist complete) and `classic-hd-night` (the demo flight's climb, Classic HD with Night lighting) were taken on the Pixel_9 emulator; all cropped like the store shots (columns 147 to 2419, rows 0 to 1022 of the raw 2424 × 1080 shot).

## Publishing (GitHub Pages)

1. GitHub → `sa0506i/pilotsseat.de` → Settings → Pages → Source "Deploy from a branch", branch `main`, folder `/ (root)`.
2. Custom domain: `pilotsseat.de` (read from `CNAME`).
3. DNS at the registrar of `pilotsseat.de`:
   - four `A` records for the apex: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - optionally four `AAAA` records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `CNAME` record `www` → `sa0506i.github.io`
   - delete the registrar's own default `A`/`AAAA` records for the apex: a leftover `AAAA` record kept GitHub's DNS check and certificate from succeeding for hours on sapifex.com.
4. Once the certificate is issued: "Enforce HTTPS".

Until the domain resolves, the site is at `https://sa0506i.github.io/pilotsseat.de/` (relative links, so it works there too; only `404.html` uses absolute paths).

## Store URLs (once live)

| Field                         | URL                              |
| ----------------------------- | -------------------------------- |
| Privacy policy (both stores)  | `https://pilotsseat.de/privacy/` |
| Support URL / contact website | `https://pilotsseat.de/support/` |
| Marketing URL (App Store)     | `https://pilotsseat.de/`         |

Until the stores point here, `https://sapifex.com/pilots-seat/privacy/` stays online.
