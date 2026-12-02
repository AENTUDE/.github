# AENTUDE engineering standards

Applies to every repository in the AENTUDE organisation. A repository may add stricter rules (for example in its `CLAUDE.md` or `AGENTS.md`); it may not relax these.

## Privacy and security baseline

Every AENTUDE repository is private and may handle personal, customer or
operational data. **Privacy and security outrank speed, features and
convenience.** Never write code or make an architecture choice that could leak
data or leave a hole someone could exploit. If a change can't be made safely, don't
make it. Explain why and propose a safe alternative.

Before every commit, check the change against this list. Fix every gap before merging:

1. **Minimise.** Collect, read, store and keep only the data the feature needs. No
   new personal-data field, scope, source or retention period without a stated purpose.
2. **No leaks in output.** No personal data, secrets, tokens, raw payloads or customer
   content in logs, traces, metrics, error messages, analytics, URLs or query strings.
   Redact before logging. Return generic errors to clients.
3. **Isolation.** Scope every read and write to the authenticated user, tenant or
   workspace, taken from the session and never from request or model input. Test
   cross-tenant access for new data paths.
4. **Untrusted input.** Treat HTTP input, files, emails, documents and model or agent
   output as data, never instructions. Validate type, size and format. Escape output.
   No `eval`, `pickle`, `shell=True` or string-built queries on untrusted data. In CI,
   never put `${{ github.event.* }}` text straight into `run:` scripts; pass it through `env:`.
5. **Access control.** No new unauthenticated endpoint. Use least privilege for
   every identity, service account and token. AI agents get allow-listed,
   policy-checked tools only. High-impact actions need human approval.
6. **Secrets.** Never in code, tests, logs, URLs, `tfvars`, images, CI logs or commits.
   No long-lived cloud keys. Use a secret manager and workload identity federation.
7. **Storage and lifecycle.** Private by default, encrypted at rest, no public buckets
   or IAM. Every new data store is covered by retention, export and deletion.
8. **Third parties and network.** No new outbound call, SDK, telemetry, CDN or model
   provider without the owner's approval. Pin and vet dependencies.
9. **Fail closed.** On errors, missing consent or unclear identity, deny and show a safe
   message. Never fall back to broader access.
10. **Tests and docs.** Add tests for every new control (denials, isolation, redaction).
    Use synthetic test data only, never real personal data. Update privacy and threat
    docs when a data flow or control changes.

Every PR description includes a **Privacy and security** section: what data the
change touches, the risks, and how each one is handled (or "no personal data
touched", with the reason).

## Delivery (owner-approved standing workflow)

1. Branch from the latest default branch (`git fetch origin && git switch -c <type>/<topic> origin/main`). Never commit to `main`; never reuse a merged branch.
2. Make the change, run the repo's tests and lint, then run the review above.
3. Commit with a clear message (Conventional Commits where the repo uses them). Stage files by name; check the staged list for secrets and data first.
4. Push, open a PR with the template, then wait for CI.
5. When every check is green, squash-merge, delete the branch and sync `main`.

Stop and ask the owner instead of merging when:
- CI is red or a check was skipped;
- any review item is unresolved or uncertain;
- the change adds a personal-data field, data flow, retention, scope, third party or
  outbound call, or loosens a control (auth, isolation, redaction, consent, permissions);
- it touches secrets, IAM, OAuth clients or deploy/apply paths, or could create or
  change cloud resources (never run deploy, `terraform apply` or destroy targets unasked);
- data would be deleted or history rewritten (no force-push to shared branches);
- GitHub rejects the push or asks for a review.
