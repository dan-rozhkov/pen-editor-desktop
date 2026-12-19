# Built-in browser and agent control: decisions, incidents, limits

Moved out of `CLAUDE.md`. Only what the code does not say by itself: why things are the way they are, bugs that shaped them, and accepted limits. For how the code works, read it; for the original designs, see `docs/superpowers/specs/`.

## Which tab the agent drives

- `TabManager.agentBrowserTabId` pins the browser tab the agent is driving. A popup opened from the tab the agent is driving moves the pin to the new tab (fixes upstream jev-ultrafast #61, "the agent sticks to the old tab"). A popup from any other browser tab does not: otherwise a tab the user has open on the side could steal the agent.
- A user click on a browser tab in the strip moves the pin to it: the agent follows the user's focus. Before that, the next command silently acted on the tab the user had left. Automatic activations (new tab, active tab closed, popup) deliberately do not move it; only the public `activate()` does.
- In isolated sessions, a user click does not move the session's pin; only shared tabs follow the user's focus.
- The address row always drives the tab it shows (`activeBrowserHandle()`), never the agent's pinned (possibly hidden) tab.
- MCP's active tab: activating a browser tab must not point the MCP dispatcher at a browser webContents (it never registered), or every untargeted `tools/call` fails with "No editor tab is open" while an editor tab is still open. It keeps pointing at the last active editor tab. Closing the active editor tab next to a browser tab once left it pointing at the closed tab; `closeTab()` now repoints it before the view is destroyed.

## Address bar focus

- A fresh, empty browser tab focuses the address bar, like every browser. Both halves are needed: main focuses the tab bar's `webContents` (OS-level), and the renderer focuses `#url-input`. It fires only when the active tab id changed, so frequent non-activation pushes never steal focus.
- Only an actual `input` event (not mere focus) suppresses syncing the URL into the field. With focus alone, an agent `browse_open` on an auto-focused blank tab left the bar wedged on `""` forever.

## Dialogs and trusted input

- `press` and `hover` use CDP `Input.*` because those are trusted events: page-script `dispatchEvent` is ignored by apps that check `event.isTrusted` and never triggers `:hover`.
- JS dialogs are auto-answered only while an agent command is in flight in that tab's scope (`alert`/`beforeunload` accept, `confirm`/`prompt` dismiss — never agree to something on the user's behalf). Before this, every dialog the user triggered by hand was silently answered. The pre-command dialog sweep touches only the agent's current tab: auto-accepting a "Leave site?" in a tab the user browses would lose their input.
- A command that times out keeps running (a promise cannot be cancelled). The controller marks it overrun and the next command waits up to 10 s, otherwise a late click lands inside the next command's before/after captures.
- If the debugger cannot attach (usually real DevTools already attached), that tab loses `press`/`hover`, dialog handling, request mocks and login capture; nothing else breaks.
- Unit tests cannot prove a click is really trusted, that a synthetic click never fires `pointerdown`, or that `Input.insertText` fires a real `beforeinput`. Those are e2e-only (`e2e/browser-tab.spec.ts`).

## Commit gate (`src/main/commitGate.ts`)

