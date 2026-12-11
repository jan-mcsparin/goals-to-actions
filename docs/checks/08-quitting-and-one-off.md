# Quitting and one-off goals

Flow 2's branches: a quitting goal's daily answer and urge, and a one-off goal's steps. A fresh user.

**Unit tests:** API `test_quit_days`, `test_quit_days_table`, `test_quit_record`, `test_urges`, `test_goal_tasks`, `test_task_progress`; front end `domain/quitting.test.ts`, `domain/steps.test.ts`, `screens/GoalDetail.test.tsx`, `screens/Day.test.tsx`.

## Quitting

**Setup:** aspiration "Be well"; a quitting goal "No sugar" under it, How you'll know "don't want it anymore", start date today, "How often now?" left empty.

### QUIT-01 The form
- **Scripted:** `web-frontend/e2e/quitting.spec.ts` › "the Quitting form asks a start date, today unless changed, and an optional deadline"
- **Do:** while adding it, look at the Goal tab with Quitting picked.
- **Expect:** a start date (today unless changed) instead of a weekly target; an optional deadline.

### QUIT-02 Today's quiet row
- **Scripted:** `web-frontend/e2e/quitting.spec.ts` › "Today's quiet row takes an answer, then an urge, and both can change or clear" and `web-frontend/e2e/quitting.spec.ts` › "the quiet row shows on an empty day too"
- **Expect:** under Today's tasks, one quiet row: "No sugar" with **Held** / **Slipped**. It isn't counted in "N of M done", and it shows on an empty day too.

### QUIT-03 Answer, then rate
- **Scripted:** `web-frontend/e2e/quitting.spec.ts` › "Today's quiet row takes an answer, then an urge, and both can change or clear"
- **Do:** tap **Held**.
- **Expect:** the row shows the answer, and **Urge (optional)** with **Low · Some · Strong** beside it, all optional. Tap **Some**: chosen. Tap Some again: cleared.

### QUIT-04 Change and clear
- **Scripted:** `web-frontend/e2e/quitting.spec.ts` › "Today's quiet row takes an answer, then an urge, and both can change or clear"
- **Do:** tap the answer.
- **Expect:** **Held · Slipped · Clear**. Slipped changes it. Rate Strong, then Clear: the answer and the urge are both cleared; the day is unknown again.

### QUIT-05 The goal page
- **Scripted:** `web-frontend/e2e/quitting.spec.ts` › "the goal page counts held days and lists the days since the start, each one answerable" (four days since the start: the cap at 28 days is still for an agent)
- **Do:** answer Held, open "No sugar".
- **Expect:** "1 day held" (or "1 days held" as the app words it) in place of "Since …"; **Recent days**, the last 28 newest first, each Held, Slipped or a dash, with its urge. Days before the start date aren't offered.

### QUIT-06 Fill in a day from the page
- **Scripted:** `web-frontend/e2e/quitting.spec.ts` › "the goal page counts held days and lists the days since the start, each one answerable"
- **Do:** tap today in Recent days.
- **Expect:** a sheet to answer, change or clear it and rate the urge. The change shows at once.

### QUIT-07 Never a prompt
- **Scripted:** `web-frontend/e2e/quitting.spec.ts` › "nothing asks for an answer, a later day offers none, and only End goal reaches it" (no dialog, no number on the tab bar, no buttons on a later day)
- **Expect:** nothing asks for an answer: no badge, no card, no counting silence as a slip. A future day (open a later day on Week) offers no row's buttons.

### QUIT-08 Reached when you say so
- **Scripted:** `web-frontend/e2e/quitting.spec.ts` › "nothing asks for an answer, a later day offers none, and only End goal reaches it"
- **Expect:** nothing marks it reached by itself. End goal → I reached it works, and offers no Keep it going.

## One-off

**Setup:** a one-off goal "Clear the garage: car fits inside", no aspiration, deadline 30 days ahead.

### ONE-01 The page
- **Scripted:** `web-frontend/e2e/one-off.spec.ts` › "a one-off goal starts with no steps, and Add step stays open for the next one"
- **Expect:** **Steps**, "No steps yet" and **+ Add step**. No milestone timeline, no Next check-in and no Not yet card (a one-off goal has no check-ins). Its row under Other goals on the Aspirations tab also reads "No steps yet · by <date>", never "Step 0 of 0".

