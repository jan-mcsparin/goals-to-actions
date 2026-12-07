# Goals

Flow 2 and the goal parts of flow 7: adding goals, the goal page, the weekly target, pause, end, reach, Keep it going. Milestones are in `03-milestones.md`; quitting and one-off goals' own records in `08-quitting-and-one-off.md`. A fresh user.

**Unit tests:** API `test_goals`, `test_goals_table`, `test_goal_reads`, `test_goal_status`, `test_goal_sessions`, `test_goal_tasks`, `test_task_progress`; front end `screens/GoalDetail.test.tsx`, `components/AddSheet.test.tsx`, `domain/goalDetail.test.ts`, `domain/goalEdit.test.ts`, `components/EditGoalSheet.test.tsx`, `domain/targets.test.ts`, `hooks/useGoal.test.tsx`.

**Setup:** add the aspiration "Be fit".

### GOAL-01 The type comes first
- **Do:** **+**, the **Goal** tab.
- **Expect:** only the type choice (building, quitting, one-off) shows; nothing else until one is picked. Picking one shows its questions; it can be changed before saving.

### GOAL-02 The sentence splits at the colon
- **Do:** building. Type "Be strong: bench 175, squat 350".
- **Expect:** the label "Be strong" and the line "bench 175, squat 350" show back as you type.

### GOAL-03 No colon asks for the line
- **Do:** clear it and type "Run more".
- **Expect:** the sentence is the label, and the form asks "How will you know you've got there?". Save stays off until there's a line.

### GOAL-04 A building goal with a count target
- **Do:** "Be strong: bench 175, squat 350"; What's this for? "Be fit"; Where are you now? "bench 145, squat 275"; target **Count**, 3, "lifting sessions". Save.
- **Expect:** the sheet closes and the goal's page opens: "Saved. Add milestones when you're ready." The page shows the label, the line, "Be fit ›", the type with **Edit**, "bench 145, squat 275" on the timeline's Start row (no "Started at" line), the target "3 lifting sessions", "This week: 0 of 3 lifting sessions", **Pause · End goal** and a quiet **Delete goal** last. (On Saturday or Sunday fewer than 3 fit, and it says so, as in GOAL-04b.)
- **Then:** Week shows its sessions, each "Lifting session", placed on days, today included, at most one a day for the days left this week, spread evenly.

### GOAL-04b Started late in the week
- **Do:** only if today is Friday, Saturday or Sunday: add "Swim: a mile without stopping", target **Count**, 5, "swims". Save.
- **Expect:** the goal's page opens on "Saved. 3 of 5 fit in what's left of this week, one a day. All 5 start Monday. Add milestones when you're ready." (2 of 5 on Saturday, 1 of 5 on Sunday) and reads "This week: 0 of 5 swims · 3 fit in what's left" (… 2 fit, … 1 fits); read again later in the week, it still says so. Week shows one "Swim" session on each day from today to Sunday (3, 2 or 1), never two on a day, and none in the bank. "Be strong"'s sessions haven't moved.

### GOAL-05 A building goal with an amount target
- **Do:** add "Run: 10k under 50 min", under "Be fit", baseline "5k", target **Amount**: 25 miles over 4 sessions.
- **Expect:** the page reads "25 miles over 4 sessions" and "This week: 0 of 25 miles". Its sessions are called "Run: 10k under 50 min".

### GOAL-06 No aspiration
- **Do:** add a building goal "Read more: 20 books a year" with What's this for? left as none, 2 sessions.
- **Expect:** it saves; the tab lists it under **Other goals**. Back from its page goes to the Aspirations tab.

### GOAL-07 A new aspiration from the goal form
- **Do:** add a goal and pick a new aspiration under What's this for?, "Learn things".
- **Expect:** the aspiration is made with the goal, last in priority, and the goal sits under it.

### GOAL-08 An optional deadline
- **Do:** add a goal with a deadline 60 days ahead. Then try another with a deadline before its start.
- **Expect:** the first saves and shows its deadline. A deadline before the start isn't accepted.

