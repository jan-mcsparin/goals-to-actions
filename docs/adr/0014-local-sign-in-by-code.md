# ADR-014: Local sign-in by code, for trying the app on a phone

**Date:** 2026-12-01 · **Status:** Accepted

## Context

ADR-012 says a phone pointed at the laptop's address can't sign in: passkeys need HTTPS on a real name or `localhost`, and the phone reaches the laptop over plain http (`http://MacBook-Pro.local:5173`). That left testing on the phone to the hosted app, which doesn't exist yet. Trying each change on the phone is something the founder wants to do almost every time.

The block is the passkey, not the code. A one-time code is already long, random, used once and gone in ten minutes. The session cookie being `Secure` is a choice, not a law, and only matters for http.

## Decision

- **A switch the API is started with:** `LOCAL_SIGN_IN_ORIGIN`, the address the phone opens (`http://<LocalHostName>.local:5173`). Unset, nothing changes. It is never set hosted, and the API refuses to start with it set while `APP_ORIGIN` is https, or with anything but an http origin.
- **With it on, a code alone signs a device in:** `POST /api/sign-in/local` spends a code made by the command and starts a session, with no passkey. Off, the route is a 404 and the code isn't spent.
- **Those sessions last 14 days from last use,** not 90, in a `session` cookie that isn't `Secure` (a `__Host-` cookie must be). The session row records how it was started (`signed_in_with`: passkey or code). They stop working whenever the API runs without the switch.
- **Writes from that origin are accepted** while the switch is on, as well as from `APP_ORIGIN`.
- **The front end tries it only where passkeys can't work:** without the browser's passkey functions, the code step calls the local route. A 404 there shows the same "this browser can't use a passkey" message as before.

## Consequences

- The phone can be tried against the laptop over Wi-Fi: open the `.local` address, type a code from `code <user>`, and it's in for two weeks of use.
- Anyone on the same network with a code could sign in the same way, which is no more than a code already allows; without a code, nothing. A token sent over plain http on home Wi-Fi is the accepted cost, limited to 14 days and to local data.
- Browsers send cookies to every port on a host, so any other dev server on the same `.local` name also receives the `session` cookie. It's `HttpOnly`, so no page script can read it, and it lasts 14 days at most.
- Where passkeys can't work, the session-ended sheet takes a code in place of Face ID, so a session that ends with changes waiting on the phone doesn't lose them.
- The service worker still needs HTTPS, so installing the app and opening it offline on the phone are still tried against the hosted app.
- Every signed-in route lists a second cookie scheme (`localSession`) in the OpenAPI schema.
- ADR-012's line that a phone can't sign in to the laptop no longer holds; its decision is otherwise unchanged.
