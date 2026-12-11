# Sign-in, the stored plan and offline

ADR-012 (sign-in) and ADR-004 and ADR-010 (the stored week and the queue), in the browser. The installed app and an offline open are on the phone (`12-on-the-phone.md`). A fresh user; this file also makes a second code for it mid-run, and ends its sessions with the command.

Going offline: Chrome DevTools network emulation ("Offline"), with the page already loaded. Back online: turn it off.

**Unit tests:** API `test_sign_in`, `test_sign_in_codes`, `test_local_sign_in`, `test_add_passkey`, `test_sessions`, `test_sign_out`, `test_signed_out`, `test_origin`, `test_queued_writes`, `test_repeats`; front end `screens/SignIn.test.tsx`, `components/SessionEndedSheet.test.tsx`, `components/SignedOutBanner.test.tsx`, `api/queue.test.ts`, `api/stored.test.ts`, `storage/planStore.test.ts`, `domain/replay.test.ts`, `hooks/useStoredWeeks.test.tsx`, `hooks/useSession.test.tsx`.

## Sign-in

### SIGN-01 The sign-in page
- **Scripted:** `web-frontend/e2e/sign-in.spec.ts` › "the sign-in page offers Face ID and a code, and a wrong code is told calmly" (Chromium; the logo's look is still for an agent)
- **Do:** before signing in, open the app.
- **Expect:** the logo and wordmark, "Small steps today toward who you want to be.", **Sign in with Face ID**, **New device? Use a one-time code**.

### SIGN-02 A wrong code
- **Scripted:** `web-frontend/e2e/sign-in.spec.ts` › "the sign-in page offers Face ID and a code, and a wrong code is told calmly"
- **Do:** Use a one-time code, enter "AAAA-AAAA-AAAA-AAAA-AAAA", Continue.
- **Expect:** "That code didn't work. It may already have been used, or be more than ten minutes old. Ask for a new one." Calm, no error tone.

### SIGN-03 A good code and a passkey
- **Scripted:** `web-frontend/e2e/sign-in.spec.ts` › "a good code, then a passkey, goes into the app on Today"
- **Do:** the user's real code (`README.md`, "Running a file"), Continue.
- **Expect:** "Code accepted", "Add a passkey to this device". **Add passkey** goes into the app, on Today.

### SIGN-04 A cancelled passkey
- **Scripted:** `web-frontend/e2e/sign-in.spec.ts` › "a passkey that doesn’t finish says try again, and the next try signs in" (the virtual authenticator refuses, then signs in again; signing in with a second code is still for an agent)
- **Do:** sign out (Settings → Sign out → confirm). On the sign-in page, make the soft passkey refuse (`window.softPasskey.forget()`), then **Sign in with Face ID**.
- **Expect:** "Sign-in didn't finish. Try again when you're ready." Then sign in again with a new code (`code <name>`) and add a passkey.

### SIGN-05 Sign in with the kept passkey
- **Scripted:** `web-frontend/e2e/sign-in.spec.ts` › "signed out, the kept passkey signs straight back in"
- **Do:** sign out (from Settings), then **Sign in with Face ID**.
- **Expect:** straight into the app, on Today.

### SIGN-06 A code alone, where passkeys can't work (ADR-014)
- **Setup:** the API started with `LOCAL_SIGN_IN_ORIGIN` (`../api` README, "Try it on your phone"). Without it, mark this blocked. Open the app at that `.local` address in a fresh browser context with passkeys removed (run `delete window.PublicKeyCredential` after each load), and sign out first if needed.
- **Do:** Use a one-time code, a new code (`code <name>`), Continue.
- **Expect:** straight into the app, on Today: no "Add a passkey" step. The `session` cookie isn't `Secure` and lasts 14 days. A second try with the same code: "That code didn't work…". If the API is running without the setting (don't restart it): the code step says this browser can't use a passkey, and the code isn't spent. With `end-sessions <name>` after a change waits offline, the session-ended sheet takes a code in place of Face ID, and signing in with it sends the change.

## The stored plan and the queue

**Setup:** two tasks on today, "Call the bank" and "Water the plants"; a task "Fix the gate" in the bank; a building goal "Read more: 20 books" (2 sessions); a recurring item "Laundry", flexible once a week. Open the goal page and the Laundry edit sheet once while online, so they're stored.

### OFF-01 Today opens from what's stored
- **Scripted:** `web-frontend/e2e/offline.spec.ts` › "Today draws from what's stored before the week's read answers"
- **Do:** reload with the API reachable, watching the network.
- **Expect:** Today draws before the week's response arrives (from IndexedDB), then refreshes. No spinner over an already-drawn plan.

### OFF-01b A stored screen stays quiet offline
- **Scripted:** `web-frontend/e2e/offline.spec.ts` › "offline, stored screens show what was stored and say nothing; Coming up and other weeks need a connection"
- **Do:** go offline. Reload, then open Week, the Aspirations tab, the goal page and Settings.
- **Expect:** each shows what the phone stored, with no "Couldn't load…" line. Coming up and a later week, which aren't stored, say they need a connection.

### OFF-02 Check off offline
- **Scripted:** `web-frontend/e2e/offline.spec.ts` › "a check-off made offline shows at once, waits, and is sent back online"
- **Do:** go offline. Check off "Call the bank".
- **Expect:** done at once. If a send fails with changes waiting, one quiet line: "1 change waiting to send" (wording per ADR-010: "<n> changes waiting to send"). No error sheet.

### OFF-03 More changes offline
- **Scripted:** `web-frontend/e2e/offline.spec.ts` › "offline, a move to the bank, a placing and a new task each show at once, and the waiting count climbs"
- **Do:** still offline: send "Water the plants" back to the bank; place "Fix the gate" on a later day; add a task "Buy stamps" On today.
- **Expect:** each shows at once. The waiting count goes up.

### OFF-04 What needs a connection
- **Scripted:** `web-frontend/e2e/offline.spec.ts` › "offline, adding a goal, pausing one and editing a recurring item each say they couldn't save, and nothing is lost"; deleting offline is DEL-08's, and Coming up and a later week are in OFF-01b's test
- **Do:** still offline: try to add a goal, pause a goal, edit a recurring item, delete something, open a later week, open Coming up.
- **Expect:** each says it needs a connection or couldn't save, warmly ("Couldn't save that. Try again.", "Coming up needs a connection. It'll show once you're back online."); later weeks say so under the header. Nothing is lost from the screen.

### OFF-05 Back online, it sends
- **Scripted:** `web-frontend/e2e/offline.spec.ts` › "a check-off made offline shows at once, waits, and is sent back online"
- **Do:** go back online and wait, or reload.
- **Expect:** the waiting line goes; after a reload everything done offline is there, as the server has it.

### OFF-06 A change that no longer applies
- **Scripted:** `web-frontend/e2e/offline.spec.ts` › "a check-off for a task deleted elsewhere is dropped quietly"
- **Do:** offline, check off "Buy stamps". In a second tab (online, same user) delete "Buy stamps". Back online in the first.
- **Expect:** the check-off is dropped with no message; "Buy stamps" is gone.

## Session ended

### SESS-01 The session-ended sheet
- **Scripted:** `web-frontend/e2e/sign-in.spec.ts` › "an ended session keeps the screen and the changes, waits after Not now, and sends once back in" (Chromium; the session ends by clearing its cookie, as `end-sessions` leaves the next request without one)
- **Do:** go offline, check off a task (so a change waits). In `api/`: `uv run python -m app.sign_in.command end-sessions <name>`. Go online: the waiting change is sent.
- **Expect:** not the sign-in page. The screen stays, with a sheet "Sign in to keep saving" and "Everything you did is safe on this phone: 1 change will send as soon as you're back in." (or the plural), **Sign in with Face ID** and **Not now**.

### SESS-02 Not now
- **Scripted:** `web-frontend/e2e/sign-in.spec.ts` › "an ended session keeps the screen and the changes, waits after Not now, and sends once back in"
- **Do:** **Not now**.
- **Expect:** a small banner above the screen, "Not signed in · <n> changes waiting" with **Sign in**. Changes made now show at once and wait. The sheet doesn't come back by itself.

### SESS-03 Sign back in
- **Scripted:** `web-frontend/e2e/sign-in.spec.ts` › "an ended session keeps the screen and the changes, waits after Not now, and sends once back in"
- **Do:** the banner's **Sign in** → Sign in with Face ID.
- **Expect:** the queue sends, then the screen reads again; the banner goes, and everything done while out is there.

## Sign out

### OUT-01 Sign out with nothing waiting
- **Scripted:** `web-frontend/e2e/sign-in.spec.ts` › "signing out says what it clears; back in, the app opens on Today and keeps the view choice"
- **Do:** Settings → **Sign out**.
- **Expect:** "Sign out of this device?", saying what's cleared from the phone and that data stays on the server. Confirm: the sign-in page.

### OUT-02 Sign out with changes that can't send
- **Scripted:** `web-frontend/e2e/sign-in.spec.ts` › "signing out with a change that can't send warns first; Cancel keeps it, and online it sends then signs out"
- **Do:** sign in; go offline; check off a task; Settings → Sign out → **Sign out**.
- **Expect:** the app tries to send first; when it can't, the sheet says "1 change hasn't been sent yet. Signing out deletes it from this phone." (or the plural), and the button reads **Sign out anyway**. **Cancel** forgets it; going online and trying again sends first and signs out normally.

### OUT-03 What signing out clears
- **Scripted:** `web-frontend/e2e/sign-in.spec.ts` › "signing out says what it clears; back in, the app opens on Today and keeps the view choice" (that the week is read fresh is still for an agent)
- **Do:** after signing out and back in, look at Today and the view choice.
- **Expect:** the week is read fresh; the app opens on Today, whatever screen was open; the List / By goal choice is kept.
