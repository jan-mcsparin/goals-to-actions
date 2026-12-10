# ADR-015: End-to-end checks are scripted with Playwright; agents explore

**Date:** 2026-12-09 · **Status:** Accepted

## Context

`docs/checks/` holds about 100 scenarios, each a starting state, steps and what should show. Today an agent runs them in Chrome through the DevTools MCP. That worked while the behavior was still moving, but now that it is settled it costs too much and settles too little:

- A run spends 50–70k tokens and several minutes to check what a script checks in seconds.
- An agent reads results loosely. The round-1 re-test gave one false finding (#145) and one it couldn't decide (the stale toast).
- The runs are in Chrome. The app is used in Safari on an iPhone.
- Checks that depend on the day (Sunday evening, Thursday wrap-up, the week turning, overnight) can only run on that day, or not at all (`11-needs-time.md`). The API reads the real clock; only its unit tests replace it.

Deploying is next, and it needs a suite that runs the same way every time, before each deploy and later in CI.

## Decision

- **The core flows are Playwright tests in `web-frontend/`,** run on WebKit at an iPhone's size against the real API and a Postgres used only for them. `npm run e2e` runs them; CI and a smoke run against the hosted app come later.
- **Each test starts from a fresh user,** made and signed in by code the way agents do now (ADR-014), and seeded through the API. Tests don't share data, so they can run in parallel. The passkey screens get their own run on Chromium, the only browser with a virtual authenticator.
- **The API takes a test date only when started with `E2E=1`.** With it on, a request may name the moment it happens at, and `clock` returns that moment in place of the real one. Unset, the API ignores it. As with `LOCAL_SIGN_IN_ORIGIN`, the API refuses to start with `E2E` set while `APP_ORIGIN` is https, and a test proves the moment is ignored without the flag. The browser's clock is set to the same moment with Playwright's `page.clock`.
- **The checks stay the source of what the app should do.** A check that has a script says so and names it; the rest stay with a person or an agent. Checks are ported in batches, the core loop first.
- **Agents keep the work a script can't do:** how screens look, new features before their checks are written, and trying to break things. A bug an agent finds becomes a Playwright test.

## Consequences

- Regressions in the core flows are caught for free, the same way on every run, in the browser engine the app is used in.
- Checks that need a day or a week to pass can run on demand.
- A new dev dependency (`@playwright/test`) and its browsers, an e2e database, and a test to write for each check worth keeping.
- The API has a way to be told the time. It is off unless the flag is set, refused on an https origin, and tested both ways; a mistake here would let a client pick its "today" on that server.
- WebKit in Playwright is close to iOS Safari but not the same. Installing, opening offline and how the app feels on the phone stay with Jan (`12-on-the-phone.md`).
- Checks now say two things: what should happen, and whether a script proves it.
