# Wochenkorb

Weekly ALDI SÜD + LIDL deals, a budgeted shopping list for four, deal-based recipes with cook mode, and the stores around Bolanden (Kirchheimbolanden) and Kaiserslautern.

Live site: https://mattyicematrix.github.io/wochenkorb/

## How it works
- Static site: `index.html`, `style.css`, `app.js`, `data.js`. No server, no accounts, no tracking.
- `data.js` holds this week's data (`window.__WK_DATA__`): `meta`, `offers`, `staples`, `stores`, `homes`, `recipes`. `app.js` loads it into a small in-page database with its own query builder.
- Each person's list, budget, favorites and menu are stored only in their own browser (`localStorage`).
- `data.js` is meant to be replaced every Monday morning with the new week's deals and recipes.
  **That refresh is not currently running:** the committed data is KW 40 (valid 28 Sep – 3 Oct 2026)
  and has not changed since 26 September. The site detects this itself — once the data is more than a
  fortnight past its `validTo`, the banner stops promising new deals on Monday and says plainly that
  the offer prices are out of date. Shelf prices and the list still work.

## Security
- Content-Security-Policy: scripts only from this site; no network requests from the page; fonts served from this site too (`fonts/`, SIL OFL 1.1), so no visitor IP address reaches a third party.
- All text is escaped before rendering; saved browser data is validated on every load.
- `noindex` so search engines don't list it; `no-referrer` on outgoing links.

## Checked claims
`python3 tools/check_claims.py` checks the statements above against the files: the Content-Security-Policy, that the page makes no network requests and loads no outside script, the `data.js` shape, and the data week this file names. It runs on every push.

## Artifact build
`python3 tools/build_artifact.py` inlines everything into one file for the Claude artifact version.
