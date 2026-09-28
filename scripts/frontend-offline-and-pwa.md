# Frontend, Offline, and PWA

## Page-to-Script Map

All pages load the shared stylesheet and PWA registration from `public/`. Login pages use `login.js` or `login-domingo.js`; athlete pages use `athletes.js` or `athletes-domingo.js`; ranking pages use separate standard/Sunday scripts. `confirmados.html` and `confirmados-domingo.html` share `confirmados.js`. Standard/Sunday `partida` pages share `partida.js`; standard/Sunday `partidas` pages share `partidas.js`. Leaderboards have separate paired scripts for goals, assists, defenders, and participation. Check each HTML `<script>` tag and `data-group` before changing a page; Vercel path rewriting alone does not set API group state.

## Sessions and Browser Storage

The login API provides an `HttpOnly` cookie plus a token returned to JavaScript. Browser scripts keep bearer tokens in `localStorage` and use group-specific token keys. Logout clears both cookie and local token. Tokens and any local caches/queues are browser-origin scoped, not encrypted application storage.

| Purpose | Standard key | Sunday key |
| --- | --- | --- |
| Auth token | `app_futeba_token` | `app_futeba_domingo_token` |
| Athlete offline queue | `app_futeba_offline_queue` | `app_futeba_domingo_offline_queue` |
| Athlete cache | `app_futeba_athletes_cache` | `app_futeba_domingo_athletes_cache` |
| Confirmed-roster queue | `app_futeba_confirmados_queue` | `app_futeba_domingo_confirmados_queue` |
| Match setup draft | `app_futeba_partida_draft` | `app_futeba_domingo_partida_draft` |
| Finalization draft | `app_futeba_finalize_draft` | `app_futeba_domingo_finalize_draft` |

`app_futeba_partidas_update` is shared between groups; its payload includes `group` and date, so keep those checks when changing cross-tab refresh behavior.

## Offline Mutation Behavior

- `athletes.js` and `athletes-domingo.js` optimistically update a local athlete cache and queue create, metric, rename, and delete actions in `localStorage`. `flushQueue` replays sequentially when connectivity returns, then reloads authoritative data. Queue actions are not server-side idempotency tokens; retries and stale state need consideration.
- `confirmados.js` uses group-specific queue storage and replays supported `save-list`, `delete-record`, `set-team`, and player award actions in order. Not every match mutation is queued offline; inspect the specific handler before promising offline support. Failed replay retains pending actions.
- `partida.js` persists a group/date-bound team setup draft. `partidas.js` persists finalization selections by group. These drafts are not an offline write queue; API calls still need a connection.
- Several pages refresh on return to foreground or periodically and notify sibling tabs through the storage event. Changes can race with cached or queued state.

## Service Worker and Caches

[`../public/pwa.js`](../public/pwa.js) registers [`../public/sw.js`](../public/sw.js). The worker precaches navigation routes and static files on install, clears older named caches on activation, uses network-first for navigations/static same-origin GETs, and has a separate API GET strategy. API requests marked `no-store` or containing `_ts` bypass the service-worker API cache; other successful GETs are cached and can be served offline for up to the configured expiration. Mutating requests are not intercepted by the worker; offline mutation support belongs to the page-level queues.

The HTTP response helper also sets cache headers and the API process has a separate five-minute memory cache. Treat these as distinct layers. When changing cache behavior, review request `cache` options, query/group keys, service-worker cache name and precache list, server response headers, and invalidation behavior together. Authenticated athlete GET responses currently pass through the generic API caching path; see [auth/security](auth-security-and-deployment.md).

The PWA manifest is [`../public/manifest.webmanifest`](../public/manifest.webmanifest); shared version display and keyboard handling are in `pwa.js`. `sw.js` precaches `icon.svg` and the route/script set, so newly added assets/pages need corresponding manifest/cache decisions.

## Rendering and Group Safety

Ranking and all four leaderboard families currently interpolate athlete names into `innerHTML` without escaping. Use safe DOM APIs or output-context escaping for all API/local-storage values. Other rendering helpers in `confirmados.js`, `partida.js`, and `partidas.js` escape names and attributes; preserve those boundaries.

For every standard/Sunday change, check:

- HTML points to the intended JS file and sets `data-group="domingo"` when using shared scripts.
- API URLs include the correct group and Firestore queries remain isolated.
- Local-storage token, queue, cache, and draft keys do not cross groups; shared notification keys validate their group payload.
- Offline replay remains ordered, errors retain actionable pending work, and the online path reloads authoritative server state.
- Service-worker cache does not serve stale or authenticated data to an unintended session.