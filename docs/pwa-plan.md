# Claude Monitor Desktop Design

Status: Product decisions agreed. The implementation sequence below awaits final confirmation. No application code has changed.

## Agreed scope

- Build a personal desktop usage monitor first. Public release is a later task.
- Use Safari Add to Dock with `claude.ai` as the underlying website.
- A Safari Web Extension supplies the monitor dashboard in a separate app window. See [ADR 0002](adr/0002-claude-dock-app.md).
- Reuse the existing design in a larger, resizable window.
- Support one Claude Pro account.
- Show usage, remaining allowance, and reset times.
- Refresh when the app opens and through a manual refresh control. Show the last successful update time.
- Show the dashboard only in the dedicated Claude Monitor app. Keep normal Claude browsing unchanged.
- When the session expires, show Claude's normal sign-in screen and return to the dashboard after login.
- Use no backend anywhere, including private servers, managed backends, and serverless proxies. See [ADR 0001](adr/0001-no-backend.md).

## Deferred work

- iPhone support follows the desktop version. Its earlier requirement for fresh readings without the desktop remains a later feasibility question.
- Background refresh and alerts while the monitor app is closed.
- Public distribution.

## Evidence and limits

The existing `fetchClaudeJson()` in `extension/background.js` uses `credentials: 'include'`. The current extension manifest grants access to Claude endpoints through host permissions.

[Apple documents](https://support.apple.com/en-us/104996) that Safari Dock apps run independently of Safari and support Safari Web Extensions. These platform capabilities do not prove that this extension works inside a Claude Dock app.

The current extension already adds isolated UI to Claude pages. Its popup also depends on extension messaging and storage. Reusing the source requires adaptation to the Safari content-script context.

Authenticated usage retrieval, dashboard activation, login recovery, and local storage inside the Dock app are unverified. No live authenticated request or packaged Safari test has run.

## Local build prerequisite

The selected developer tools contain Command Line Tools, but `xcrun --find safari-web-extension-converter` did not locate the converter. Xcode was not found in the standard application locations. A custom Xcode location has not been ruled out.

Locate or install the required Xcode tooling before the local Safari conversion and build.

## Proposed implementation sequence

1. Establish the local Safari build tooling.
2. Package the smallest Safari extension needed to read one usage response inside the Claude Dock app.
3. Prove the app can authenticate and retrieve a reading with the main Safari window closed.
4. Prove dashboard activation is limited to the dedicated monitor app, including after login.
5. Adapt the existing dashboard to a larger, resizable view and connect refresh and update-time controls.
6. Check the agreed behavior before expanding the app or preparing public distribution.

If a feasibility check fails, report the evidence and revisit the approach. Do not introduce a backend as a workaround.

## Completion checks

- Opening the dedicated Dock app shows the monitor dashboard after successful authentication.
- Normal Claude tabs and other Claude web apps retain their normal interface.
- Opening the monitor and selecting manual refresh retrieve current usage and update the displayed timestamp.
- Expired authentication shows the normal Claude sign-in flow and returns to the monitor after login.
- Closing Safari's main window does not prevent the Dock app from retrieving usage.
- The dashboard remains usable when the window is resized.
- Usage retrieval does not depend on an application backend.

Implementation details, including the activation marker and Safari packaging configuration, must follow the feasibility evidence. A URL marker alone does not prove that a page is inside the dedicated app.
