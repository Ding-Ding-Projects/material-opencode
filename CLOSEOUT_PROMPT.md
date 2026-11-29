# Closeout prompt

```text
Repository: Ding-Ding-Projects/material-opencode, default branch dev.
Objective: repair the red workflows (2026-11-28), then fix the open browser test failures (requested next).
State: the workflow fix (516df6e135) ran green on dev. The browser failure fixes are prepared on fix-browser-tests for
merge into dev. See HANDOFF.md.
Verified locally on Windows: all app and session UI component tests, the app browser suite, app unit tests and the full
lint and type check. Linux is not checked.
Open: seven browser tests that did not reproduce on Windows and the ripgrep dependent core tests (ROADMAP.md);
material.yml and check.yml still run checks.
Next: read the dev workflow runs, then work through ROADMAP.md.
```
