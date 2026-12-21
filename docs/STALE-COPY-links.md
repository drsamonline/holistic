# The published copies link to the repository root, not to themselves

Found by `node gate-kit.js links` on 2026-12-21: 27 references across 3 pages do not resolve.

| Page | Broken references | First few |
|---|---|---|
| `docs/index.html` | 1 | `play/icon.svg` |
| `docs/play/index.html` | 11 | `assets/icon.svg`, `assets/icon-192.png`, `assets/css/app.css`, `assets/upi-qr.svg` |
| `landing/index.html` | 15 | `assets/icon.svg`, `app/`, `screenshots/mobile-numbers.png`, `screenshots/mobile-today.png` |

**What this is.** `docs/play/index.html` and `landing/index.html` are copies of the app and the
landing page that live one or two directories below the root, and their relative links still say
`assets/js/app.js` — which resolves to `docs/play/assets/js/app.js`, where nothing is. The files they
name all exist at the repository root. This is the same defect as a `docs/play/` copy that was made
before the page moved, and it is invisible on the live site only if Pages rewrites the paths, which
it does not.

**Why it is recorded rather than rewritten here.** Each page needs its relative references re-based
(`assets/…` → `../../assets/…` from `docs/play/`, `../assets/…` from `landing/`), and `docs/index.html`
additionally asks for `play/icon.svg`, which is not in `docs/play/`. Whether these copies are built by
`scripts/build-single-file.mjs` or hand-copied decides where the fix belongs — a hand edit to a
generated file is undone by the next build. That question is the owner's, and it is the same one
`open-materia-medica` is waiting on for its root `remedies/`.

Until it is answered, `links` stays red. **A blocked red beats a false green.**
