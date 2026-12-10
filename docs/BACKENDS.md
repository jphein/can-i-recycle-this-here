# can-i-recycle-this-here — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| real API | Vision model API (OpenAI-compatible; default base is Nebius Token Factory, overridable with `VISION_BASE_URL`) | identifies the item in a photo | unclear | unclear | live | `VISION_API_KEY` | no |
| feed | Nevada County recycling guide and transfer-station pages | rule source text | public county pages | rights and terms unclear | live | none | yes (plain HTTP GET, `scripts/fetch-sources.sh:9`) |
| feed | WM (Waste Management) Grass Valley calendar and McCourtney Road transfer-station brochure (PDFs) | rule source text | public PDFs | rights and terms unclear | live | none | yes (plain HTTP GET, `scripts/fetch-sources.sh:24-26`) |
| feed | CalRecycle household hazardous waste information page | rule source text | public page | rights and terms unclear | live | none | yes (plain HTTP GET, `scripts/fetch-sources.sh:22`) |
| feed | Wikimedia Commons API | test fixture images only | public API | licence per file unclear | live | none | yes |

## Where this came from

- Vision API: `server.mjs:7`, `scripts/vision-preflight.mjs:5-7`, `scripts/photo-test.mjs:13`
- County pages: `data/rules.json:16`, `data/rules.json:23`, `scripts/fetch-sources.sh:18`, `scripts/fetch-sources.sh:20`
- WM PDFs: `data/rules.json:30`, `data/rules.json:37`, `scripts/fetch-sources.sh:24`, `scripts/fetch-sources.sh:26`
- CalRecycle: `data/rules.json:44`, `scripts/fetch-sources.sh:22`
- Wikimedia Commons: `scripts/get-fixtures.py:18`

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
