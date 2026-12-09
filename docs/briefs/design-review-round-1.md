# Brief: design review round 1 — fixes and redesigns

**Status:** from claude.ai, 2026-12-04. Issues made 2026-12-04. Specs drafted 2026-12-04: API [`session-names`](../../api/specs/session-names.md) (#71), [`task-edit`](../../api/specs/task-edit.md) (#72), [`plan-next-week`](../../api/specs/plan-next-week.md) (#76), [`milestone-order`](../../api/specs/milestone-order.md) (#73, 2026-12-07); front end [112](../../web-frontend/specs/112-task-sheet.md), [118](../../web-frontend/specs/118-plan-next-week.md), [113](../../web-frontend/specs/113-one-off-steps.md) (2026-12-07), [115](../../web-frontend/specs/115-milestone-sheet.md) (2026-12-07, with what it needs from API #73). The other issues' criteria are their spec, except #77 and #123: API [`replan`](../../api/specs/replan.md) and front end [123](../../web-frontend/specs/123-replan.md), drafted and built 2026-12-09. Built: API #70, #71, #72, #73, #74 (M8: recurring items under an aspiration count as goal work; expected counts were already marked by #76 and #118), #75 (M10: several weekdays, and days to the 31st falling on a shorter month's last; spec [`recurring-days`](../../api/specs/recurring-days.md)), #81 (the goal page counts its sessions), #77 (E: re-plan on request, with undo; ADR-013 revisited); front end #112, #113, #114, #115, #116, #117, #118, #119, #120 (table F's H7, M5, M6, M9, L3, L5, L6 and L7), #121 (M10's form), #122 (L9: already labelled by #114, #117 and #120; now guarded by a test and check LABEL-01), #123 (E's link, sheet and undo toast; checks LATER-23 to 25).

**Issues (2026-12-04):** API [#70](https://github.com/jan-mcsparin/goals-to-actions-api/issues/70) (C1 planner bug), [#71](https://github.com/jan-mcsparin/goals-to-actions-api/issues/71) (H5 session names), [#72](https://github.com/jan-mcsparin/goals-to-actions-api/issues/72) (A task edit), [#73](https://github.com/jan-mcsparin/goals-to-actions-api/issues/73) (B milestone order), [#74](https://github.com/jan-mcsparin/goals-to-actions-api/issues/74) (M8 counts), [#75](https://github.com/jan-mcsparin/goals-to-actions-api/issues/75) (M10 recurring days), [#76](https://github.com/jan-mcsparin/goals-to-actions-api/issues/76) (D plan next week), [#77](https://github.com/jan-mcsparin/goals-to-actions-api/issues/77) (E re-plan); front end [#112](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/112) (A task sheet), [#113](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/113) (B one-off steps), [#114](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/114) (B edit goal), [#115](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/115) (B milestone sheet), [#116](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/116) (C first run), [#117](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/117) (C Add sheet), [#118](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/118) (D plan next week), [#119](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/119) (C1/H5 display), [#120](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/120) (F small fixes), [#121](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/121) (M10 form), [#122](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/122) (L9 labels), [#123](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/123) (E re-plan). Order: #70 → #72 + #112 → B, C, D, F in any order → #77 + #123 last.
**Source:** the design review of the local build on 2026-12-04 (28 issues) and the design pass that followed in the prototype (see below).
**Related brief:** `plan-next-week-any-day.md` (part D below is its screens).
**Plan:** build this, then a second design review on an account with a few weeks of history, then fix what's left.

## How to see the designs

- **Screenshots:** `docs/screens/round-1/`, phone size (390×844), named by part (`a…` for part A, and so on). Each part below lists its screens.
- **Prototype source:** `docs/prototype/round-1.dc.html` holds every screen's markup and copy plus the behaviour behind it. `docs/prototype/README.md` says how to read it and where each part's logic is. It's a reference, not code to port; where it and this brief differ, the brief wins.
- **Live prototype** (for Jan): the "Goals to Actions prototype" canvas on claude.ai. Face ID = Jan's data (today is Sat Nov 21); "New device? Use a one-time code" = a brand-new account.

## A. One task sheet and one way to act on a task (review H3, H4, H6)

- **The circle checks off; the name opens the task sheet.** Everywhere: Today, any day, future days, the bank on Week. Tapping a name never checks a task off. A day that hasn't come yet shows a dashed circle that can't be ticked.
- **The ⋯ menu goes away.** The sheet does everything:
  - the name, editable (for a goal session or recurring task, changes that one task only);
  - where it came from: a goal session links to its goal ("From Be strong's weekly target");
  - **When:** On a day (day + optional time) or In the bank. "Move to another day" and "Back to bank" are just changes here;
  - **Swap:** for a task on today or any later day, next week included, while this week's bank has something; pick the replacement inside the sheet, and this one goes to the bank;
  - **Not this time** (goal sessions, recurring tasks) or **Not doing it** (tasks you added, steps). Both drop the task and keep it in history. Not "skip": in flows.md and rule 5, skipping still means Back to bank;
  - **Delete (made by mistake):** tasks you added and steps only. Generated tasks get Not this time, never Delete;
  - **Save** applies; a toast says where it went ("Moved to Wed, Nov 25.").
- **Past days:** same sheet, tick-off only, with "This day has passed. Tick it off if you did it."
- **Fixed-day items** (trash on Tuesday; per `docs/screens/README.md`): When offers only **On a day**, limited to that week's days from today on; no In the bank, no Swap. The sheet says "Moves this week only; it stays on Tuesdays." Not this time drops this one.
- **Steps** (a one-off goal's tasks) use this same sheet, not a milestone sheet: label "Step 4 of 5", a link to the goal, **When** = On a day · In the bank · **Later** (waits on the goal, no week), and **Order** ↑ ↓ for the step list. A step can be ticked from the goal page or Today, in any order, unless it sits on a day that hasn't come.

**Screens (part A):** `a1-today-rows` (circle vs name), `a2-task-sheet-recurring`, `a3-task-sheet-swap` (picking from the bank), `a4-task-sheet-goal-session` (link to its goal), `a5-past-day` and `a6-task-sheet-past-day`, `a7-future-day` (dashed circle) and `a8-task-sheet-added-by-you` (Not doing it, Delete), `a9-task-sheet-fixed-day`; steps: `b6`, `b7`, `b8` under part B.

## B. Edit a goal; edit and order milestones (H1, H2)

- **Edit** next to the goal type in goal detail's header opens Edit goal: name, how you'll know (one-off: "Done when"), what it's for (aspiration), where you started, deadline. Type can't change; the sheet says to end the goal and start a new one. Tapping the timeline's Start or Goal row opens the same sheet.
- **Tapping any milestone** opens its sheet: measurable line, date (optional), Delete milestone, and **Check in on Next only**: milestones are checked in in order and a check-in never passes over one (flows.md, flow 6). The sheet counts like the page ("Milestone 2 of 6" beside "1 of 6 hit"). **+ Add milestone** under the timeline adds before the goal row.
- **Milestones run in date order.** A dated milestone sorts into place on save. An undated one sits where the person puts it (↑ ↓ shown only for undated milestones), so it can come before a dated one and become Next. Next = the first milestone not yet hit; one marked "not yet" stays Next until it's hit, shown as "Not yet · Next".
- **Editing a milestone doesn't shift later ones.** Only Not yet → Adjust the milestone shifts them, as now (left as is for now; revisit after use).
- **A one-off goal has steps only** (product-rules, data-model): no milestones, no weekly target, no check-in. Its page shows the step list (each a task row: circle, name, and where it is — a day, "In this week's bank", "Not in a week yet", or Done), "2 of 5 done", **+ Add step**, and the deadline. Steps keep hand order. Tapping a step opens the part A task sheet.
- **+ Add step** opens Add as "Add step" (no tabs, no goal chips, When defaults to Later) and stays open after Save, field cleared (review M7).
- Goal detail shows the aspiration link once and drops the "Started at" line, which repeated the timeline's Start row (review L2).

**Screens (part B):** `b1-goal-detail` (Not yet · Next, Edit in the header), `b2-edit-goal`, `b3-milestone-sheet-next` (Check in), `b3-milestone-sheet-dated` (not Next: no Check in, no ↑ ↓), `b4-milestone-sheet-undated` (↑ ↓), `b5-timeline-after-adding` (an undated milestone placed between dated ones), `b6-one-off-steps`, `b7-step-sheet` (the task sheet for a step), `b8-add-step-stays-open`.

## C. First run and the Add sheet (C2, M1–M4, L1)

- **A new account** (no aspirations): Today shows "Nothing planned today. The day is yours." under a card: "Start with what matters to you" + **Name your first aspiration**. Aspirations shows the same card; Week shows a one-line pointer. No blank pages (show a loading state while data loads).
- After saving an aspiration the sheet offers **Add a goal for this**; the cards then read "Next: a goal for <aspiration>" until a goal exists.
- **Add opens on what the page implies, never the last tab used:**

  | Opened from | Opens on |
  | --- | --- |
  | Today, or a past day | Task, On today |
  | A future day | Task, On a day, that day |
  | A goal | Task, for that goal |
  | An aspiration | Goal, for that aspiration |
  | A new account | Aspiration |
  | Anywhere else | Task, In the bank |

- **Task: one time control.** When = On today · In the bank · On a day. On today and On a day get one "Time (optional)" list holding both "by" and "at" times. In the bank gets "Due by (optional)" instead. A line under says what happens ("It waits in this week's bank until you put it on a day."). "For a goal (optional)" as chips.
- **Goal: type first, with descriptions** (three cards): Building "Get better at something, week by week", Quitting "Stop a habit and keep it stopped", One-off "Finish something once: a trip, a project, a move". Then:
  - examples per type (no more "Be strong: bench 175…" on a quitting goal);
  - "How you'll know you've got there" shown from the start (one-off: "Done when"); no "Label:" line;
  - what it's for as chips (preselected from context), where you are now (not for one-off);
  - Building: **How many a week** prefilled with a real 3, not a placeholder; **Of what** (the unit);
  - deadline optional.
- **Aspiration:** name, what it would give you (optional), one line on what an aspiration is.

- An empty Today shows no "0 of 0 done" count or progress bar. On a new account, Week hides its counts line ("0 for 0 goals…") and shows neither "Plan next week" nor "Re-plan" until there's something recurring.
- Add's "Where are you now?" and Edit goal's "Where you started" are the same field, worded for the moment: you're at the start when adding, looking back when editing. Example text is per goal type, not per goal.

**Screens (part C):** `c1-first-run-today`, `c2-first-run-week`, `c3-add-aspiration`, `c4-aspiration-saved`, `c8-add-goal-types`, `c9-add-goal-building` and `c10-add-goal-building-lower`, `c11-first-goal-today` (one-a-day placement and its toast, sessions named after the unit); Add from context: `c5-add-task-today`, `c6-add-task-bank` (Due by instead of time), `c7-add-from-aspiration` (Be fit preselected).

## D. Plan next week any day; wrap up separately

Screens for `plan-next-week-any-day.md`; its rules stand.

- This week's header: **Plan next week ›** (after planning: **Next week ›**).
- Next week before planning shows its counts as expected, labelled "Expected, from your goals and recurring items" (review M8). After planning they're real and the label goes; the two agree when nothing changed.
- Next week before planning: "Only what's set to a day shows here so far. Plan it whenever you like, today included; if you don't, it's planned when the week starts." + **Plan next week**.
- After planning: next week shows its placed recurring work with day bars; a note "Planned <day>. Move anything you like. Anything you added that's still undone this week joins the bank when the week turns." Its days read "Next week is planned. Move anything you like." Before planning, a day in next week reads "Only what's set so far. Recurring work is placed when you plan next week, or when it starts."
- **Wrap up this week** appears at the bottom of this week once next week is planned, any day of the week, with "Whenever you like. If you don't, it closes on its own when Sunday ends." Its sheet says how the week went ("11 of 17 done"), what carries over and what lapses, and "can't be undone"; **Not yet** cancels.
- **Plan next week is on Week only**, not on Coming up or Today, so nothing prompts.
- Settings: "If I haven't planned next week, plan it": when the week starts (default), Sunday evening, Saturday morning, Friday evening; "You can always plan it earlier yourself, from Week." Under intensity, "Weeks start on Monday." as plain text, not a row that looks changeable (review L8).

**Screens (part D):** `d1-this-week` and `d1b-this-week-bottom` (Plan next week ›), `d2-next-week-unplanned`, `d3-next-week-planned`, `d4-this-week-bottom-after-planning` (Wrap up link), `d5-wrap-up-sheet`, `d6-settings`.

## E. Re-plan on request (last in the order)

Planning a week shouldn't be a one-time button: if things change, the person can plan again. The app never re-plans by itself.

- **Where:** a quiet link under the days on Week: "Re-plan the rest of this week", and "Re-plan next week" once next week is planned. Never on Today, never suggested. Hidden when there's nothing the app placed still ahead.
- **What it does:** runs **the planner's own placement again** — the same rule a week's opening uses (product rule 2, including C1's one per source per day) — over the days left. No new placement rule. (The prototype's `replanWeek` is only illustrative.)
- **What it moves:** only what the app placed: goal sessions and flexible recurring tasks, not done, not moved by hand. Anything the person put on a day or moved (a move in the task sheet counts as placing by hand), fixed-day items and done tasks stay. Needs a "placed by hand" mark on task_weeks rows.
- **Which days:** this week from tomorrow, with "Include today" as an option (today changes only because of you; asking is you). Next week: all of it.
- **No catching up:** what lapsed isn't added back. It only places what's still ahead.
- **Undo:** toast "Re-planned: 2 tasks moved. Tap to undo." ("Nothing needed to move." when nothing did.)
- **ADR:** this is the first time the planner moves rows already on a day, on request. It needs an amendment to ADR-013 (which left room for placement "the person asks for") alongside the ADR-009 one for part D.

**Screens (part E):** `e1-replan-sheet` (this week: From tomorrow / Include today), `e2-replan-next-week`.

## F. Fixes where the design already exists

| # | Fix | Rule it restores |
| --- | --- | --- |
| C1 | Place at most one session per goal or flexible recurring item per day. Mid-week, place one per remaining day and leave the rest unplaced; Progress and the save toast say so ("2 of 3 fit in what's left of this week, one a day. All 3 start Monday."). Add a planner test for a mid-week start. | Spread evenly (product rule 2) |
| H5 | Name weekly-target tasks after the unit in the singular ("Lifting session"), with the goal as the subtitle. | — |
| H7 | Pause: a toast that says what left the week ("Paused. Its 3 sessions left this week.") with Undo. | Rule 6's exception, made visible |
| M5 | After Not yet, keep the follow-up (keep the date, move it, adjust) in the sheet. | — |
| M6 | Quitting: a visible "Urge (optional)" label on Today and goal detail; logging from Today is the main way. | — |
| M7 | Add step stays open after Save, field cleared and focused. | — |
| M8 | Recurring items under an aspiration count as goal work, not upkeep; future weeks' counts read as expected. | Product rules: under an aspiration = goal work |
| M9 | Keep life running gets "+ Add recurring", and its to-do tasks open the task sheet. | — |
| M10 | Fixed-day recurring: several weekdays, and "last day of the month". | — |
| L3 | Show the year on dates that aren't this year. | — |
| L4 | "No steps yet" instead of "0 of 0 done". | — |
| L5 | Quote what the person typed (no lowercasing) in the Not yet summary. | — |
| L6 | Toasts that name a day open it when tapped. | — |
| L7 | Wrap up's text is built from the week's state when it opens (it read "Everything is done" with tasks undone). | — |
| L8 | Settings: mark "Week starts" as fixed; say what each intensity means ("up to 3 / 4 / 6 a day"). | — |
| L9 | Tie every control to its visible label; check with VoiceOver. | — |

## Suggested work

API:
1. Planner: one per source per day; mid-week partial placement; test (C1). Task titles from the unit (H5).
2. Edit a task in place: title, day, time, bank (one endpoint covering today's move/back-to-bank), and swap with a bank task. Not this time vs Delete by origin.
3. Edit a goal (name, finish line, aspiration, baseline, deadline). Edit, add, delete milestones; order: dated by date, undated by a stored position.
4. Recurring: several weekdays, last day of month (M10); counts by origin with aspiration recurring as goal work (M8).
5. Plan next week on request and the optional auto-plan time: per `plan-next-week-any-day.md`.
6. Re-plan a week on request with undo (E); the planner needs a "moved by hand" mark on task_weeks rows.

Front end:
1. Task row split (circle / name) and the task sheet; remove the ⋯ menu (A).
2. Edit goal sheet, milestone sheet, + Add milestone/step (B).
3. First-run cards and loading states; the Add sheet's context defaults, task time control, goal type cards and per-type forms (C).
4. Plan next week link and note, wrap up link and sheet, the setting (D).
5. Re-plan link, sheet and undo toast (E).
6. Table F.

Order: API 1 first (it's a bug). Then A (API 2 + FE 1), since three high issues and D depend on the sheet. Then B, C, D, F in any order; E last.

## Decided

Both decided by Jan, 2026-12-04:

- **Swap from a task on a future day:** yes, including a task in next week once it's planned, against this week's bank. (The prototype offers it this week only.)
- **Wrapping up mid-week (before Sunday):** yes, once next week is planned. What carries over goes to next week's bank as usual, and the leftover days of this week keep only what the person puts there. (From `plan-next-week-any-day.md`.)

## Not in this

- Recurring tab of Add (unchanged).
- Notifications.
- Retired aspirations and past goals lists, second-device sign-in: checked in the second review.
