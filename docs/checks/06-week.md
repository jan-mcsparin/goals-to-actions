# Week, the bank and intensity

Flows 3, 4 and 8 on the Week screen, and Settings. A fresh user. A few checks need a day after today in this week; if today is Sunday, mark them blocked.

**Unit tests:** API `test_planner`, `test_planner_rule`, `test_open_week`, `test_week_read`, `test_task_moves`, `test_settings`, `test_fullness`; front end `screens/Week.test.tsx`, `screens/Settings.test.tsx`, `domain/week.test.ts`, `domain/settings.test.ts`, `hooks/useSettings.test.tsx`.

**Setup:** aspiration "Be fit"; building goal "Be strong: bench 175" under it, 3 sessions; a task "Fix the gate" in the bank; a task "Buy stamps" in the bank.

### WEEK-01 The week
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "Week shows this week, Monday to Sunday, today marked and past days dimmed" (not the header staying pinned while scrolling: still for an agent)
- **Do:** open Week.
- **Expect:** the title "This week" with its range, Monday to Sunday. Today highlighted, past days dimmed, an empty day "Free day". The header stays pinned while scrolling.

### WEEK-02 Progress
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "Progress shows the goal's count and a pacing line, and no warning"
- **Expect:** "Be strong" "0 of 3" and a pacing line; nothing else, never a warning.

### WEEK-03 Sessions are spread
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "a goal's sessions are spread one a day from today on"
- **Expect:** "Be strong"'s sessions sit on different days from today on (new work can arrive on today), at most one a day, spread across the days left. With fewer days left than sessions, one a day and no more: none in the bank.

### WEEK-04 The bank
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "the bank lists what is not on a day, as chips"
- **Expect:** "Bank · 2 not on a day" (or the count there is), with "Fix the gate" and "Buy stamps" as chips.

### WEEK-05 Place from the bank
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "a bank task placed on a day leaves the bank"
- **Do:** tap "Fix the gate": its task sheet opens. **When** → **On a day**, a day after today, **Save**.
- **Expect:** the same sheet as on Today, with no Swap and no tick; the day allows today on; **Not doing it**, then **Delete (made by mistake)** last. Saved, it shows on that day, leaves the bank, and "Moved to <Day, Mon D>." shows.

### WEEK-06 Open a day
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "a day opens like Today, with its way back, and + preselects that day" and "+ on an opened today still preselects On a day, not On today"
- **Do:** tap that day.
- **Expect:** it opens like Today, with every Today action, and "‹ This week" (or "‹ Week") back. **+** from here preselects **On a day** with that day's date, not On today, even if the day is today (flows.md, flow 3).

### WEEK-07 A placed task stays
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "a task placed by hand stays when a new goal arrives"
- **Do:** add a new building goal with 4 sessions. Look at the day with "Fix the gate".
- **Expect:** "Fix the gate" hasn't moved. New sessions go on days from today on, today included, around what's there.

### WEEK-08 Full
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "a day holding its share reads Full, and a fifth is still added" (not the day bar filling: still for an agent)
- **Do:** put tasks on one later day until it holds 4 (Normal intensity).
- **Expect:** the day is marked "Full" in muted text, and its day bar is full. Adding a fifth is allowed: nothing is refused or moved.

### WEEK-09 Done
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "a day with everything checked off reads done"
- **Do:** on today, check off everything.
- **Expect:** the day reads "done" instead of Full.

### WEEK-10 Intensity
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "intensity saves on tap and moves where Full falls, never the tasks"; and "a choice made while Settings is still reading stays chosen", marked expected to fail until web-frontend #160
- **Do:** Aspirations → gear → Settings. Tap **Easing off**.
- **Expect:** saves on tap, no Save button, no confirmation. "Sets how full days are and how much is free." Each choice says what it means: up to 3, 4 and 6 a day. On Week, a day with 3 tasks is now "Full", and nothing moved. Set **Going hard**: Full at 6. Set **Normal** again.

### WEEK-11 Settings shows the rest
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "Settings shows the fixed week start, the planning time, notifications, export and sign-out"
- **Expect:** "Weeks start on Monday." as plain text, and **If I haven't planned next week, plan it** (LATER-19); Notifications Off shown, not settable; **Export my data** answers "Coming later."; an Account section with **Sign out** at the bottom. The app asks for no notification permission. "‹ Aspirations" goes back, and the tab bar shows Aspirations as current.

### WEEK-12 A failed intensity save
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "a failed intensity save says so, and the choice goes back"
- **Do:** go offline (DevTools), tap another intensity.
- **Expect:** it says the save failed, and the choice shown goes back to what the API has.

### WEEK-13 The tab bar
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "the tab bar is Today, Week, Add and Aspirations; Add is never current and opens over the screen"
- **Expect:** **Today | Week | + | Aspirations**. The + is read as "Add" and is never the current tab. It opens the Add sheet over the open screen.

### WEEK-14 The open screen is remembered
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "an opened day is still open after a reload, with its way back"
- **Do:** open a day from Week, reload.
- **Expect:** the same day is open after the reload, with its "‹" back.

### WEEK-15 The Add sheet's messages
- **Scripted:** `web-frontend/e2e/week.spec.ts` › "the Add sheet says where a task went: this week's bank, or the week it's due"
- **Do:** from Week, add tasks: one with no due date; one due 10 days ahead (if that's a later week); one due today.
- **Expect:** "Added to this week's bank." for the first and third; "Saved. It joins the week it's due." for the later one, which shows on Keep life running as "Later".
