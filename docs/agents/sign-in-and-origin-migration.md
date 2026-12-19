# Origin move, storage migration and desktop sign-in

Moved out of `CLAUDE.md`. Design: `pen-editor-backend/docs/superpowers/specs/2026-10-20-desktop-sign-in-design.md`. Both changes landed on 2026-10-20.

## The origin moved

`DEFAULT_EDITOR_URL` is `https://app.sideform.pro/app` (it was `pen-editor.onrender.com`; the same Render static site, and the old host stays live). The frontend turns accounts on only when the page origin equals the backend's `APP_ORIGIN`, so the old origin kept the desktop anonymous. `LEGACY_EDITOR_ORIGIN` exists only for the migration below.

localStorage and IndexedDB are per origin, so the move would strand the user's data (`pen.docs.*`, `pen.userId`, share edit tokens, plugins, custom fonts). `.pen` documents are never stored in the browser and are unaffected.

## One-time storage migration

- `index.ts` awaits it once, after `ready` and before the main window exists. A simple await is deliberate: the import must land before the editor on the new origin mints its own `pen.userId`.
- It runs only when `PEN_DESKTOP_URL` is unset (an override may point at a dev origin that must never receive production data) and `origin-migration.json` is not done for that exact from -> to pair.
- While the hidden migration window is the only window, `window-all-closed` must be ignored (`migrationGuard.ts`); otherwise destroying it quits the app on Windows/Linux.
- The migration is network-free: while it runs, a temporary `https` protocol handler on the default session answers exactly the two `/__sideform_migrate__` URLs with a local page and passes everything else through. So the page really has the origin's storage, but nothing can redirect, go offline or hit a CDN. A wrong origin after a load is therefore a bug, recorded as a failure, never as "done with zero counts".
- Before the first load only service workers and Cache Storage of both origins are cleared: the editor once shipped a workbox PWA, and a legacy worker could answer the hidden window's navigation before the handler. localStorage and IndexedDB are never cleared, and old data is never deleted.
- Merge is fill-only, with two exceptions: `pen.userId` from the old origin overwrites a different one on the new origin (a value there can only come from a failed earlier migration, and the old id owns the user's server records), and `pen.docs.index` is merged by doc id. IndexedDB records are `add`ed, never `put`.
- Budget 5 s. A failure is retried on the next launch; the third failure is terminal and stops retrying.
- Not covered by unit tests: the real window and real IndexedDB. Verified once against real Chromium (2026-10-20) with a throwaway Electron main script; the `net.fetch` pass-through branch was not exercised there.

## Sign-in through the system browser (`desktopAuth.ts`)

- PKCE matters because the `sideform://` scheme is not ours: any app can register it. The verifier never leaves the main process until it reaches our own view.
- Only the latest attempt is kept, in memory, for 10 minutes. A link on a cold start (no attempt) is ignored by design. A wrong state never cancels the real attempt and never does anything. A replayed link is harmless because the backend token is single-use. The attempt is not consumed by delivery, so the user can press the browser button again.
- The token goes to exactly one view that is listening (panel first, then the active canvas tab, then any canvas tab). With none listening it is held until the attempt expires and handed to the first view that starts listening. The page exchanges it with the backend and tells the other views itself.
- A deep link is validated before anything else; an invalid one does not even open a window. Everything rejected is logged without the token.
- An unpackaged run (`npm run dev`, Playwright) does not register the scheme unless `PEN_DESKTOP_REGISTER_PROTOCOL=1`, because it would steal the scheme from the installed app.

## Testing sign-in locally

The OS routes `sideform://` only to a registered app: on macOS a packaged build (`npm run dist`, open it once) or a dev run with `PEN_DESKTOP_REGISTER_PROTOCOL=1` (quit the installed app first). Without registration you can still drive the whole flow: `PEN_DESKTOP_URL=http://localhost:5173/app npm start` (sign-in then opens `http://localhost:5173/auth/desktop`; it works only if the local backend's `APP_ORIGIN` equals that origin; the migration is skipped), start Sign In…, finish in the browser, and when the browser cannot open the app run `open "sideform://auth?token=<T>&state=<S>"` by hand with the state from the opened URL. Never log a real token.
