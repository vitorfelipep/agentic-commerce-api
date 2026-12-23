# Engineering guidelines

## Scope and design

- Read the requirements and relevant ADRs before changing behavior. Treat proposed decisions as pending review. Record a new ADR for changes to boundaries, dependencies or trust assumptions.
- Use the language of each bounded context. Define invariants in aggregates and represent money as an exact amount plus currency. Avoid shared persistence entities.
- Keep dependencies pointing inward. Domain code has no Spring, ORM, HTTP or model imports. Application use cases own ports and transaction boundaries. Adapters translate external types and errors.
- Access another context through its published use cases. Keep SQL and migrations with the owning module. Document backward compatibility and recovery for schema changes.

## Test-driven delivery

- Reference a requirement ID. Write a failing behavior test, implement the smallest change that passes, then refactor. Add a reproducer before fixing a bug.
- Unit-test domain rules with fixed clocks. Test PostgreSQL adapters with Testcontainers, HTTP boundaries with contract tests and agent policies with deterministic model doubles.
- Once available, run ./gradlew check at the JVM build root and go test ./... in each Go module. Report skipped checks and reasons. Phase 01 has documentation only.

## Security

- Use invented fixtures and prompts only. Never copy production data or private company artifacts, even after redaction.
- Keep credentials in runtime secret storage. Inspect the staged diff and run a secret scanner before publication. Stop on suspected exposure, notify the owner and rotate exposed keys.
- Treat model output and retrieved text as untrusted. Validate tool inputs, enforce identity and resource ownership in application code, and bound latency, call count and result size.
- Never log tokens, full prompts or personal data. Use correlation IDs and sanitized outcomes. Keep live provider tests opt-in.

## Review

Keep changes small. Include intent, requirement IDs, test evidence, security impact and rollback steps in each pull request. Review dependency direction, failure paths, retries, concurrency and data exposure. Resolve blocking findings before merge. Ask for review before introducing a service or publishing a release.
