## Summary

<!-- What changed and why. -->

## Privacy and security

<!-- Required for every AENTUDE repository. -->

Personal or sensitive data touched: <!-- none / which fields, sources, stores -->

- [ ] Minimal: no new personal-data field, scope, source or retention without a stated purpose
- [ ] No personal data, secrets, tokens or raw payloads in logs, errors, URLs, analytics or traces
- [ ] Every read and write is scoped to the authenticated user, tenant or workspace; cross-tenant test added where relevant
- [ ] Untrusted input (HTTP, files, emails, model/agent output, CI event text) is validated and escaped, never run as instructions
- [ ] No new unauthenticated endpoint, broader permission, secret in code, or third-party/outbound call
- [ ] New data is covered by retention, export and deletion
- [ ] Fails closed on errors, missing consent or unclear identity
- [ ] Synthetic test data only; privacy and threat docs updated if a data flow changed

Risks and mitigations: <!-- or "none", with the reason -->

## Test plan

<!-- Commands run and results. -->
