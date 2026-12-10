# Checks

What the app should do, as scenarios to run in a browser against the local app and API. They confirm that what was built covers what was planned (`../flows.md`, `../product-rules.md`, `../screens/README.md`), find bugs, and guard refactoring: run them before and after.

Each check is written so it can become an automated test almost line for line: a starting state, steps, and what should show. Many already have (ADR-015): a check with a **Scripted:** line names the Playwright test in `web-frontend/e2e/` that runs it, and is checked by `npm run e2e` in `web-frontend/` (its README says how), on any day. The test is the source of truth for that check; when the check changes, change the test. A note after the test's name says what part is still for an agent.

The rest are run by an agent with the Chrome DevTools MCP, as below. Agents also run any file for how the screens look and to explore, which scripts don't do.

## The areas

Each file is one run: it starts with a fresh user, and its checks build on each other in order.

| File | Covers | Flows |
| --- | --- | --- |
| [01-aspirations.md](01-aspirations.md) | Aspirations tab, aspiration page, retire and bring back | 1 |
| [02-goals.md](02-goals.md) | Adding goals of each type, the goal page, target, pause, end, reach | 2, 7 |
| [03-milestones.md](03-milestones.md) | Milestones, check-ins, not yet, the timeline | 2, 6 |
| [04-recurring.md](04-recurring.md) | Recurring items, Keep life running, editing an item | 3 |
| [05-today.md](05-today.md) | Today: the day in order, check off, values, by goal, the task sheet | 4, 5 |
| [06-week.md](06-week.md) | Week: progress, days, the bank, full, intensity | 3, 4, 8 |
| [07-later-weeks.md](07-later-weeks.md) | On a day, any week ahead, move and remove, Coming up, fullness, planning next week and wrapping up | 9 |
| [08-quitting-and-one-off.md](08-quitting-and-one-off.md) | A quitting goal's days, a one-off goal's steps | 2 |
| [09-deleting.md](09-deleting.md) | Delete on everything, and Remove | 7 |
| [10-sign-in-and-offline.md](10-sign-in-and-offline.md) | Sign-in, session ended, sign out, the stored plan and the queue | 5, ADR-010, ADR-012 |
| [11-needs-time.md](11-needs-time.md) | Checks that need a day or a week to pass: not runnable on demand yet | 7, 9 |
| [12-on-the-phone.md](12-on-the-phone.md) | For Jan on the iPhone: install, instant open, how it feels | ADR-004 |
| [13-labels.md](13-labels.md) | Every field named by its visible label, for screen readers | — |

Check ids are the file's area and a number (`TODAY-04`). Keep an id when a check changes; give a new check the next number.

## Running a file

**Before:** the API and `npm run dev` are running (Jan runs both; don't start them). The app is at `http://localhost:5173`. Open the run's page in an **isolated browser context** (`new_page` with `isolatedContext`, named for the run), since the default context may be signed in as someone else. Use a viewport of 390 × 844, an iPhone's.

1. **Make a fresh user for the run**, named for the area and the time, e.g. `check-today-1201-1430` (lowercase letters, digits and dashes). In `api/`: `uv run python -m app.sign_in.command add-user <name>`. It prints a one-time code that works once, for ten minutes. Make it only when the sign-in page is showing, and use it at once; don't repeat it in a report.
2. **Sign in** as in `web-frontend/README.md`, "Signing in without a person": open the app, run `web-frontend/tools/soft-passkey.js` in the page (`evaluate_script` with `sourcePath`, `format: "script"`; again after every reload, before signing in), then **New device? Use a one-time code**, the code, Continue, **Add passkey**.
3. **Run the checks in order.** A check's **Do** may rely on what earlier checks in the same file made. When a check fails, note it and carry on if the next ones can still run; mark the ones that can't as blocked.
4. **Screenshots** of each failure, and of any screen that looks wrong even if the check passes. Look at them inline; the MCP may refuse to save them outside the project.

A fresh user starts with nothing: no aspirations, Normal intensity, and its first week opens on its first request. Runs never see each other's data, and Jan's account (`founder`) is never touched. Old check users can be left in the dev database.

**Today's date matters.** Some checks say what to do on particular days ("if today is Sunday…"). Dates in a check, like "a day 9 days ahead", are counted from today.

## Reporting

One line per check: id, **pass**, **fail** or **blocked**, and for a fail what showed instead. Then anything else noticed (layout, wording, a console error), each with where it was. Copy that is wrong is a fail: the expected words are quoted exactly, and the tone rules (`../product-rules.md`, "Tone and prompts") apply everywhere: no "overdue", "behind" or "late", and nothing that nags. "Missed" is fine where it states a fact ("Nothing missed is added back."), and so is a status like "on pace": the rule is no pace *prompts*.

**Until a file has passed once,** a fail may be the checklist's mistake rather than the app's: these were written from the docs, and some expected wording is a best guess. Say which it looks like ("app" or "checklist?"); a checklist mistake is fixed here.

Findings become issues: small ones on web-frontend #89, bigger ones on their own, every issue added to the "Goals to Actions" project.

## What unit tests already cover

The rules are well covered below the screens: the API has a pytest file for nearly every rule (planner, turnover, rollover and lapse, still matters, check-offs, fullness, any week, Coming up, deletes, sign-in), and the front end tests its screens, hooks and domain modules with Vitest. Each file here names the tests for its area.

What only these checks cover: **the real front end on the real API together**, in a browser. The front-end unit tests always run on mock data, and the API tests never see a screen. The scripted ones run in WebKit, the iPhone's engine.

## Not covered here

- **Time passing:** the API reads the real clock, so Sunday evening, a week closing, rollover, "Still matter?" and past days can't be made to happen on demand. They're in [11-needs-time.md](11-needs-time.md), with what would make them runnable.
- **The installed app on an iPhone:** offline open, coming back where it was, the passkey sheet in the installed app. These need HTTPS (ADR-011), so they wait for hosting (web-frontend #8). They're in [12-on-the-phone.md](12-on-the-phone.md).