### ONE-02 Add steps, one after another
- **Scripted:** `web-frontend/e2e/one-off.spec.ts` › "a one-off goal starts with no steps, and Add step stays open for the next one"
- **Do:** + Add step. Type "Empty the left wall", Save; "Book a skip", Save; then choose **In the bank**, type "Sell the bike", Save. Close.
- **Expect:** the sheet reads "Add step", "For Clear the garage. The sheet stays open for the next one.", with no tabs and no goal to pick, and **When** on **Later** with "It waits on the goal until you put it in a week or on a day." After each Save it stays open: "Step added.", What empty and focused, When as it was. The page lists them in the order added, "0 of 3 done": "Not in a week yet" twice, then "In this week's bank".

### ONE-03 A step's sheet
- **Scripted:** `web-frontend/e2e/one-off.spec.ts` › "a step's sheet has When, Order and Delete; it moves up, onto a day and back to Later"
- **Do:** tap "Book a skip".
- **Expect:** the task sheet, headed "Step 2 of 3", with no link to the goal and no Swap. **When** is On a day · In the bank · **Later**, on Later. **Order** reads "2nd of 3" with ↑ and ↓. **Not doing it** and **Delete (made by mistake)**.

### ONE-04 Order
- **Scripted:** `web-frontend/e2e/one-off.spec.ts` › "a step's sheet has When, Order and Delete; it moves up, onto a day and back to Later"
- **Do:** in that sheet, ↑.
- **Expect:** it reads "1st of 3", and the page lists "Book a skip" first; ↑ is now off. Offline, it says it can't reorder offline and nothing moves.

### ONE-05 Put a waiting step on a day, and Later again
- **Scripted:** `web-frontend/e2e/one-off.spec.ts` › "a step's sheet has When, Order and Delete; it moves up, onto a day and back to Later" (Later offline; On a day offline is still for an agent)
- **Do:** open "Empty the left wall" → On a day, today → Save. Then open "Sell the bike" → Later → Save.
- **Expect:** "Set for <Wkd, Mon D>."; it shows on Today, and on the page with today's date. "Sell the bike" reads "Not in a week yet" ("Saved for later."), and has left Week's bank. Both work offline and show at once.

### ONE-06 Tick a step on Today
- **Scripted:** `web-frontend/e2e/one-off.spec.ts` › "steps tick off on Today or the page in any order, and the last asks nothing"
- **Do:** check "Empty the left wall" off on Today. Open the goal.
- **Expect:** "1 of 3 done", the step ticked and reading "Done". On Today its row shows "Clear the garage".

### ONE-07 Tick a step on the page
- **Scripted:** `web-frontend/e2e/one-off.spec.ts` › "steps tick off on Today or the page in any order, and the last asks nothing"
- **Do:** tick "Book a skip" on the goal page.
- **Expect:** "2 of 3 done" at once. Steps can be done in any order.

### ONE-08 The last step asks nothing
- **Scripted:** `web-frontend/e2e/one-off.spec.ts` › "steps tick off on Today or the page in any order, and the last asks nothing"
- **Do:** put "Sell the bike" on today and tick it.
- **Expect:** "3 of 3 done", and nothing asks whether the goal is reached. Reaching it is End goal → I reached it.

### ONE-09 Read-only when not active
- **Scripted:** `web-frontend/e2e/one-off.spec.ts` › "a paused goal's steps are read-only; a later week's waits; from Today a step's sheet is a task's"
- **Do:** pause the goal; tap a step that isn't done, then one that is.
- **Expect:** steps read-only: no + Add step; the sheet offers no Save, When or Order; **Delete (made by mistake)** stays on the step not done. A done step's sheet offers only the circle, as any done task's does.

### ONE-10 A step in a later week
- **Scripted:** `web-frontend/e2e/one-off.spec.ts` › "a paused goal's steps are read-only; a later week's waits; from Today a step's sheet is a task's" (on the goal page; Week and the opened day are still for an agent)
- **Do:** resume; add a step and put it on a day in a later week.
- **Expect:** it can't be ticked until that week starts.

### ONE-11 A step from Today
- **Scripted:** `web-frontend/e2e/one-off.spec.ts` › "a paused goal's steps are read-only; a later week's waits; from Today a step's sheet is a task's"
- **Do:** put a step on today; tap its name on Today.
- **Expect:** the task sheet as for a task you added: "Added by you", "From Clear the garage ›", Swap when the bank has something; no Later and no Order.
