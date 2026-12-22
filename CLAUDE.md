# CLAUDE.md — pen-editor-desktop

Thin Electron shell for pen-editor. The editor is not here: each tab is a `WebContentsView` loading the deployed frontend (`https://app.sideform.pro/app`, override with `PEN_DESKTOP_URL`; `npm run dev` points it at Vite on :5173). The frontend serves the showcase at `/` and the editor at `/app`, so any URL override must include `/app` — it is used verbatim. The AI backend stays remote. Design spec: `docs/superpowers/specs/2026-07-18-electron-shell-design.md`; feature specs live next to it.

More detail, moved out of this file:
- `docs/agents/browser-internals.md` — built-in browser, fixtures, saved logins, isolated sessions, external apps, computer use: decisions, incidents, accepted limits.
- `docs/agents/sign-in-and-origin-migration.md` — the `app.sideform.pro` origin move, the one-time storage migration, `sideform://` sign-in and how to test it locally.
- `docs/canvas-link.md` — the panel <-> canvas tab protocol (a copy; the source is pen-editor `docs/canvas-link.md` and `src/lib/canvasLink/protocol.ts`).

## Commands and checks

`npm run lint` type-checks twice: `tsconfig.json` compiles only `src/`, and Playwright transpiles without type-checking, so `tsconfig.e2e.json` is the only thing that checks `e2e/` and the configs.