### GOAL-09 Change the weekly target
- **Do:** on "Be strong", edit the target from 3 to 4.
- **Expect:** "This week: 0 of 4"; Week gains one session on a day after today (if a day is left), and nothing already on a day moves. If the days left can't hold the fourth, it says "Saved. 3 of 4 fit in what's left of this week, one a day. All 4 start Monday." and the page adds "· 3 fit in what's left". (From Sunday 6 p.m. it reads "From next week: 4 lifting sessions" instead; see `11-needs-time.md`.)

### GOAL-09b A deleted session leaves the count
- **Do:** on "Be strong" (3 sessions, all placed), open one session on Week and **Delete (made by mistake)**. Open the goal's page.
- **Expect:** "This week: 0 of 3 lifting sessions · 2 fit in what's left": the deleted one is as if never made, and no session takes its place. Paused, the page never says what fits.

### GOAL-10 Pause and resume
- **Do:** on "Be strong", **Pause**. Look at Today and Week. Then **Resume**.
- **Expect:** paused, its unfinished tasks leave the days and the bank (done ones stay), and it drops out of Week's progress. Resumed, its sessions come back on days after today (spread, at most one a day; the bank only if no days are left), and it's back in progress.

### GOAL-11 End it for now
- **Do:** on "Read more", **End goal**.
- **Expect:** the sheet leads with Started at and Latest (each when there is one) and milestones hit, then **I reached it** or **End it for now**. Pick End it for now: the page reads "Not yet." with **Go again**. Its open tasks are set aside.

### GOAL-12 Go again
- **Do:** **Go again**.
- **Expect:** active again, target and milestones as they were; this week's sessions come back fresh.

### GOAL-13 Reach a goal
- **Do:** on "Be strong", **End goal** → **I reached it**.
- **Expect:** "Reached" with today's date, "What's next for Be fit?", counts complete, a quiet **Reopen**, and **Keep it going**. Its unfinished tasks are set aside.

### GOAL-14 Keep it going
- **Do:** **Keep it going**.
- **Expect:** the Add sheet's Recurring tab opens with "Be strong" as the name and "Be fit" selected, both editable; the repeat is the form's default (Fixed day, Monday), not taken from the goal. Pick Flexible, 3 times a week; save. The item shows on "Be fit". Keep it going is still offered on the goal page afterwards.

### GOAL-15 Keep it going only on reached building goals
- **Do:** reach a one-off goal and a quitting goal (add them first; see `08-quitting-and-one-off.md`).
- **Expect:** neither offers Keep it going.

### GOAL-16 Reopen
- **Do:** on "Be strong", **Reopen**.
- **Expect:** active again; Reached and What's next are gone.

### GOAL-17 Aspiration link
- **Do:** open "Be strong" from Today or the Aspirations tab, tap "Be fit ›", then back. Then open "Be strong" from Be fit's page.
- **Expect:** the aspiration opens. Its back is "‹ Aspirations" (back is one level, by where a screen sits, not a history). Opened from Be fit's page, back reads "‹ Be fit" and there's no "Be fit ›" link under the line.

### GOAL-18 Edit a goal
- **Setup:** add the aspiration "Verification: Be calm".
- **Do:** on "Be strong", tap **Edit** beside the type. Rename it "Be stronger", pick "Verification: Be calm" under What's this for?, change Where you started to "bench 150, squat 280". Save. Then tap the timeline's Start row, and Cancel; tap the Goal row.
- **Expect:** the sheet opens filled in, ends with "Building goal. To change the type, end this goal and start a new one; its history stays.", and offers no type. After Save the page reads "Be stronger", "Verification: Be calm ›" and the Start row "bench 150, squat 280"; its sessions on Week keep going. The Start and Goal rows each open the same sheet. A deadline before the latest milestone's date can't be picked.
- **Then:** a one-off goal's sheet asks **Done when** and has no Where you started; a reached goal's page has Edit too.
