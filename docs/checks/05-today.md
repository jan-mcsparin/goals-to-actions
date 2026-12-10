# Today

Flows 4 and 5 on the Today screen. A fresh user. Run it before about 9 p.m., so later times today are still ahead.

**Unit tests:** API `test_tasks`, `test_check_off`, `test_task_moves`, `test_week_read`, `test_task_progress`; front end `screens/Day.test.tsx`, `domain/today.test.ts`, `domain/tasks.test.ts`, `hooks/useDay.test.tsx`, `storage/viewPreference.test.ts`, `domain/taskSheet.test.ts`, `components/TaskSheet.test.tsx`.

**Setup:**
- Aspiration "Be fit"; building goal "Be strong: bench 175" under it, 3 lifting sessions; building goal "Run: 10k" under it, 25 miles over 4 sessions.
- Add these tasks with **On today**: "Call the bank" at a time two hours from now; "Fill out my ballot", no time; "Book a gym class" under "Be strong", no time.
- Add "Return library book" to the bank (**In the bank**).

### TODAY-01 An empty Today
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "a fresh user sees a calm empty day"
- **Do:** before the setup, open Today.
- **Expect:** a calm empty day: "Nothing planned today. The day is yours." and **Pull from bank**, with no "0 of 0 done" and no bar. Above it, the start card ("Start with what matters to you"; see ASP-13); nothing else asks to set anything up. (Free time, "The rest is yours.", closes a day that has tasks.)

### TODAY-02 The day in order
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "timed tasks come first in time order, then the rest, then free time"
- **Expect:** the header shows the day, "0 of N done" and a progress bar. Timed tasks first, in time order ("at <time>"), then the untimed ones; **Free time** closes the day.

