# Roadmap

## Test suites

GitHub Actions no longer runs tests in this fork. These failures are still open and need local fixes.

### Browser tests

Recorded from the `check-test` run for commit `8f9c5aabfe` (run 46221024834). The ticked ones were reproduced
locally on Windows, fixed, and pass there. The unticked ones did not reproduce on Windows, and nothing runs them on
Linux now.

- [x] `packages/app/component-tests/browser-pane-restore.spec.ts`: runs no shortcut from a page prompt, even after a click on its dimmed page; the permission bar and a drawer keep theirs
- [x] `packages/app/component-tests/composer.spec.ts`: raises the docked composer only in dark mode (dark)
- [x] `packages/app/component-tests/composer.spec.ts`: raises the docked composer only in dark mode (light)
- [x] `packages/app/component-tests/input-surfaces.spec.ts`: text-input supports its surfaces with inset feedback and stable geometry
- [x] `packages/app/component-tests/session-question-dock.spec.ts`: with the new question UI experiment enabled › switches questions, folds and submits on the same frame with the dock's motion off
- [x] `packages/app/component-tests/timeline-detail.spec.ts`: only highlights the eye when hovering the icon, not its activity label
- [ ] `packages/app/e2e/regression/mobile-timeline-scroll.spec.ts`: iPhone 13 › returns Home after streaming replaces the touch target (touchEnd) (passed locally on Windows even before the fix; not checked on Linux)
- [x] `packages/app/e2e/regression/new-session.spec.ts`: keeps the user message grey for a managed worktree
- [x] `packages/app/e2e/regression/new-session.spec.ts`: keeps the user message grey for the main root written with Windows case and separators
- [x] `packages/app/e2e/regression/new-session.spec.ts`: the dark new session panel exposes no lighter background at its rounded corners
- [ ] `packages/app/e2e/regression/new-session.spec.ts`: the location path keeps its start and final two segments on POSIX (passed locally on Windows even before the fix; not checked on Linux)
- [x] `packages/app/e2e/regression/review.spec.ts`: artifact actions copy and download content, switch source, and follow the selected file's capabilities
- [x] `packages/app/e2e/regression/session-header.spec.ts`: location › collapses the worktree name, then the project, then the usage details, and only then truncates the title
- [x] `packages/app/e2e/regression/session-header.spec.ts`: session header groups controls and exposes session details in ltr
- [x] `packages/app/e2e/regression/session-header.spec.ts`: session header groups controls and exposes session details in rtl
- [x] `packages/app/e2e/regression/session-queue.spec.ts`: keeps finished tools above a pending steer follow-up
- [x] `packages/app/e2e/regression/settings.spec.ts`: settings has its own route and returns through app history
- [x] `packages/app/e2e/regression/settings.spec.ts`: settings lines its sidebar and content up with Home's columns
- [x] `packages/app/e2e/regression/settings.spec.ts`: single extension rows stay aligned when switching tabs
- [ ] `packages/app/e2e/regression/side-panels.spec.ts`: closing the last New tab closes the side region, and only a New tab lists the launchers (passed locally on Windows even before the fix; not checked on Linux)
- [ ] `packages/app/e2e/regression/tabs.spec.ts`: mobile drawer (vertical) › mobile drawer exposes close controls and navigates between tabs (vertical) (passed locally on Windows even before the fix; not checked on Linux)
- [ ] `packages/app/e2e/regression/tabs.spec.ts`: recently closed shows ten sessions and searches older closures in close order (passed locally on Windows even before the fix; not checked on Linux)
- [ ] `packages/app/e2e/regression/tabs.spec.ts`: the Windows titlebar menu keeps a submenu open while the pointer crosses other parent items to reach it (passed locally on Windows even before the fix; not checked on Linux)
- [ ] `packages/app/e2e/regression/timeline-history.spec.ts`: timeline history › pages the timeline from the composer, resuming follow at the end and loading history at the top (passed locally on Windows even before the fix; not checked on Linux)
- [x] `packages/app/e2e/regression/timeline-stream.spec.ts`: background work › keeps Working and the shortcut for a grouped running shell
- [x] `packages/app/e2e/regression/timeline-stream.spec.ts`: highlights the exact duplicate passage whenever its quote comment is open
- [x] `packages/app/e2e/regression/timeline-stream.spec.ts`: quotes table rows and diff lines selected across a diff viewer
- [x] `packages/session-ui/component-tests/file-viewer.spec.ts`: comments on the lines a selection covers, not the next one it ends at
- [x] `packages/session-ui/component-tests/file-viewer.spec.ts`: selects text when dragging over the code and lines when dragging over the line numbers
- [x] `packages/session-ui/component-tests/session-lifecycle.spec.ts`: transitions a streaming shell from writing through command execution
- [x] `packages/session-ui/component-tests/session-message-projection.spec.ts`: marks pending metadata without badging delivered, starting, or queued prompts

### Unit tests

- [x] Config normalization dropped `bypass_permissions`.
- [ ] `packages/core` ripgrep and search tool tests need `rg` on `PATH`. Without it they try to download ripgrep, which
      the test network guard blocks.
