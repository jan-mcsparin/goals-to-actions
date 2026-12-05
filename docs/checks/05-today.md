# Today

Flows 4 and 5 on the Today screen. A fresh user. Run it before about 9 p.m., so later times today are still ahead.

**Unit tests:** API `test_tasks`, `test_check_off`, `test_task_moves`, `test_week_read`, `test_task_progress`; front end `screens/Day.test.tsx`, `domain/today.test.ts`, `domain/tasks.test.ts`, `hooks/useDay.test.tsx`, `storage/viewPreference.test.ts`.

**Setup:**
- Aspiration "Be fit"; building goal "Be strong: bench 175" under it, 3 lifting sessions; building goal "Run: 10k" under it, 25 miles over 4 sessions.
- Add these tasks with **On today**: "Call the bank" at a time two hours from now; "Fill out my ballot", no time; "Book a gym class" under "Be strong", no time.
- Add "Return library book" to the bank (**In the bank**).

### TODAY-01 An empty Today
- **Do:** before the setup, open Today.
- **Expect:** a calm empty day: "Nothing planned today. The day is yours." and **Pull from bank**. Nothing asks to set anything up. (Free time, "The rest is yours.", closes a day that has tasks.)

### TODAY-02 The day in order
- **Expect:** the header shows the day, "0 of N done" and a progress bar. Timed tasks first, in time order ("at <time>"), then the untimed ones; **Free time** closes the day.

### TODAY-03 Each task says what it serves
- **Expect:** "Book a gym class" shows "Be strong · Be fit"; "Call the bank" and "Fill out my ballot" show nothing. A "Lifting session" of "Be strong" shows "Be strong · Be fit"; on Week's bank too. A "Run: 10k" session, titled with its goal (an amount target), shows "Be fit" alone, not the goal again. A session of a goal with no aspiration shows the goal alone, or nothing when it's titled with the goal.

### TODAY-04 The header stays pinned
- **Do:** with enough tasks to scroll, scroll down.
- **Expect:** the heading, count and bar stay; the List / By goal toggle scrolls away.

### TODAY-05 Check off and undo
- **Do:** tap "Fill out my ballot"; then tap it again.
- **Expect:** done at once: it sinks to the bottom, "1 of N done". Tapped again it goes back to its place. No animation, no confirmation.

### TODAY-06 Progress updates on Week
- **Do:** check off a "Be strong" session, a "Lifting session" (pull one from the bank if none is on today). Open Week.
- **Expect:** "Be strong" reads "1 of 3" with a pacing line ("6 days left · on pace", "… 1 more to plan" or "Done for the week" as fits). No warning.

### TODAY-07 A value on a done task
- **Do:** check off a "Run" session (pull one onto today first).
- **Expect:** a quiet **Add miles** on the done row. Tap: a sheet titled with the task, one field "Miles", **Cancel** / **Save**. Save 5: the row reads "5 miles", and Week shows "5 of 25 miles". Tap "5 miles", change to 5.5: updated. Empty it and save: cleared. Uncheck the task: the value is cleared too.

### TODAY-08 By goal
- **Do:** switch to **By goal**.
- **Expect:** **Keep life running** first (tasks with no goal), then a card per goal in aspiration priority, titled like "Be strong · Be fit", each with a thin done bar and no count. Done tasks sink within each card.

### TODAY-09 The view is remembered
- **Do:** with By goal on, reload the page.
- **Expect:** By goal is still on. Switch back to List.

### TODAY-10 Pull from bank
- **Do:** **Pull from bank**, pick "Return library book".
- **Expect:** it joins today; it's gone from the bank on Week.

### TODAY-11 Back to bank
- **Do:** "Return library book" ⋯ → **Back to bank**.
- **Expect:** it leaves today and is in the bank. Nothing else on the day moves, and the freed place isn't refilled.

### TODAY-12 Swap
- **Do:** a task's ⋯ → **Swap**, pick a bank task.
- **Expect:** the bank task takes its place on today; the swapped one goes to the bank.

### TODAY-13 The ⋯ menu
- **Do:** open ⋯ on a goal session, on "Call the bank" (added by hand), and look at a done task.
- **Expect:** a session: Back to bank, Swap, then **Delete (made by mistake)** last. "Call the bank": also **Move to another day** and **Remove (not doing it)** before Delete. A done task has no menu.

### TODAY-14 Add from Today
- **Do:** **+** from Today, Task tab.
- **Expect:** **When** is preselected to **On today**. Save "Water the plants": "Added to today." shows above the tab bar and clears after about 5 seconds (or when tapped).

### TODAY-15 Today only changes because of you
- **Do:** note today's list. Add a recurring item (flexible, 3 times a week) and a new building goal (2 sessions). Look at Today.
- **Expect:** new recurring work goes on days after today, not today; nothing already on today moved.

### TODAY-16 The Coming up line
- **Do:** add a task **On a day** 3 days ahead, at 4:30 p.m., "Haircut".
- **Expect:** at the bottom of Today, "Coming up: Haircut · <weekday> at 4:30 p.m. ›" (with the date too when it's more than six days away). It opens Coming up. With nothing coming up, the line isn't there.

### TODAY-17 Tone
- **Expect:** throughout, no "overdue", "missed", "behind", "late", and no prompts to review or plan.
