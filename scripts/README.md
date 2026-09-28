# AI Engineering Manuals

These manuals capture the current behavior of the Futeba application for future bug fixes and enhancements. They are code-oriented context, not executable scripts, and do not replace reading the implementation around a reported issue.

## How to Use Them

1. Start with this index and [architecture and data model](architecture-and-data-model.md).
2. Add [auth, security, and deployment](auth-security-and-deployment.md) for any API, session, Firebase, cache, or rendering change.
3. Add [match lifecycle](match-lifecycle.md) for confirmations, teams, match events, awards, scores, or athlete aggregates.
4. Add [frontend, offline, and PWA](frontend-offline-and-pwa.md) for pages, browser state, offline behavior, service-worker caching, or UI rendering.
5. Use [change review prompt](change-review-prompt.md) to prepare a concrete AI task and its verification criteria.

The manuals describe observed behavior as reviewed on 2026-09-28. Verify source code and deployment configuration again before relying on details; update the manuals when implementation changes.

## Project Map

| Area | Source of truth |
| --- | --- |
| Vercel URL routing | [`../vercel.json`](../vercel.json) |
| Local setup and Firebase configuration guidance | [`../README.md`](../README.md), [`../.env.example`](../.env.example) |
| Dependencies and package commands | [`../package.json`](../package.json) |
| API handlers | [`../api/`](../api/) |
| Shared API behavior | [`../api/_lib/`](../api/_lib/) |
| Browser pages, scripts, styles, and PWA | [`../public/`](../public/) |
| AI task intake and change checklist | [`change-review-prompt.md`](change-review-prompt.md) |

The application uses static HTML, browser JavaScript, Vercel serverless Node.js handlers, Firebase Admin/Firestore, and a service worker. There is no frontend framework or automated test/lint command configured in `package.json`; do not assume a test suite exists.

## Routes and Variants

The standard routes are `/`, `/athletes`, `/ranking`, `/confirmados`, `/partida`, `/partidas`, `/goleadores`, `/garcons`, `/melhores-defensores`, and `/participacoes`. Sunday equivalents are under `/domingo`, routed to `*-domingo.html` pages by [`../vercel.json`](../vercel.json).

`confirmados.js`, `partida.js`, and `partidas.js` are shared by both variants and read `data-group="domingo"` from Sunday pages. Athlete management, login, ranking, and leaderboard scripts have separate standard/Sunday files. Keep page, script, URL, query parameter, local-storage key, and Firestore group aligned when changing either variant.

## High-Value Review Risks

These are confirmed observations from source review, not fixes made by these manuals:

- `POST /api/confirmados` and nearly all `PUT` actions lack backend authentication checks. The `reset-match` PUT action and `DELETE` are checked; do not treat UI visibility or a client token as an authorization boundary. See [auth and security](auth-security-and-deployment.md).
- Ranking and leaderboard scripts interpolate persisted athlete names into `innerHTML` without escaping. This affects both groups and the ranking, goals, assists, defender, and participation views.
- The match reset handler decrements defender aggregates but does not clear the stored `defenderByName` map. It also derives aggregate assist decrements from goal events, although standalone `add-assist` actions do not create events.
- API responses use a public cache header, and the service worker caches successful GET API responses. Review authenticated response isolation and offline behavior when changing these paths.
- Match records and athlete aggregates are written in separate Firestore operations; partial failures can leave them inconsistent.

See the topical manuals for exact source paths and verification guidance. Do not put secret values, Firebase service-account contents, or real credentials in prompts or documentation.