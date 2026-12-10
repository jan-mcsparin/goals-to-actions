# Later weeks, On a day and Coming up

Flow 9 and `../briefs/scheduling-and-other-weeks.md`: On a day, ‹ › to later weeks, a week that hasn't opened, Move and Remove, Coming up, fullness; then planning next week and wrapping this week up on any day (spec 118). Looking back is in `11-needs-time.md`, since a fresh user has no past. A fresh user.

**Unit tests:** API `test_any_week`, `test_coming_up`, `test_fullness`, `test_task_moves`, `test_fixed_day_moves`; front end `screens/Week.test.tsx`, `screens/ComingUp.test.tsx`, `screens/Day.test.tsx`, `domain/comingUp.test.ts`, `domain/notOpenDay.test.ts`, `hooks/useComingUp.test.tsx`, `hooks/useWeek.test.tsx`, `components/WrapUpSheet.test.tsx`, `screens/Settings.test.tsx`.

**Setup:**
- Aspiration "Be fit"; building goal "Be strong: bench 175" under it, 3 sessions, a deadline 30 days ahead, and a milestone "bench 160" dated 16 days ahead.
- Recurring "Take out the trash", every Tuesday, no aspiration.

### LATER-01 On a day in the Add sheet
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "the Add sheet offers On a day, with a day from today and a time, and no due date"
- **Do:** **+**, Task. Set **When** to **On a day**.
- **Expect:** **When** offers **On today · In the bank · On a day**. On a day shows **Day** (today or later only) and "Time (optional)"; the due date field is gone. Goal is below.

### LATER-02 Set a task on a later day
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "a task set on a later day says so, and the message opens that day"
- **Do:** "Dentist cleaning", On a day 9 days ahead, at 3 p.m.
- **Expect:** "Set for <Wkd, Mon D>." Tapping it opens that day, where it shows; it also shows there when the week is stepped to.

### LATER-03 On a day for today
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "On a day for today adds it to today, and from Week the message opens Today"
- **Do:** "Post the letter", On a day, today.
- **Expect:** "Added to today." and it's on Today. Added from Week, tapping that line opens Today.

### LATER-04 Step forward
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "stepping forward names next week, then the week of its date, and This week comes back"
- **Do:** Week, tap ›.
- **Expect:** This week's header reads **Plan next week ›** (next week isn't planned yet, LATER-18). Tapped: "Next week" with its range. Again: "Week of <date>". **This week** under the title goes back. **Coming up ›** right-aligned.

### LATER-05 How far
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "Week steps 12 weeks ahead at most, and not before this week for a fresh user"
- **Do:** tap › until it stops; then ‹ back to This week, and ‹ once more.
- **Expect:** 12 weeks ahead at most; the stopped arrow is dimmed. Back: a fresh user has nothing before this week, so ‹ is dimmed on This week.

