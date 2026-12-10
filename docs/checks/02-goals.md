# Goals

Flow 2 and the goal parts of flow 7: adding goals, the goal page, the weekly target, pause, end, reach, Keep it going. Milestones are in `03-milestones.md`; quitting and one-off goals' own records in `08-quitting-and-one-off.md`. A fresh user.

**Unit tests:** API `test_goals`, `test_goals_table`, `test_goal_reads`, `test_goal_status`, `test_goal_sessions`, `test_goal_tasks`, `test_task_progress`; front end `screens/GoalDetail.test.tsx`, `components/AddSheet.test.tsx`, `domain/goalDetail.test.ts`, `domain/goalEdit.test.ts`, `components/EditGoalSheet.test.tsx`, `domain/targets.test.ts`, `hooks/useGoal.test.tsx`.

**Setup:** add the aspiration "Be fit".

### GOAL-01 The type comes first
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "the Goal tab asks the type first, then keeps it as segments that can change"
- **Do:** **+** from the Aspirations tab, the **Goal** tab.
- **Expect:** "What kind of goal?" and three cards: Building "Get better at something, week by week: lift more, run faster, save more.", Quitting "Stop a habit and keep it stopped.", One-off "Finish something once: a trip, a project, a move." Nothing else until one is picked. Picking one keeps the type at the top as segments, with its description, and shows its questions; no keyboard comes up. It can be changed before saving.

### GOAL-02 Each type's own fields and examples
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "each type shows its own fields, with its examples" (not the target fields sitting side by side: still for an agent)
- **Do:** pick Building, then Quitting, then One-off.
- **Expect:** each shows **Goal** and its finish line from the start, with no "Label:" line. Building: examples "Run 10k in under 50 minutes" and "A 10k in under 50:00", **Where are you now? (optional)** ("10k in 58 minutes"), **How many a week** filled with 3 and **Of what** ("runs") side by side. Quitting: "No phone in bed", "A month of nights without it", **How often now? (optional)** ("Most nights"), a start date. One-off: **Done when** ("Home, with the photos"), no where-you-are-now, no target.

### GOAL-03 The goal needs its finish line
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "Save waits for the finish line, and on a building goal for Of what"
- **Do:** building. Type "Run more" as the goal only.
- **Expect:** Save stays off until **How you'll know you've got there** is filled, and on a building goal until **Of what** is too.

### GOAL-04 A building goal with a count target
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "a building goal with a count saves to its page, and its sessions are spread from today" (not "Be fit ›" on a page opened another way: see GOAL-17; not the even spread: see WEEK-03)
- **Do:** Goal "Be strong", How you'll know "bench 175, squat 350"; What's this for? the "Be fit" chip; Where are you now? "bench 145, squat 275"; How many a week left at 3, Of what "lifting sessions". Save.
- **Expect:** the sheet closes and the goal's page opens: "Saved. Add milestones when you're ready." The page shows the label, the line, "Be fit ›" (left out when back already goes there: opened from Add, back reads "‹ Be fit"), the type with **Edit**, "bench 145, squat 275" on the timeline's Start row (no "Started at" line), the target "3 lifting sessions", "This week: 0 of 3 lifting sessions", **Pause · End goal** and a quiet **Delete goal** last. (On Saturday or Sunday fewer than 3 fit, and it says so, as in GOAL-04b.)
- **Then:** Week shows its sessions, each "Lifting session", placed on days, today included, at most one a day for the days left this week, spread evenly.

### GOAL-04b Started late in the week
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "a goal started late fits one a day in what is left, says so, and leaves the others be" (on a Friday; Saturday and Sunday are still for an agent)
- **Do:** only if today is Friday, Saturday or Sunday: add "Swim", "a mile without stopping", How many a week 5, Of what "swims". Save.
- **Expect:** the goal's page opens on "Saved. 3 of 5 fit in what's left of this week, one a day. All 5 start Monday. Add milestones when you're ready." (2 of 5 on Saturday, 1 of 5 on Sunday) and reads "This week: 0 of 5 swims · 3 fit in what's left" (… 2 fit, … 1 fits); read again later in the week, it still says so. Week shows one "Swim" session on each day from today to Sunday (3, 2 or 1), never two on a day, and none in the bank. "Be strong"'s sessions haven't moved.

### GOAL-05 A building goal with an amount target
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "an amount target reads as its total over sessions, and its sessions take the goal name"
- **Do:** add "Run", "10k under 50 min", under "Be fit", Where are you now? "5k", target **Amount**: 25 miles over 4 sessions.
- **Expect:** the page reads "25 miles over 4 sessions" and "This week: 0 of 25 miles". Its sessions are called "Run".

### GOAL-06 No aspiration
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "a goal under no aspiration is listed under Other goals, and goes back to the tab"
- **Do:** add a building goal "Read more", "20 books a year", with What's this for? left on None, 2 a week of "reading sessions".
- **Expect:** it saves; the tab lists it under **Other goals**. Back from its page goes to the Aspirations tab.

### GOAL-07 A new aspiration from the goal form
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "+ New aspiration makes the aspiration with the goal, last, with the goal under it"
- **Do:** add a goal and pick **+ New aspiration** under What's this for?; name it "Learn things".
- **Expect:** the aspiration is made with the goal, last in priority, and the goal sits under it.

### GOAL-08 An optional deadline
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "a deadline saves and shows, and none before today can be picked"
- **Do:** add a goal with a deadline 60 days ahead. Then try another with a deadline before its start.
- **Expect:** the first saves and shows its deadline. A deadline before the start isn't accepted.

