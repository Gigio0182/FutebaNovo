# Architecture and Data Model

## Runtime Shape

- Static browser pages and JavaScript live in [`../public/`](../public/); shared styling is in [`../public/style.css`](../public/style.css).
- Vercel route rewrites and API routing are defined in [`../vercel.json`](../vercel.json).
- Serverless handlers are CommonJS modules in [`../api/`](../api/). Shared parsing, auth, Firebase, group selection, cache, HTTP responses, and name normalization live in [`../api/_lib/`](../api/_lib/).
- Firestore access is through Firebase Admin in [`../api/_lib/firebase.js`](../api/_lib/firebase.js).
- The documented local application command is `npx vercel dev` (see [`../README.md`](../README.md)). `npm run dev` only invokes `node`; it is not the documented Vercel development server.

## Route Map

| URL | Page / handler | Behavior |
| --- | --- | --- |
| `/` and `/domingo` | `index.html`, `index-domingo.html` | Login page; Sunday is a separate group variant. |
| `/(domingo/)athletes` | `athletes.html`, `athletes-domingo.html` | Athlete CRUD and metric adjustments. |
| `/(domingo/)ranking` | `ranking.html`, `ranking-domingo.html` | Public overall ranking. |
| `/(domingo/)confirmados` | `confirmados.html`, `confirmados-domingo.html` | Confirmed roster and match administration. |
| `/(domingo/)partida` | `partida.html`, `partida-domingo.html` | Configure/start a match for a date. |
| `/(domingo/)partidas` | `partidas.html`, `partidas-domingo.html` | Match list, timer, events, awards, and finalization. |
| `/(domingo/)goleadores` | `goleadores.html`, `goleadores-domingo.html` | Goals leaderboard. |
| `/(domingo/)garcons` | `garcons.html`, `garcons-domingo.html` | Assists leaderboard. |
| `/(domingo/)melhores-defensores` | `melhores-defensores.html`, `melhores-defensores-domingo.html` | Defender leaderboard. |
| `/(domingo/)participacoes` | `participacoes.html`, `participacoes-domingo.html` | Participation leaderboard. |
| `/api/login`, `/api/logout` | `login.js`, `logout.js` | Issue or clear the auth cookie; login also returns a bearer token. |
| `/api/athletes` | `athletes.js` | GET, POST, PUT, DELETE athlete operations. |
| `/api/confirmados` | `confirmados.js` | GET, POST, PUT match/roster operations, DELETE a match record. |
| `/api/ranking` | `ranking.js` | Public GET ranking. |
| `/api/registrar` | `registrar.js` | Informational response. |

Parentheses in the route table mean the `/domingo` prefix is optional; they are notation, not literal URL syntax. Exact rewrite patterns are in `vercel.json`.

## Group Isolation

[`../api/_lib/group.js`](../api/_lib/group.js) reads `group` from the query and sanitizes it. Missing/empty group maps to the base collection names `athletes` and `confirmados`; a nonempty normalized group appends `_<group>`. The current UI uses the empty group and `domingo`, but the backend does not whitelist only those two values. The cache helper keys athlete/ranking data by collection name.

The standard pages generally omit the query parameter. Sunday pages either set `data-group="domingo"` for shared scripts or load a Sunday-specific script that calls the API with `?group=domingo`. Do not rely on page URL alone to select Firestore data: verify the request query and backend collection selector.

## Firestore Shape

### Athlete documents

Collections are selected as above. Athlete documents use Firestore document IDs plus `name`, `goals`, `assists`, `games`, `mvp`, `worst`, `defender`, and creation/update timestamps. The API normalizes names and prevents duplicates on create/rename, and metric changes are clamped at zero. [`../api/athletes.js`](../api/athletes.js) owns CRUD; [`../api/_lib/cache.js`](../api/_lib/cache.js) maintains a process-local cache.

### Confirmed-match documents

The `confirmados` collection is keyed by date (`YYYY-MM-DD`). A record can include:

- `names`, `date`, and creation/update timestamps;
- `teamNameA`, `teamNameB`, `teamA`, and `teamB`;
- `matchStatus` (`not-started`, `started`, or `finished`) and `matchTimer`;
- `events` (goal events), `scoreA`, and `scoreB`;
- aggregate-by-name maps `goalsByName`, `assistsByName`, `mvpByName`, `worstByName`, `defenderByName`;
- team-scoped maps `goalsByTeamName` and `assistsByTeamName`.

[`../api/confirmados.js`](../api/confirmados.js) normalizes reads and supports older records by rebuilding some team maps from roster membership. Goal events drive score calculations when present; otherwise legacy stat maps are fallback data. Athlete-level aggregates are also changed during match operations, so a change to one representation must be traced through every dependent write.

## Ranking

[`../api/ranking.js`](../api/ranking.js) computes points from athlete metrics:

```text
max(0, round_to_2_decimals(
	games * 0.5 + assists * 1.5 + goals * 2.5 + mvp * 3
	+ defender * 3 - worst * 0.5
))
```

The API sorts by points, goals, assists, MVP, defender, and games descending; then worst ascending; then name. [`../public/ranking.js`](../public/ranking.js) and its Sunday counterpart also calculate points in the browser but re-sort by points and name. This duplicates domain logic and creates drift risk; verify formula and visible tie order when changing ranking rules.

## API and Data-Flow Ownership

- Authentication and token verification: [`../api/_lib/auth.js`](../api/_lib/auth.js), called directly by handlers.
- Firebase credentials and Admin initialization: [`../api/_lib/firebase.js`](../api/_lib/firebase.js).
- JSON parsing, CORS, and response headers: [`../api/_lib/http.js`](../api/_lib/http.js).
- Athlete name cleanup and normalized lookup key: [`../api/_lib/names.js`](../api/_lib/names.js); similar logic is duplicated in browser scripts.
- Athlete reads/writes and aggregate metrics: `api/athletes.js` plus helper calls from `api/confirmados.js`.
- Confirmed roster, match events, scores, timer, awards, and match-to-athlete synchronization: `api/confirmados.js`.
- Ranking calculations and public projections: `api/ranking.js` and ranking/leaderboard browser scripts.

For a change, trace the visible page and its script to the API request, handler branch, collection selection, Firestore writes, cache behavior, and any derived UI or aggregate data. API contract and authorization details are in [auth-security-and-deployment.md](auth-security-and-deployment.md); match invariants are in [match-lifecycle.md](match-lifecycle.md).