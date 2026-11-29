# Quarantined browser tests

Beta pull request and push runs skip tests tagged `@quarantine` (`--grep-invert @quarantine`), so a test that fails in every run stops slowing every leg with retries. `dev` runs are unchanged.

This fork does not run browser tests in GitHub Actions. To run only the quarantined tests locally, use `bun --cwd packages/app test:e2e --grep @quarantine --pass-with-no-tests`.

**Rule:** fix a quarantined test or delete it within 14 days of quarantine. When a fix lands, remove the tag and its row in the same pull request. Never quarantine a test that fails because of your own change; fix the test or the change.

No tests are quarantined. When you quarantine one, list it below with its failure signature, the date it was first seen red, and its owner.

| Test | Failure signature | First red | Owner |
| ---- | ----------------- | --------- | ----- |