### GOAL-09 Change the weekly target
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "a higher target adds a session from today on, and nothing placed moves" and "a target the days left can't hold says how many fit"
- **Do:** on "Be strong", edit the target from 3 to 4.
- **Expect:** "This week: 0 of 4"; Week gains one session on a day from today on (if a day is left), and nothing already on a day moves. If the days left can't hold the fourth, it says "Saved. 3 of 4 fit in what's left of this week, one a day. All 4 start Monday." and the page adds "· 3 fit in what's left".

### GOAL-09b A dropped session isn't replaced
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "a session dropped with Not this time still counts as one that fit, and none replaces it" (the session is opened on Today, not Week)
- **Do:** on "Be strong" (3 sessions, all placed), open one session on Week. Its sheet offers **Not this time** and no Delete (the app made it). **Not this time**, confirm. Open the goal's page.
- **Expect:** "This week: 0 of 3 lifting sessions", with no "fit" line: a dropped session still counts as one that fit, and no session takes its place. Paused, the page never says what fits.

### GOAL-10 Pause and resume
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "pause sets its open sessions aside and says so; a tap undoes it; resume brings them back" (not the bank when no days are left: still for an agent)
- **Do:** on "Be strong", **Pause**. Look at Today and Week. Then **Resume**.
- **Expect:** paused, a line above the tab bar says what left: "Paused. Its <n> sessions left this week. Tap to undo." (n is its unfinished sessions this week; "Paused." alone with none). Its unfinished tasks leave the days and the bank (done ones stay), and it drops out of Week's progress. Pause again and tap the line: it's resumed, as with **Resume**; pause once more and leave it, and the line goes on its own after about 5 s. Resumed, its sessions come back from today on (spread, at most one a day; the bank only if no days are left), and it's back in progress.

### GOAL-11 End it for now
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "ended for now it reads Not yet with its tasks set aside, and Go again brings it back as it was" (not milestones hit on the sheet: still for an agent)
- **Do:** on "Read more", **End goal**.
- **Expect:** the sheet leads with Started at and Latest (each when there is one) and milestones hit, then **I reached it** or **End it for now**. Pick End it for now: the page reads "Not yet." with **Go again**. Its open tasks are set aside.

### GOAL-12 Go again
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "ended for now it reads Not yet with its tasks set aside, and Go again brings it back as it was" (not milestones kept: still for an agent)
- **Do:** **Go again**.
- **Expect:** active again, target and milestones as they were; this week's sessions come back fresh.

### GOAL-13 Reach a goal
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "reached, it offers Keep it going as a recurring item, and Reopen makes it active again" (not the counts reading complete: still for an agent)
- **Do:** on "Be strong", **End goal** → **I reached it**.
- **Expect:** "Reached" with today's date, "What's next for Be fit?", counts complete, a quiet **Reopen**, and **Keep it going**. Its unfinished tasks are set aside.

### GOAL-14 Keep it going
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "reached, it offers Keep it going as a recurring item, and Reopen makes it active again"
- **Do:** **Keep it going**.
- **Expect:** the Add sheet's Recurring tab opens with "Be strong" as the name and "Be fit" selected, both editable; the repeat is the form's default (Fixed day, Monday), not taken from the goal. Pick Flexible, 3 times a week; save. The item shows on "Be fit". Keep it going is still offered on the goal page afterwards.

### GOAL-15 Keep it going only on reached building goals
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "a reached one-off or quitting goal offers no Keep it going"
- **Do:** reach a one-off goal and a quitting goal (add them first; see `08-quitting-and-one-off.md`).
- **Expect:** neither offers Keep it going.

### GOAL-16 Reopen
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "reached, it offers Keep it going as a recurring item, and Reopen makes it active again"
- **Do:** on "Be strong", **Reopen**.
- **Expect:** active again; Reached and What's next are gone.

### GOAL-17 Aspiration link
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "the aspiration link opens it with back to Aspirations; opened from it, the goal goes back there" (opened from the Aspirations tab, not Today)
- **Do:** open "Be strong" from Today or the Aspirations tab, tap "Be fit ›", then back. Then open "Be strong" from Be fit's page.
- **Expect:** the aspiration opens. Its back is "‹ Aspirations" (back is one level, by where a screen sits, not a history). Opened from Be fit's page, back reads "‹ Be fit" and there's no "Be fit ›" link under the line.

### GOAL-18 Edit a goal
- **Scripted:** `web-frontend/e2e/goals.spec.ts` › "Edit renames, moves and restarts a goal in place; the Start and Goal rows open it too" and "a one-off goal's edit asks Done when, and a reached goal can still be edited"
- **Setup:** add the aspiration "Verification: Be calm".
- **Do:** on "Be strong", tap **Edit** beside the type. Rename it "Be stronger", pick "Verification: Be calm" under What's this for?, change Where you started to "bench 150, squat 280". Save. (Emptied, Where you started shows the type's example, "10k in 58 minutes".) Then tap the timeline's Start row, and Cancel; tap the Goal row.
- **Expect:** the sheet opens filled in, ends with "Building goal. To change the type, end this goal and start a new one; its history stays.", and offers no type. After Save the page reads "Be stronger", "Verification: Be calm ›" and the Start row "bench 150, squat 280"; its sessions on Week keep going. The Start and Goal rows each open the same sheet. A deadline before the latest milestone's date can't be picked.
- **Then:** a one-off goal's sheet asks **Done when** and has no Where you started; a reached goal's page has Edit too.