### LATER-06 A week that hasn't opened
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "a week not yet open shows only what's known, with expected counts" (on the week after next, with the dentist there: next week's note is LATER-18's)
- **Do:** step to the week holding "Dentist cleaning".
- **Expect:** the note "Only what's set to a day shows here so far. Recurring work is placed when that week is planned, or when it starts." (next week's note is in LATER-18). The counts are labelled "Expected, from your goals and recurring items". No Progress, no bank, no day bars. Its days list what's known: "Dentist cleaning at 3 p.m." on its day, "Take out the trash" on Tuesday, "Check in: Be strong" if the milestone falls this week, "Deadline: Be strong" if the deadline does. Empty days read "Nothing set yet".

### LATER-07 Counts and the week bar
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "every week has a counts line and a bar; a not-yet-open week counts what it expects" and "a recurring item under an aspiration counts with the goals, on this week and a later one" (not the line staying on one line at 390 px: still for an agent)
- **Expect:** every week shows a counts line, "● <n> for 1 goal · ● <n> upkeep · ● <n> added", and a small bar. For a week not yet open the counts are expected ones: 3 sessions, the trash, 1 added in the dentist's week. Check-ins and deadlines aren't counted. The counts line doesn't wrap at 390 px.
- **Then:** add recurring "Stretch", weekly on a weekday still ahead this week, under Be fit (API #74).
- **Expect:** on this week and on a week not yet open, the first count goes up by 1 and upkeep doesn't. Then delete "Stretch" (made by mistake) so the later steps read as written.

### LATER-08 A day of a week not yet open
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "a day of a week not yet open shows what is set, read-only, and goes back to its week" (not next week's shorter note, nor Also that day on a check-in's day: still for an agent)
- **Do:** open the dentist's day.
- **Expect:** the note, short: "Only what's set so far. Recurring work is placed when that week is planned, or when it starts." (on a day of next week: "…when you plan next week, or when it starts."); "Dentist cleaning" with a dashed circle (it can't be ticked), its sheet offering **Day** (no In the bank), **Not doing it** and **Delete (made by mistake)**; then **Also that day**, read-only, when a fixed-day item, check-in or deadline falls that day (open Tuesday or the check-in's day to see it). No progress bar, no check-off, no Pull from bank, no Swap. The back link names the week ("‹ Next week", "‹ Week of <date>") and goes back to it.

### LATER-09 Move a set task
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "a set task moves to a day in another later week, and stays"
- **Do:** "Dentist cleaning"'s sheet → **Day**, a day in another later week, **Save**.
- **Expect:** any day from today on, in any week. It moves there and stays.

### LATER-10 Not doing it
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "Not doing it asks once, then takes a set task off its week and Coming up"
- **Do:** add "Paint the fence" On a day 20 days ahead. Its sheet → **Not doing it**.
- **Expect:** asks once: "Not doing “Paint the fence”? It stays in your history, and nothing counts against you.", **Cancel** then **Not doing it**. Confirmed, it's gone from the week and Coming up.

### LATER-10a Swap from next week
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "a swap on next week can take a task you added to this week's bank" (not the list's order, nor that sessions in this week's bank aren't offered: still for an agent)
- **Do:** after LATER-18, with next week planned and a task you added in this week's bank: open a day of next week, a task's sheet → **Swap**.
- **Expect:** the list has next week's bank first, then the tasks you added to this week's bank. Pick one from this week's: it's on that day of next week at once, and gone from this week's bank. A goal session or recurring task in this week's bank isn't offered.

### LATER-11 Coming up
- **Scripted:** `web-frontend/e2e/coming-up.spec.ts` › "Coming up lists the next 12 weeks, the first two open, with their markers" (not the ring's look: still for an agent)
- **Do:** **Coming up ›** from Week.
- **Expect:** "Coming up", "The next 12 weeks, starting next week". One row per week: the range in bold, a hollow ring with "1 check-in", "1 deadline" or both when it has them, the fullness bar, ▸ or ▾; then the counts line. The first two weeks start open, the rest closed. Back reads "‹ Week".

### LATER-12 Coming up lists dated things
- **Scripted:** `web-frontend/e2e/coming-up.spec.ts` › "an open week lists what is set to a day, by day, and nothing recurring" (not the order of rows within a day: still for an agent)
- **Do:** open the dentist's week and the milestone's and deadline's weeks.
- **Expect:** by day, the date once ("Wed 25"), then each thing: "Dentist cleaning", "at 3 p.m."; the check-in with "Milestone 1 of 2 · …"; the deadline. Recurring work isn't listed. A week with none says "Nothing set to a day". Then **See the week ›**.

### LATER-13 Coming up taps
- **Scripted:** `web-frontend/e2e/coming-up.spec.ts` › "a task opens its day and comes back; a check-in opens the goal"
- **Do:** tap the dentist task; back; tap the check-in.
- **Expect:** the task opens its day, and back returns to Coming up. The check-in opens the goal page.

### LATER-14 Open and close rows
- **Scripted:** `web-frontend/e2e/coming-up.spec.ts` › "rows toggle, and the first two are open again on return"
- **Do:** tap a closed row, then an open one. Leave and come back.
- **Expect:** they toggle; on return, the first two are open again (not remembered).

### LATER-15 Due-date tasks on Coming up
- **Scripted:** `web-frontend/e2e/coming-up.spec.ts` › "a bank task due in a later week is listed there as Due"
- **Do:** add "Renew passport", In the bank, due 15 days ahead.
- **Expect:** it's listed in its week on Coming up with "Due".

### LATER-16 Coming up from Today
- **Scripted:** `web-frontend/e2e/coming-up.spec.ts` › "Today's Coming up line opens Coming up, with the way back to Today"
- **Do:** Today's "Coming up: …" line.
- **Expect:** opens Coming up with "‹ Today".

### LATER-17 Fullness is a guide
- **Scripted:** `web-frontend/e2e/coming-up.spec.ts` › "eight tasks on one later day are all kept there, with no warning" (not the bar's colour: still for an agent)
- **Do:** set 8 tasks on one later day.
- **Expect:** nothing is refused, warned about or moved. Its week's bar just fills; no red.

## Planning next week and wrapping up (spec 118)

Run these last, on any day before Sunday: a wrap-up can't be undone.

### LATER-18 Plan next week
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "next week is planned when asked, and needs a connection" and "next week's expected note shows only on next week, not on Today or Coming up"
- **Do:** Week, this week. Tap **Plan next week ›**. Go offline and tap **Plan next week**: "Planning next week needs a connection. Nothing changed.", and nothing changes. Back online, tap it again.
- **Expect:** next week, with "Expected, from your goals and recurring items" over its counts and the note "Only what's set to a day shows here so far. Plan it whenever you like, today included; if you don't, it's planned when the week starts.", with a **Plan next week** button. Not on Today or Coming up. Tap it: next week shows its sessions and the trash placed, with day bars and Progress, and the note "Planned <today's weekday, Mon D>. Move anything you like. Anything you added that's still undone this week joins the bank when the week turns." This week's header now reads **Next week ›**, and this week is unchanged. A day of next week reads "Next week is planned. Move anything you like."; its tasks can be moved, not checked off.


### LATER-19 The planning time
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "the planning time saves on choosing, and is kept" (not "Weeks start on Monday." as plain text: still for an agent)
- **Do:** Aspirations → gear → Settings.
- **Expect:** under intensity, "Weeks start on Monday." as plain text; **If I haven't planned next week, plan it**, set to "When the week starts (Monday)", offering Sunday evening, 6 p.m., Saturday morning, 7 a.m. and Friday evening, 6 p.m.; "You can always plan it earlier yourself, from Week." Pick **Friday evening**: saved at once, kept after leaving and coming back. Set it back.

### LATER-20 Wrap up mid-week
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "the wrap-up sheet says what happens, and Not yet changes nothing"
- **Do:** with next week planned, Week, this week: scroll to the bottom.
- **Expect:** a quiet **Wrap up this week** link with "Whenever you like. If you don't, it closes on its own when Sunday ends." Tap it: the sheet says "<n> of <m> done this week.", then how many unfinished things move to next week's bank (tasks you added and fixed-day items) and how many sessions and recurring tasks just lapse (or "Everything is done. Nothing to carry over." only when nothing is left undone), and "Next week becomes this week. This can't be undone." **Not yet** closes it, nothing changed. On a Sunday evening with tasks undone it reads the same way, from the week as it is (L7).

### LATER-21 After a mid-week wrap-up
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "the week that was next starts today, and last week is the one wrapped up" (not the days-left count, checking one off on the new Today, "Done for the week", a goal's page, Keep life running or a target change: still for an agent)
- **Do:** **Wrap up this week**, and confirm.
- **Expect:** This week is the week that was next, starting today: the range runs from today ("Nov 12–22"), today and the days left until Sunday come first, dated ("Thu 12"), and the days-left count includes them. Today shows today with Pull from bank and the new week's bank; check one off and add a task to today: both count for the new week. **Last week** is the week wrapped up, Monday to Sunday: no day is marked today and every day reads as past, and its goals show no pacing line ("0 days left · …"), only "Done for the week" where the target was met. A goal's page and Keep life running count the new week as this week; change a target: this week's count follows at once, and no "From next week" line shows anywhere. Close and reopen the app offline: Today opens on today, from the phone.

### LATER-22 Dates in another year
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "a date shows its year only when it is not this year" (not a goal or step dated next year: still for an agent)
- **Do:** in December, step Week forward past New Year; open a day there and a goal or step dated next year.
- **Expect:** a date shows its year only when it isn't this year's: "Week of Jan 4, 2027", "Jan 4–10, 2027", the week across New Year as "Dec 28–Jan 3, 2027", "Monday · Jan 4, 2027" on the day; dates this year have no year.

### LATER-23 Re-plan the rest of this week
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "re-plan places the banked session from tomorrow on, and leaves the rest"
- **Do:** mid-week, on Week, put two sessions of one goal on the same later day by hand from their task sheets, then send one back to the bank. Find **Re-plan the rest of this week** under the days.
- **Expect:** the link is there, and not on Today. Tap it: "Re-plan the rest of this week?" with the two lines from screen `e1`, **From tomorrow** chosen, **Include today**, **Re-plan** and **Cancel**. **Cancel** changes nothing. **Re-plan**: the session in the bank goes on a day from tomorrow on, and the one placed by hand stays where it is. Fixed-day items and done tasks don't move, and nothing goes before tomorrow. The toast reads "Re-planned: 1 task moved. Tap to undo." (the count is what moved).

### LATER-24 Undo, and nothing to move
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "undo puts it back; a second re-plan has nothing to move" (not **Include today**: still for an agent)
- **Do:** right after LATER-23, tap the toast. Then **Re-plan the rest of this week** again, twice.
- **Expect:** the tap puts the moved session back in the bank, with "Back as it was.". The first re-plan places it again; the second says "Nothing needed to move." and moves nothing. With **Include today**, an undone session the app put on today can move; with **From tomorrow**, today is untouched.

### LATER-25 Re-plan next week, and when it isn't offered
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "next week re-plans whole, offline it needs a connection, and later weeks offer nothing"
- **Do:** with next week planned, open Next week and tap **Re-plan next week**. Then turn the connection off and re-plan this week.
- **Expect:** "Re-plan next week?" (screen `e2`), with no From tomorrow / Include today, and **Re-plan** spreads next week's sessions as at opening; this week is unchanged. Offline: "Re-planning needs a connection. Nothing changed." No re-plan link shows on a past week, a later week, next week before it's planned, or a week where everything the app placed is behind today or placed by hand.

### LATER-26 Re-plan after a mid-week wrap-up
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "re-plan spreads the new week's sessions from tomorrow, across Monday, and undo puts them back" (not Include today, a Sunday-night wrap-up, flexible tasks taking turns, or a goal made afterwards: still for an agent)
- **Do:** on a Thursday, with next week planned and a goal with sessions, **Wrap up this week** and confirm. On the new This week, tap **Re-plan the rest of this week**.
- **Expect:** the link is there while the new week's sessions wait from Monday, and the sheet offers **From tomorrow** and **Include today**. **Re-plan** with From tomorrow spreads the sessions and flexible tasks evenly from tomorrow to next Sunday, about every other day, goals and items taking turns, at most one a day from each: some land before Monday and some after, with no long empty stretch; today is untouched. With Include today, the spread can start today. After a wrap-up on Sunday night, From tomorrow starts on Monday and Sunday stays as it is. They show at once, the counts on Week read as before, and a tap on the toast puts them back. A new goal made afterwards still gets its sessions from Monday.

### LATER-27 Nothing recurring on (web-frontend #147)
- **Scripted:** `web-frontend/e2e/later-weeks.spec.ts` › "with nothing recurring on, next week offers no planning until something is"
- **Do:** a fresh account with an aspiration and one building goal. Pause the goal, with no recurring items. Open Week. Step to next week with ›.
- **Expect:** no **Plan next week ›** in this week's header, and next week's note shows no **Plan next week** button. Resume the goal: both are back. Plan next week, then pause the goal again: the header still reads **Next week ›**.
