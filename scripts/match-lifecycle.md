# Match Lifecycle

## Ownership and Storage

[`../api/confirmados.js`](../api/confirmados.js) is the server-side source of truth for confirmed rosters and match state. The `confirmados` Firestore document ID is the date (`YYYY-MM-DD`); the selected group chooses the collection. [`../public/confirmados.js`](../public/confirmados.js) edits the roster and exposes match actions, [`../public/partida.js`](../public/partida.js) configures teams and starts a match, and [`../public/partidas.js`](../public/partidas.js) displays and operates matches. The latter two scripts are shared by standard and Sunday pages and select their group from `body.dataset.group`.

## Lifecycle

1. **Save confirmed roster (`POST`)**: normalize and deduplicate names, save/update that date's record, and synchronize athlete `games` counts against the previous roster. `GET` with a date returns one record; without a date it returns the latest 24.
2. **Configure/start (`PUT start-match`)**: select at least one athlete in each team, prohibit overlap, and reject another started match in the same group. The backend stores team names/rosters, changes status to `started`, and initializes or retains timer state.
3. **Operate match**: timer actions pause/resume elapsed time; team assignment changes roster membership; goal actions append goal events and update score/stat maps; standalone assist actions update assist maps and athlete totals; MVP/worst/defender selection updates match maps and athlete aggregates.
4. **Finalize (`PUT finalize-match`)**: only a started match can finish. MVP and worst cannot be the same athlete. The timer pauses and selected awards are synchronized to athlete documents.
5. **Reset (`PUT reset-match`)**: attempts to reverse match-derived athlete metrics and resets the match to `not-started`. In the current handler, this is the only `PUT` action that checks auth; see [auth/security](auth-security-and-deployment.md).
6. **Delete (`DELETE`)**: removes a date record and decrements games for its previous confirmed names; this branch requires auth.

## Data Invariants to Preserve

- A match date belongs to one group-specific collection. Include the group parameter when calling shared clients and when testing both variants.
- Each confirmed name should be normalized once for comparisons; display spelling is preserved from the canonical roster name.
- A player may not be in both teams when starting a match. Goal/assist actions need a resolvable team; assists for goals must belong to the scoring team.
- Own goals change the scoring team's score but do not increment the player's goals aggregate.
- Goal events are the preferred source for score and event-derived goal/assist maps. Older records may use stat maps as fallback.
- A match's roster and award/event maps must reconcile with athlete-level `games`, `goals`, `assists`, `mvp`, `worst`, and `defender` values.
- Firestore writes are not wrapped in a transaction across a match document and athlete documents. Preserve ordering/compensation assumptions and report partial-failure behavior when touching these flows.

## Confirmed Reset Consistency Risks

- `resetMatchMetrics` decrements selected defender aggregates, but the `reset-match` document write does not clear `defenderByName`. A subsequent GET can therefore show stale defender selection while the aggregate has already been decremented.
- `add-assist` changes assist maps and the athlete aggregate without adding a goal event. `resetMatchMetrics` derives assist decrements from goal events only; reset then clears the match assist map, so standalone assists can remain in athlete totals.
- Roster synchronization and metric updates involve several Firestore operations separate from the match document write. A failure between writes can leave record and aggregate state inconsistent.

These are source-confirmed inconsistencies, not theoretical possibilities. A fix should define authoritative data and reconciliation semantics before changing the reset sequence. Add focused tests for reset with each award, event-backed assists, standalone assists, goals/own goals, and failures between document writes.

## Focused Verification

- Exercise dates with an empty, one-player, duplicate-name, and changed roster; verify games deltas and group separation.
- Start two matches in the same group and one in each group; verify the single-active-match rule applies only within a collection.
- Check invalid team overlap, goal/own-goal scoring, same-team assists, undo of the latest event, timer pause/resume, and finalization status transitions.
- Reset matches containing goals, event-backed assists, standalone assists, MVP, worst, and defender selections; reload from the API and compare match maps to athlete aggregates.
- Test every mutation both without a token and with valid auth until backend authorization is made consistent. UI button visibility is not a security test.
- With no automated test command currently configured, record any manual checks and their exact environment; never claim unrun checks passed.