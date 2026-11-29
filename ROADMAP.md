# Roadmap

## Test suites

GitHub Actions no longer runs tests in this fork. These failures are still open and need local fixes.

### Browser tests

Recorded from the `check-test` run for commit `8f9c5aabfe` (run 46221024834). Many assert upstream colors, fonts
or sizes that the Material redesign changed; each one still needs to be checked to tell an outdated assertion from a
regression. The Windows `app-2` shard also hit its 15 minute limit, so this list may be incomplete.

- [ ] `packages/app/component-tests/browser-pane-restore.spec.ts`: runs no shortcut from a page prompt, even after a click on its dimmed page; the permission bar and a drawer keep theirs
- [ ] `packages/app/component-tests/composer.spec.ts`: raises the docked composer only in dark mode (dark)
- [ ] `packages/app/component-tests/composer.spec.ts`: raises the docked composer only in dark mode (light)
- [ ] `packages/app/component-tests/input-surfaces.spec.ts`: text-input supports its surfaces with inset feedback and stable geometry
- [ ] `packages/app/component-tests/session-question-dock.spec.ts`: with the new question UI experiment enabled › switches questions, folds and submits on the same frame with the dock's motion off
- [ ] `packages/app/component-tests/timeline-detail.spec.ts`: only highlights the eye when hovering the icon, not its activity label
- [ ] `packages/app/e2e/regression/mobile-timeline-scroll.spec.ts`: iPhone 13 › returns Home after streaming replaces the touch target (touchEnd)
- [ ] `packages/app/e2e/regression/new-session.spec.ts`: keeps the user message grey for a managed worktree
- [ ] `packages/app/e2e/regression/new-session.spec.ts`: keeps the user message grey for the main root written with Windows case and separators
- [ ] `packages/app/e2e/regression/new-session.spec.ts`: the dark new session panel exposes no lighter background at its rounded corners
- [ ] `packages/app/e2e/regression/new-session.spec.ts`: the location path keeps its start and final two segments on POSIX
- [ ] `packages/app/e2e/regression/review.spec.ts`: artifact actions copy and download content, switch source, and follow the selected file's capabilities
- [ ] `packages/app/e2e/regression/session-header.spec.ts`: location › collapses the worktree name, then the project, then the usage details, and only then truncates the title
- [ ] `packages/app/e2e/regression/session-header.spec.ts`: session header groups controls and exposes session details in ltr
- [ ] `packages/app/e2e/regression/session-header.spec.ts`: session header groups controls and exposes session details in rtl
- [ ] `packages/app/e2e/regression/session-queue.spec.ts`: keeps finished tools above a pending steer follow-up
- [ ] `packages/app/e2e/regression/settings.spec.ts`: settings has its own route and returns through app history
- [ ] `packages/app/e2e/regression/settings.spec.ts`: settings lines its sidebar and content up with Home's columns
- [ ] `packages/app/e2e/regression/settings.spec.ts`: single extension rows stay aligned when switching tabs
- [ ] `packages/app/e2e/regression/side-panels.spec.ts`: closing the last New tab closes the side region, and only a New tab lists the launchers
- [ ] `packages/app/e2e/regression/tabs.spec.ts`: mobile drawer (vertical) › mobile drawer exposes close controls and navigates between tabs (vertical)
- [ ] `packages/app/e2e/regression/tabs.spec.ts`: recently closed shows ten sessions and searches older closures in close order
- [ ] `packages/app/e2e/regression/tabs.spec.ts`: the Windows titlebar menu keeps a submenu open while the pointer crosses other parent items to reach it
- [ ] `packages/app/e2e/regression/timeline-history.spec.ts`: timeline history › pages the timeline from the composer, resuming follow at the end and loading history at the top
- [ ] `packages/app/e2e/regression/timeline-stream.spec.ts`: background work › keeps Working and the shortcut for a grouped running shell
- [ ] `packages/app/e2e/regression/timeline-stream.spec.ts`: highlights the exact duplicate passage whenever its quote comment is open
- [ ] `packages/app/e2e/regression/timeline-stream.spec.ts`: quotes table rows and diff lines selected across a diff viewer
- [ ] `packages/session-ui/component-tests/file-viewer.spec.ts`: comments on the lines a selection covers, not the next one it ends at
- [ ] `packages/session-ui/component-tests/file-viewer.spec.ts`: selects text when dragging over the code and lines when dragging over the line numbers
- [ ] `packages/session-ui/component-tests/session-lifecycle.spec.ts`: transitions a streaming shell from writing through command execution
- [ ] `packages/session-ui/component-tests/session-message-projection.spec.ts`: marks pending metadata without badging delivered, starting, or queued prompts

### Unit tests

- [x] Config normalization dropped `bypass_permissions`.
- [ ] `packages/core` ripgrep and search tool tests need `rg` on `PATH`. Without it they try to download ripgrep, which
      the test network guard blocks.