`Emulation.*` before the first commit crashes Electron 43. Rules, each learned from a race:
- `ensure()` only waits for a navigation event, never a CDP reply (deadlock). It never loads anything: loading on demand cancelled a navigation its caller had just started.
- The hidden `about:blank` placeholder is loaded ~100 ms after tab creation and only if no navigation has started (an immediate load raced `open`'s `loadURL`), and by the gate after an aborted first navigation (204/download), at most 3 times.
- A commit is `did-navigate` or `dom-ready` (a refused connection commits an error page with no `did-navigate`).
- Not gated on purpose: `Page.enable`/`Network.enable` at attach, the fire-and-forget `Fetch.enable` of a new tab (a popup's first request must still be mocked), the dialog handler and login capture (gating could deadlock).
- The placeholder is masked by an exact flag, not a URL compare, so an `about:blank` opened on purpose is reported.

## Fixtures and request mocks

- Mocks use CDP `Fetch` per browser tab, never `session.webRequest` (profile-wide).
- Limits: mocks apply to every tab of the shared browser, including tabs the user browses by hand. Out-of-process iframes and service workers are not intercepted (unlike the cloud browser's Playwright routes).
- `fresh` clears cookies and site data only for the fixture's own origins; other sites' logins survive. Parent-domain cookies are kept. Cookies ignore ports, so `http://localhost:3000` clears cookies shared by every localhost port. Never call `clearStorageData` / `clearCache` without an origin on the shared partition.
- The renderer's `finally` never runs when the editor tab driving the agent reloads, crashes or closes, so main releases that tab's fixture, journals and sessions itself on `render-process-gone`, committed main-frame navigation, and destroy. The panel gets the same treatment, and every registered canvas tab is told `panel-gone`.
- While a fixture is applied the ad blocker passes every request (a filter list could cancel a mocked URL before CDP sees it), but for at most 15 minutes since apply, so a never-released fixture cannot switch blocking off for the session. Isolated `qa-*` sessions are never filtered (a QA run must see the page as the site serves it).
- A blocked request (`ERR_BLOCKED_BY_CLIENT`) is not counted as a failed request in QA diagnostics.

## Checkpoint journal

The controller (and its journal) is shared by all editor tabs of a window, so ownership is tracked per token. A page-changing command from a tab that does not own the running journal stops that journal: the owner then gets no checkpoint rather than one with another tab's steps. A mapping older than 20 minutes may be taken over, to free a lock left by a missed stop.

## Saved logins

- Login capture runs in an isolated world with an explicit-context `Runtime.addBinding`, never `Runtime.enable` (a known automation fingerprint). Verified on Electron 43: a binding added by name plus `addScriptToEvaluateOnNewDocument` does not work without `Runtime.enable`, an explicit-context one does.
- The login binding is consumed first in the debugger message handler, before the CDP event fan-out, so the password payload reaches nothing else (`test/loginBindingRouting.test.ts`).
- The save prompt waits for a navigation within 5 s and then checks that no password field is still visible, because a wrong password also "submits" and reloads the login page.
- Never capture a form with two or more password fields (change-password / sign-up).
- `fillLogin` accepted risks: a wrong password can be submitted twice per call (one retry when the page showed no reaction); an XHR answer that changes nothing visible can cause a second submit; an error the snapshot cannot see (shadow DOM, off-viewport, past 6000 chars) is not detected. A cross-origin navigation that lands during the cursor animation of one `perform` cannot be fully prevented from this layer; closing it needs a check inside the controller.
- The returned `url` has the saved username (and an email's local part) redacted from path and host; common names are over-redacted on purpose.
- An unreadable or invalid credentials file is set aside as `.bad-<timestamp>` before the first write, never overwritten.
- In isolated sessions `fillLogin` works (parallel runs can use different saved accounts of one site), but capture and the favicon cache are not installed there.

## History

Pages the agent opens are not recorded: nothing is recorded while an agent command is in flight in the shared scope, so a navigation the user makes in that window is lost too. Isolated session tabs, non-http(s) URLs, URLs with credentials and URLs over 2048 chars are never recorded. `flushSync()` on `will-quit` is what guarantees the last visit survives a quit.

## Ad blocking

- The filter lists download through Electron's `net.fetch` (system proxy/PAC, OS certificate store), not Node's `fetch`.
- Each engine build is cut off after 30 s, so a hung network cannot leave the manager loading forever. Only the first failure of a streak is logged.
- A main-frame document is never blocked, only subresources. There are no cosmetic filters (they would need a preload).

## Isolated sessions

- A lost session id never falls back to the shared browser: `isolated(undefined)` still sends the key and main rejects it.
- A closed id is never recreated (tombstones); run ids are unique per run.
- Six memory-only partitions `qa-0`..`qa-5`. A partition returns to the pool only after it is wiped and verified empty; a failed wipe, a leftover cookie or stuck commands quarantine the slot for the rest of the app run.
- Session tabs never become active and never take focus; the editor keeps focus. The user clicks one to watch.
- On Linux a never-shown view may not paint, so an isolated-session screenshot may fail with the empty-image error; this depends on the Chromium build/compositor (it flipped on CI on 2026-10-18 with no code change).

## External desktop apps (`open({ app })`)

- Path guards: the realpath ends in `.app`, is inside `/Applications` or `~/Applications` (symlinks out are refused), is an Electron app, and is not our own bundle. Password managers are refused; messengers, mail and crypto wallets (and unreadable bundle ids) are high risk and always ask. The lists are best effort.
- Once a key launched an app it stays bound until released; if the app quits, commands answer "no longer running" instead of falling through to the built-in browser. In the shared scope `open({ url })` without `app` means "back to the browser"; sessions keep the refusal so a subagent drifting to a URL cannot close the app mid-run.
- "Allow until Sideform quits" is remembered in memory per realpath and per owner, never persisted. High-risk apps never use it.
- When the user already has the app open, Sideform asks every time, quits it gracefully (never SIGKILL first), relaunches it with the user's real profile, and reopens it after release. The reopen waits until the original process is really gone. Never kill anything of the user's.
- On quit, `before-quit` uses `killAllSync()`: async `close()` is too late there because it unhooks the launcher's exit handler first. User-profile apps get a detached helper that quits and reopens them; temp-profile apps are killed and their profile removed.
- Known limits: if Sideform quits while a user-profile relaunch still waits for its first window, that instance keeps its debug port. An app that refuses to quit on release (save dialog) keeps its debug port until it quits.
- `askAppAccess` (Settings > Browser) is off by default. High-risk apps and the "restart with full access" confirm always ask; blocked apps stay blocked.

## macOS computer use (2026-11-01, headless by default)

- The native controller copies vercel-labs/agent-desktop. Actions on a ref are headless: no app activation, no real pointer move, and they fail closed — they never switch to physical input on their own.
- When an AX error does not prove that nothing ran, the helper stops the chain and reports `effect: "unverified"`, rather than trying another step that might act twice.
- Background key and type events are posted to the pid and are not verified; a Cocoa app with no key window can drop them.
- `act` `changed` also compares window text, so live text (a clock) can report a change without an effect.
- Physical input (`click`/`type` with `x`,`y`, and `hover`) is the explicit headed path.
- Cursor overlays get a colour slot each, and an "Agent N" label only when two or more are visible.
