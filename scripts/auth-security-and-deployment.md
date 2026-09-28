# Auth, Security, and Deployment

## Authentication Flow

[`../public/login.js`](../public/login.js) and [`../public/login-domingo.js`](../public/login-domingo.js) submit the shared password to `POST /api/login`. [`../api/login.js`](../api/login.js) validates it through [`../api/_lib/auth.js`](../api/_lib/auth.js), issues a signed seven-day token, returns it as JSON, and sets an `HttpOnly`, `Secure`, `SameSite=Lax` cookie. Browser scripts store the returned token in group-specific `localStorage` and send it as a Bearer token for protected requests; same-origin requests can also use the cookie.

`requireAuth` accepts either a valid Bearer token or the `auth_token` cookie. Logout clears the cookie and the frontend removes its local token. Client-side login indicators and hidden buttons are presentation only; the API must enforce authorization for every protected mutation.

## Current Endpoint Authorization

| Endpoint | Current behavior observed in handler |
| --- | --- |
| `GET /api/ranking` | Public. |
| `GET /api/athletes` | Requires auth. |
| `POST`, `PUT`, `DELETE /api/athletes` | Require auth. |
| `GET /api/confirmados` | Public. |
| `POST /api/confirmados` | No `requireAuth` check. |
| `PUT /api/confirmados` | `reset-match` checks auth; other recognized actions do not. |
| `DELETE /api/confirmados` | Requires auth. |

The unauthenticated roster/match mutations are a confirmed authorization gap in [`../api/confirmados.js`](../api/confirmados.js). The UI's token headers do not make those operations protected. Treat this as a high-priority security finding when planning fixes; inspect every method/action branch and preserve only intentionally public reads.

## Secrets and Firebase Environments

[`../api/_lib/firebase.js`](../api/_lib/firebase.js) resolves credentials from environment-specific Base64 variables, then environment-specific raw JSON variables, legacy variables, and finally a local `firebase-service.json`. The environment name comes from `FIREBASE_ENVIRONMENT` or `VERCEL_ENV`. [`../.env.example`](../.env.example) lists variable names without values; [`../README.md`](../README.md) documents deployment setup.

[`../api/_lib/auth.js`](../api/_lib/auth.js) contains fallback values for the admin password and token-signing secret. Production and preview deployments must explicitly configure strong, distinct secrets; never document or paste actual credential values. `firebase-service.json`, `.env.local`, and Vercel local state are ignored by Git in this workspace. Do not read, print, commit, or include their contents in an AI prompt.

## Caching and Browser Data

[`../api/_lib/http.js`](../api/_lib/http.js) applies `Cache-Control: public, max-age=60` through the shared JSON response function, including responses from authenticated handlers. [`../public/sw.js`](../public/sw.js) caches successful GET API responses and serves a recent cached response after network failure. Athlete requests can include authorization, but the API response does not set a cache partition keyed to the user/session. This is a confirmed cache-isolation risk to assess, especially on shared devices and for offline use; check service-worker `Cache.match` behavior, headers, and all authenticated GET call sites before changing caching.

The in-memory helper cache in [`../api/_lib/cache.js`](../api/_lib/cache.js) expires entries after five minutes and separates collections by key. This is separate from HTTP/browser/service-worker caching; invalidating one layer does not invalidate the others.

## Rendering Risk

Athlete names are persisted data. `ranking.js`, `ranking-domingo.js`, and the standard/Sunday `goleadores`, `garcons`, `melhores-defensores`, and `participacoes` scripts insert `row.name` into HTML templates without escaping. The sink is `innerHTML`; source values come from the public ranking API. This is a confirmed stored-XSS risk. When changing leaderboard output, use safe text insertion or context-appropriate escaping for every untrusted value, not only the overall ranking.

Other pages such as `confirmados.js`, `partida.js`, and `partidas.js` define HTML/attribute escaping helpers; verify escaping matches each output context rather than assuming one helper makes all templates safe.

## Deployment and Verification

- Local server: `npx vercel dev` as documented in [`../README.md`](../README.md).
- Vercel routes and standard/preview page rewrites: [`../vercel.json`](../vercel.json).
- Package commands: [`../package.json`](../package.json) currently defines only `dev: node`; no test or lint script is configured, and no test/spec files were found during this review.
- Before deploying auth/config changes, verify required environment variables in the target Vercel scope, confirm production and preview use the intended Firebase project, and never print secret values in logs.
- For security changes, test unauthenticated, valid-token, expired/invalid-token, cookie, and Bearer-token cases directly against each affected endpoint. Test browser cache behavior separately from API handler behavior.