### TODAY-03 Each task says what it serves
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "each task names the goal and aspiration it serves, and no more" (not Week's bank, nor a session titled with a goal that has no aspiration: still for an agent)
- **Expect:** "Book a gym class" shows "Be strong · Be fit"; "Call the bank" and "Fill out my ballot" show nothing. A "Lifting session" of "Be strong" shows "Be strong · Be fit"; on Week's bank too. A "Run: 10k" session, titled with its goal (an amount target), shows "Be fit" alone, not the goal again. A session of a goal with no aspiration shows the goal alone, or nothing when it's titled with the goal.

### TODAY-04 The header stays pinned
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "scrolled down, the heading, count and bar stay; the List / By goal toggle scrolls away"
- **Do:** with enough tasks to scroll, scroll down.
- **Expect:** the heading, count and bar stay; the List / By goal toggle scrolls away.

### TODAY-05 Check off and undo
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "check off and undo"
- **Do:** tap "Fill out my ballot"; then tap it again.
- **Expect:** done at once: it sinks to the bottom, "1 of N done". Tapped again it goes back to its place. No animation, no confirmation.

### TODAY-06 Progress updates on Week
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "a checked-off session counts on Week, with a pacing line and no warning"
- **Do:** check off a "Be strong" session, a "Lifting session" (pull one from the bank if none is on today). Open Week.
- **Expect:** "Be strong" reads "1 of 3" with a pacing line ("6 days left · on pace", "… 1 more to plan" or "Done for the week" as fits). No warning.

### TODAY-07 A value on a done task
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "a done amount session takes a value, changed, cleared, and cleared by unchecking"
- **Do:** check off a "Run" session (pull one onto today first).
- **Expect:** a quiet **Add miles** on the done row. Tap: a sheet titled with the task, one field "Miles", **Cancel** / **Save**. Save 5: the row reads "5 miles", and Week shows "5 of 25 miles". Tap "5 miles", change to 5.5: updated. Empty it and save: cleared. Uncheck the task: the value is cleared too.

### TODAY-08 By goal
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "By goal shows Keep life running first, then a card per goal, done tasks last in each"
- **Do:** switch to **By goal**.
- **Expect:** **Keep life running** first (tasks with no goal), then a card per goal in aspiration priority, titled like "Be strong · Be fit", each with a thin done bar and no count. Done tasks sink within each card.

### TODAY-09 The view is remembered
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "By goal is still on after a reload, and List comes back"
- **Do:** with By goal on, reload the page.
- **Expect:** By goal is still on. Switch back to List.

### TODAY-10 Pull from bank
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "a task pulled from the bank joins today"
- **Do:** **Pull from bank**, pick "Return library book".
- **Expect:** it joins today; it's gone from the bank on Week.

### TODAY-11 Back to bank
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "a task sent back to the bank leaves today, and nothing else moves"
- **Do:** tap the name "Return library book": its sheet opens. **When** → **In the bank**, **Save**.
- **Expect:** tapping the name never checks it off. It leaves today and is in the bank, and "In this week's bank." shows. Nothing else on the day moves, and the freed place isn't refilled.

### TODAY-12 Swap
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "a swap puts the bank task in its place and the other in the bank"
- **Do:** a task's sheet → **Swap**, pick a bank task from the list.
- **Expect:** it swaps at once, the sheet closes, and "Swapped: <task> is on <day>." shows. The bank task takes its place on today; the swapped one goes to the bank.

### TODAY-13 The task sheet
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "each task's sheet offers what fits it: a session, one added by hand, and a done task" (not Delete's plain-text look: still for an agent)
- **Do:** open the sheet of a goal session, of "Call the bank" (added by hand), and of a done task.
- **Expect:** no ⋯ on any row. A session: "Goal session" at the top, "From Be strong's weekly target ›" (opens the goal page, with "‹ Today" back), **When**, **Swap**, **Not this time**, no Delete. "Call the bank": "Added by you", **Swap**, **Not doing it**, then **Delete (made by mistake)** last, in plain text. A done task: its circle to untick, nothing else. **Save** stays off until something changed.

### TODAY-13a Rename and set a time
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "a rename and a time show at once"
- **Do:** "Fill out my ballot"'s sheet: rename it "Mail my ballot", set a time, choose **by**, **Save**.
- **Expect:** the row shows the new name and its time at once, and "Saved." shows. Offline, the same shows at once and is sent when back.

### TODAY-13b Move to another day
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "a task moved three days ahead leaves today"
- **Do:** "Call the bank"'s sheet: **Day** → three days ahead, **Save**.
- **Expect:** it leaves today, and "Moved to <Day, Mon D>." shows; tapping it opens that day. Any day from today on, in any week, is allowed for a task you added; a goal session or recurring task can move within its week only.

### TODAY-13c Not this time and Not doing it
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "Not this time and Not doing it ask once, take the task off today, and need a connection"
- **Do:** a goal session's sheet → **Not this time**; then a task you added → **Not doing it**.
- **Expect:** each asks once: "Not this time for “<task>”? It stays in your history, and nothing counts against you." (or "Not doing “<task>”? …"), **Cancel** first. Confirmed, it's gone from today. It needs a connection.

### TODAY-14 Add from Today
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "+ on Today starts On today, with a time and no due date, and says where it went" (not the message's place above the tab bar, nor clearing when tapped: still for an agent)
- **Do:** **+** from Today, Task tab.
- **Expect:** **When** is preselected to **On today**, with one **Time (optional)** (by or at) and "It goes on today's list."; no due date. In the bank shows **Due by (optional)** and no time instead; On a day the Day with the Time beside it. Save "Water the plants": "Added to today." shows above the tab bar and clears after about 5 seconds (or when tapped).

### TODAY-14b Add opens on what the page implies
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "+ opens on what each page implies, never on the tab used last" and "goals that share a label show their measurable line on their chips"
- **Do:** tap **+** over each of: Today; a past day and a future day (from Week); a goal's page ("Be strong") and a paused goal's page; an aspiration's page ("Be fit"); Week, the Aspirations tab and Keep life running. Close it each time.
- **Expect:** Today and a past day: Task, On today. A future day: Task, On a day, that day's date. "Be strong": Task, In the bank, the "Be strong" chip selected; a paused goal: None. "Be fit": the Goal tab, and after a type "Be fit" is selected. Elsewhere: Task, In the bank. Never the tab used last. Goals that share a label show their measurable line on their chips.

### TODAY-15 Today only changes because of you
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "new recurring work is placed from today on, and nothing on today moves"
- **Do:** note today's list. Add a recurring item (flexible, 3 times a week) and a new building goal (2 sessions). Look at Today.
- **Expect:** new recurring work is placed from today on (today included, since you just asked for it; product rule 4), at most one a day from each; nothing already on today moved.

### TODAY-16 The Coming up line
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "Today's Coming up line names the next thing set to a day, and opens Coming up"
- **Do:** add a task **On a day** 3 days ahead, at 4:30 p.m., "Haircut".
- **Expect:** at the bottom of Today, "Coming up: Haircut · <weekday> at 4:30 p.m. ›" (with the date too when it's more than six days away). It opens Coming up. With nothing coming up, the line isn't there.

### TODAY-17 Tone
- **Scripted:** `web-frontend/e2e/today.spec.ts` › "falling short reads as not yet: no overdue, missed, behind or late, and no prompt to review or plan" (Today, Week, a past day and last week, after a week left undone), and "the Re-plan sheet's words don't say missed" (expected to fail until web-frontend #172 rewords it). The tone beyond these words is still for an agent
- **Expect:** throughout, no "overdue", "missed", "behind", "late", and no prompts to review or plan.