`npm run test:e2e:live` runs the shell against the deployed frontend and backend (`e2e/live-prod.spec.ts`). The stub suites are hermetic, so they cannot see the failure that actually breaks users: the shell is fine but the deployed bundle stopped holding up its end (no longer calls `registerMcpBridge`, a renamed palette id, a chat endpoint that 4xxs from the app's origin). pen-editor's cross-repo contract tests check its working tree, not what is serving. Run it after a frontend/backend deploy and before cutting a release. It needs network and spends real tokens on one chat turn. `PEN_LIVE_URL` points it at staging; `PEN_LIVE_BACKEND` also asserts which backend the bundle uses. Only the export half of the menu contract is exercised: `file-open` / `file-import-tokens` open a native dialog that would block the run.

## Packaging and releases

- `npm run dist` must run with a real `node_modules` directory, not a symlink. A symlinked `node_modules` with a stale hidden lockfile makes the electron-builder collector keep only direct dependencies; the build exits 0 and the app crashes at launch with `ERR_MODULE_NOT_FOUND`. Builds 0.9.6 and 0.9.7 shipped this way. `scripts/verify-packaged-deps.cjs` (afterPack) now fails such a build. To fix a worktree: `rm node_modules`, then `npm ci`. Do not run `npm ci` through the symlink: it follows the link and erases the target.
- `npm run dist` needs Xcode 26+ (electron-builder compiles `assets/app-icons/white.icon` with `actool`). Regenerate app icons with `node scripts/build-app-icons.mjs` on macOS with Xcode.
- Releases are release-please (`.github/workflows/release.yml`): Conventional Commits on `main` update a release PR (`feat:` -> minor while on 0.x, `fix:` -> patch); merging it bumps `package.json`, writes `CHANGELOG.md`, tags and makes the GitHub release. Do not run `npm version` by hand. The app build (`npm run dist`) stays manual.
- `playwright-core` is a runtime dependency (pinned) because the external-app adapter needs it as a peer and electron-builder drops dev deps.

## Code conventions

- Put decisions in pure, unit-tested modules with Electron injected; keep `window.ts` and `index.ts` as wiring. Modules meant for vitest (e.g. `mcp/service.ts`) stay free of `import ... from "electron"`, because under plain Node requiring `electron` returns a path string, not the API.
- The package compiles as CommonJS (sandboxed preloads cannot be ESM), so there is no `.js` import-extension rule here. ESM-only packages (`@sideform/browser-agent`) are loaded with `require()` (Electron 43 / Node 24), types via their `typesVersions`.
- `src/tabbar/renderer.ts` and the other tab-bar/page scripts must compile to plain scripts (no `exports`/`require` in the output) — they run as CSP'd `<script src>`. Shared helpers are separate plain scripts loaded first.
- A sandboxed preload cannot import another preload, so the panel's `browser` bridge is a copy of the tab one; tests pin both to the same command set.
- IPC channel names stay string literals in `src/`: `test/ipcContract.test.ts` scans for them and pins every channel and its direction (the test is the channel table). Electron matches channel strings at runtime, so a one-sided rename fails silently; a new channel fails the test until it is listed there. Every `ipcMain.on` needs a matching `removeListener`, or each window close/reopen leaks a listener.
- App-lifetime services (MCP service, credential store, history, browser settings, canvas/chat IPC handlers) are created once per process in `index.ts`, never per window: on macOS closing the last window does not quit the app, so window-scoped state would die and never come back. Process-level `ipcMain.handle`s are removed on `will-quit`, not in a window's `closed` handler.
- Main is the trust boundary. Preloads may expose an API on every tab; main checks the sender (webContents id, and the sender frame's URL where it matters) on every handler.
- Committed navigation means `did-frame-navigate` / `did-navigate` with `isMainFrame`, never `did-start-navigation`: that one also fires for denied navigations, 204s and downloads. Orphan cleanup (fixtures, journals, sessions, auth listeners) depends on this.
- The window never changes the app/OS appearance: it is app-wide and would flip `prefers-color-scheme` for browser tabs, isolated sessions and QA runs. Theme is painted with a tint view over the vibrancy instead.
- Tooltips and popup menus are native. An HTML popup inside the tab bar view would be clipped to the view's height; the omnibox popup is its own `WebContentsView` for the same reason.

## Cross-repo contracts

- **Menu command ids.** Native menu items send pen-editor command-palette ids over `menu:command`; the editor dispatches them via `getCommands()`. Currently forwarded: `file-open`, `file-export-pen`, `file-export-json`, `file-export-tokens`, `file-import-tokens`. Adding a menu item = pick an existing `PaletteCommand.id` in `pen-editor/src/lib/commands/` (or add it there first). The contract is enforced from pen-editor: `src/lib/__tests__/desktopMenuContract.test.ts` imports this repo's `src/main/menu.ts` (loadable without `npm ci`; the electron import is type-only), clicks every item and checks the forwarded ids. pen-editor's `contract` CI job checks out this repo's `main` at run time, so a wrong id is caught there, not here. Adding or renaming a forwarded id touches four places: `menu.ts`, that test's pinned list, this file, and pen-editor's `AGENTS.md`. Local actions (Close Window, Sign In…, Passwords…, History…, Reveal, toggle panel) forward no id, but the contract test's recording actions need an entry for each one it clicks.
- **Icons.** Every desktop icon is a copy of pen-editor's icon set (`pen-editor/src/components/icons/`); the one source is `src/tabbar/glyphs.ts`. Never hand-draw a glyph or add a path: copy the pen icon's markup, or pen-editor's `desktopIconsContract.test.tsx` fails. The agent cursor arrow is an illustration and stays hand-drawn.
- **Tokens.** Control radii, hover, focus ring and icon colours in `src/tabbar/tokens.css` mirror the frontend; pen-editor's `desktopTokensContract.test.ts` pins them. Island colours are duplicated in `windowTheme.ts` and `tokens.css` and pinned equal by `test/windowTheme.test.ts`.
- **MCP tool manifest.** Do not edit `src/main/mcp/toolManifest.json`: it is generated by `npx tsx scripts/gen-tool-manifest.ts` from the `TOOLS` / `TOOL_META` tables (annotations mirror the backend's `src/mcp/toolAnnotations.ts`; `destructiveHint` must match) and from `@sideform/browser-agent`'s browse tool definitions. The script greps the sibling backend for drift (`PEN_BACKEND_DIR` points it at a worktree).
- **`@sideform/browser-agent`** (`github:dan-rozhkov/browser-agent#<tag>`) owns `BrowserController`, page scripts and the browse tools; change them there and bump the tag. Its design notes: `browser-agent/docs/controller-notes.md`. Renovate opens bump PRs for this package only: patch bumps automerge on green CI; minor bumps are breaking in 0.x and need a human.
- **Pages the frontend must provide.** The editor page must define `window.penCanvasFlush(): Promise<void>` and the agent panel `window.penChatsFlush()`: main calls them before closing a tab/window and on quit, because in real Electron a page's own `pagehide`/`unload` save did not get through before `view.destroy()`. The frontend router may drop `?chat=off` on reload, so editor tabs also get `penDesktop.agentLayout = true` from the preload. `SETTINGS_SECTIONS` mirrors pen-editor `src/lib/openSettings.ts`. The origin migration opens IndexedDB exactly like the frontend's `indexedDbStore.ts`; keep both in step.
- **Saved logins merge order** (split across repos): backend tool, then frontend handler, then this repo.

## Security boundaries

- Browser tabs use their own partition `persist:penbrowser` and have **no preload**. That partition is the whole boundary: the editor's cookies are never in it, and only what the user logged into there is reachable by the agent. Permissions are denied by default on it (Electron grants permission requests by default otherwise). Never give a browser tab a preload or MCP registration.
- Doc, workflow, Settings and trace tabs use the default session, like editor tabs and the agent panel, because documents and workflows live in the frontend's localStorage and the panel's tools write them. Never give them their own partition.
- The agent panel is not a tab and gets no MCP access. It may drive the browser (`browser:command`, owner-checked).
- Browser control over MCP (`browse_*` tools) is off by default (`mcpBrowser` setting): any local MCP client could otherwise drive the user's logged-in browser. `browse_fill_login`, file upload, fixtures, journals and isolated sessions are deliberately not exposed over MCP.
- Only the MCP status string reaches anything rendered — never the token or port. A packaged app has no terminal, so the File menu "MCP: …" items are the only diagnostics.
- Saved-login rules (breaking one is a bug even when the feature works): a password is plaintext only in the main process and inside the `text` of one `perform` call — never in a tool result, error, log, IPC reply, title, dialog or analytics event; `passwords:list` never returns a password; fill only into a page whose normalized origin equals the entry's, top frame only; a page cannot trigger the save flow or read the store (the one narrow exception is the frontend's own `/doc` page: list without secrets, add only after a native confirm); `fillLogin` returns fixed error strings, never controller text.
- Checkpoints hold secrets (cookies, storage): return them only to the calling editor tab or panel; main never stores or logs them.
- Never log a real sign-in token.
- External apps: the model's text is only ever an `.app` path. Never pass model text as args, env or `userDataDir`.
- The ad blocker registers `session.webRequest.onBeforeRequest` only. Never call the library's `enableBlockingInSession`: it injects a preload and IPC handlers into pages.

## Electron 43 behaviours verified the hard way

- `Emulation.*` CDP commands sent to a browser tab before its first committed document crash the main process (SIGSEGV). Everything that can emulate goes through the commit gate (`src/main/commitGate.ts`). Regression: `e2e/browser-emulate-first-command.spec.ts`.
- CDP commands on a tab that has not navigated yet are answered only after its first commit, so never `await` them before `loadURL()` (deadlock).
- `webContents.executeJavaScript` waits until the page stops loading (electron/electron#5183). That is why `open` returns at DOM-ready with `loaded: false` on heavy pages, and why every per-frame script has its own short timeout.
- A `WebContentsView` with `setVisible(false)` gets `visibilityState = "hidden"`: no `requestAnimationFrame`, 1/s timers, empty `capturePage`. Agent-driven background tabs are therefore kept visible underneath the active tab ("awake"). A minimized window cannot be fixed.
- A parent View's border radius does not clip child `WebContentsView`s; each view gets `setBorderRadius` itself.
- `screencapture -l` does not include the blurred wallpaper, so vibrancy needs a real-screen check.
- The safeStorage Keychain item name is fixed at `ready` from a `setName` called before ready. Never call `app.setName` with a different value before ready on an existing install, or saved logins become undecryptable. The app was renamed "Pineapple Editor" -> "Sideform Desktop" (2026-10-18); `appId` `com.peneditor.desktop`, the `PEN_DESKTOP_*` env vars and `~/.pen-editor` stay, and `resolveStorageIdentity` keeps the legacy userData dir and Keychain name for existing installs. `UPGRADE_ERROR_MESSAGE` (`mcp/dispatcher.ts`) is a contract string and keeps the "Pen Editor" wording.
- DevTools opened from the Browser tools menu coexist with the automation debugger.

## e2e rules

- Do not run main-process code (`app.evaluate`) while main may be creating views. The inspector runs an evaluate as a V8 interrupt inside synchronous main code; landing inside `new WebContentsView` kills Electron 43 with SIGSEGV, and Playwright only reports "Target page, context or browser has been closed". This was the "random launch failure" CI flake (2026-10-20). After `electron.launch` call `waitForShellViews(app)` (`e2e/launch.ts`) before any `app.evaluate`; drive the UI from the renderer where possible and wait for the new page's "window" event; `reportCrashes(app)` prints crashes.
- The window starts with zero tabs: specs that need an editor page use `launchShell`.
- Reproduce Linux-only issues in `mcr.microsoft.com/playwright:v1.64.1-noble` with `xvfb-run -a`, three containers at once (the load makes timing flakes show up). On Linux a never-shown view may not paint, so e2e accepts either a JPEG or the exact empty-image error for isolated-session screenshots; macOS must capture.
- `e2e/userDataIsolation.ts` gives every Playwright run a fresh `PEN_DESKTOP_USER_DATA_DIR` and sets `PEN_DESKTOP_NO_ADBLOCK=1`, so e2e never touches a developer's settings or fetches filter lists.
- An unpackaged run does not register the `sideform://` scheme unless `PEN_DESKTOP_REGISTER_PROTOCOL=1`; with it, it steals the scheme from the installed app.

## Data on disk

- Documents, workflows, canvases and chats are mirrored to `userData`; while `PEN_DESKTOP_URL` is set they go to `-dev` directories so a dev frontend never sees production data. They are user data and are never pruned. Deletions leave tombstones (`.deleted.json`) that are never aged out: they are the only guard against a page copy that never heard about the deletion re-uploading it.
- Newer `rev` wins on every store; a stale save writes nothing and answers `stale: true`.
- Browser history, saved logins, favicons, browser settings and the ad-block engine cache live in `userData` and are shared by dev and prod, like the browser partition.

## Known limits

- MCP browse commands share the shared browser's controller, current tab, snapshot ids and run boundary with the in-app agent; running both at once interferes.
- After quit the Dock and Finder show the bundle icon (white); a custom app icon applies only while the app runs.
