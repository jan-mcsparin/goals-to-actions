# Quitting and one-off goals

Flow 2's branches: a quitting goal's daily answer and urge, and a one-off goal's steps. A fresh user.

**Unit tests:** API `test_quit_days`, `test_quit_days_table`, `test_quit_record`, `test_urges`, `test_goal_tasks`, `test_task_progress`; front end `domain/quitting.test.ts`, `domain/steps.test.ts`, `screens/GoalDetail.test.tsx`, `screens/Day.test.tsx`.

## Quitting

**Setup:** aspiration "Be well"; a quitting goal "No sugar: don't want it anymore" under it (the colon splits it into the goal and its finish line), start date today, "Where are you now?" left empty.

### QUIT-01 The form
- **Do:** while adding it, look at the Goal tab with Quitting picked.
- **Expect:** a start date (today unless changed) instead of a weekly target; an optional deadline.

### QUIT-02 Today's quiet row
- **Expect:** under Today's tasks, one quiet row: "No sugar" with **Held** / **Slipped**. It isn't counted in "N of M done", and it shows on an empty day too.

### QUIT-03 Answer, then rate
- **Do:** tap **Held**.
- **Expect:** the row shows the answer, and **Low · Some · Strong** beside it, all optional. Tap **Some**: chosen. Tap Some again: cleared.

### QUIT-04 Change and clear
- **Do:** tap the answer.
- **Expect:** **Held · Slipped · Clear**. Slipped changes it. Rate Strong, then Clear: the answer and the urge are both cleared; the day is unknown again.

### QUIT-05 The goal page
- **Do:** answer Held, open "No sugar".
- **Expect:** "1 day held" (or "1 days held" as the app words it) in place of "Since …"; **Recent days**, the last 28 newest first, each Held, Slipped or a dash, with its urge. Days before the start date aren't offered.

### QUIT-06 Fill in a day from the page
- **Do:** tap today in Recent days.
- **Expect:** a sheet to answer, change or clear it and rate the urge. The change shows at once.

### QUIT-07 Never a prompt
- **Expect:** nothing asks for an answer: no badge, no card, no counting silence as a slip. A future day (open a later day on Week) offers no row's buttons.

### QUIT-08 Reached when you say so
- **Expect:** nothing marks it reached by itself. End goal → I reached it works, and offers no Keep it going.

## One-off

**Setup:** a one-off goal "Clear the garage: car fits inside", no aspiration, deadline 30 days ahead.

### ONE-01 The page
- **Expect:** **Steps**, "0 of 0 done" and **+ Add step**. No milestone timeline, no Next check-in and no Not yet card (a one-off goal has no check-ins).

### ONE-02 Add steps
- **Do:** + Add step: "Empty the left wall" (no date); "Book a skip" due 10 days ahead (a later week); "Sell the bike" (no date).
- **Expect:** in the order added; "0 of 3 done". Each says where it is: "Due <Wkd, Mon D>" for the one due in a later week; nothing for one waiting. (A step due this week goes straight to the bank and reads "In the bank".)

### ONE-03 Put a waiting step on a day
- **Do:** tap "Empty the left wall" → **Put on a day**, today → **Put it there**.
- **Expect:** it shows on Today, and on the goal page with today's date.

### ONE-04 Tick a step on Today
- **Do:** check it off on Today. Open the goal.
- **Expect:** "1 of 3 done", the step ticked. On Today its row shows "Clear the garage".

### ONE-05 Tick a step on the page
- **Do:** tick "Book a skip" on the goal page.
- **Expect:** "2 of 3 done" at once. Steps can be done in any order.

### ONE-06 The last step asks nothing
- **Do:** put "Sell the bike" on today and tick it.
- **Expect:** "3 of 3 done", and nothing asks whether the goal is reached. Reaching it is End goal → I reached it.

### ONE-07 Read-only when not active
- **Do:** pause the goal.
- **Expect:** steps read-only: no + Add step, no Put on a day; **Delete step** stays.

### ONE-08 A step in a later week
- **Do:** resume; add a step and put it on a day in a later week.
- **Expect:** it can't be ticked until that week starts.
