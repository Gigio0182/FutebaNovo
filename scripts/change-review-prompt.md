# Reusable AI Change Review Prompt

Use this template for a bug fix or enhancement. Include the relevant topical manual(s) from this folder as context, then replace the bracketed fields.

```text
You are working in the Futeba project. Read scripts/README.md and the relevant manuals before changing code. Treat the current implementation as the source of truth when a manual and code differ; update the manual if behavior has materially changed.

Task type: [bug fix | enhancement]
Summary: [one sentence]
Affected group/page/API: [standard | Sunday | both; route or endpoint]
Current behavior: [what happens]
Expected behavior: [what should happen]
Reproduction or user flow: [numbered steps, sample date/data if safe]
Constraints: [compatibility, data migration, UX, deployment, scope]
Known evidence: [error, response, screenshot description, logs with secrets removed]

Before editing:
- Trace the UI caller through the request, API method/action, group/collection, persistence, caches, and derived metrics.
- Identify one falsifiable hypothesis and one focused check that could disconfirm it.
- Preserve standard/Sunday isolation and existing public contracts unless this task explicitly changes them.
- Review authorization on the server for every affected mutation; client checks are not security controls.
- Review HTML rendering for untrusted data, cache/service-worker behavior, offline queues/retries, and partial Firestore writes where relevant.
- Do not inspect, print, commit, or paste secrets or service-account contents.

Implementation:
- Make the smallest root-cause fix consistent with nearby code.
- Add or update focused tests when a test harness exists. If there is no suitable harness, state that and define precise manual checks; do not invent test commands.
- Update the relevant scripts/*.md manual when contracts, invariants, or operational behavior change.

Verification:
- Run the narrowest relevant test/type/lint/build command available and report its exact result.
- Verify both standard and Sunday variants when shared behavior or group selection is affected.
- For data changes, verify persisted records and derived athlete aggregates after reload; for auth/cache changes, verify unauthenticated and authenticated cases and browser cache behavior.
- Report changed files, behavior changed, checks run and not run, and remaining risks. Do not claim checks passed unless they were run.
```

## Intake Checklist

Before sending a task, provide a concrete reproduction, the expected behavior, the affected group and date/page/API, and any constraints. Remove passwords, tokens, Firebase JSON, private user data, and unredacted production logs. State whether scope is investigation only or implementation plus verification.

## Review Checklist

- The change fixes the controlling behavior, not just a visual symptom.
- API authorization is enforced server-side for every intended protected operation.
- Firestore data, in-memory cache, HTTP/service-worker cache, and local queue behavior are accounted for.
- Standard and Sunday data, pages, storage keys, and API query parameters stay correctly isolated.
- Untrusted names/data are rendered safely in text, attributes, and HTML templates.
- Match records and athlete aggregate metrics remain consistent, including retries and partial failures.
- Focused verification covers the changed branch and relevant regression boundary; unavailable test coverage is explicit.