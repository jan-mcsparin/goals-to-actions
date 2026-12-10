# Milestones and check-ins

Flows 2 (step 5) and 6: milestones, checking in, Not yet, moving dates, the timeline. A fresh user.

**Unit tests:** API `test_milestones`, `test_milestone_order`, `test_milestones_table`, `test_check_ins`, `test_check_ins_table`, `test_goal_reads`; front end `screens/GoalDetail.test.tsx`, `components/MilestoneSheet.test.tsx`, `hooks/useGoal.test.tsx`, `domain/goalDetail.test.ts`, `domain/milestoneSheet.test.ts`, `storage/timelinePreference.test.ts`.

**Setup:** aspiration "Be fit"; building goal "Be strong: bench 175" under it, baseline "bench 145", 3 sessions, deadline 120 days ahead.

### MS-01 No milestones yet
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "milestones added in any order run by date, and only Next can be checked in"
- **Do:** open "Be strong".
- **Expect:** the timeline runs Start → the goal, "0 of 1" hit; Next check-in is the goal itself.

### MS-02 Add milestones
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "milestones added in any order run by date, and only Next can be checked in"
- **Do:** **+ Add milestone** three times, in this order: "bench 165" 49 days ahead, "bench 170" with no date, "bench 155" 21 days ahead. Each opens a sheet headed "New milestone".
- **Expect:** the sheet closes once each is saved. They run in date order whatever order they were added: "bench 155", "bench 165", then "bench 170". Each shows on the timeline with its week ("Wk 4 · <date>"; the goal's start week is Wk 1) or "No date". "0 of 4 hit". Next is "bench 155". A date after the deadline isn't accepted.

### MS-03 Next check-in
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "milestones added in any order run by date, and only Next can be checked in"; the undated Next in "an undated milestone takes the place Order gives it, no higher than a hit one"
- **Expect:** Next check-in names "bench 155" with its date and a **Check in** button. For the undated one, when it's Next, it reads "Whenever you choose" (no full stop).

### MS-04 A milestone row
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "milestones added in any order run by date, and only Next can be checked in"
- **Do:** tap the "bench 155" row; **Cancel**; then the "bench 165" row; then the "bench 170" row.
- **Expect:** "bench 155" (Next) opens "Milestone 1 of 4" with **Check in** first, its line and date, "Milestones run in date order.", **Delete milestone** and **Save**. "bench 165" has no Check in: only Next can be checked in. "bench 170" (no date) reads "No date: choose where it sits on the timeline." and shows **Order** "3rd of 4", counted as the heading is, with ↑ on and ↓ off.

### MS-05 Hit it
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "Hit it moves Next on; Not yet leaves a quiet card that stays until a choice"
- **Do:** Check in on "bench 155": "How did it go?", result "bench 157", **Hit it**.
- **Expect:** a short "Milestone hit: bench 155" line; Next moves to "bench 165" at once; "1 of 4 hit"; Latest reads "bench 157", and the Start row still reads "bench 145".

### MS-06 Not yet
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "Hit it moves Next on; Not yet leaves a quiet card that stays until a choice" (no shame words is a check for a few words: the tone is still for an agent)
- **Do:** Check in on "bench 165", result "bench 160", **Not yet**.
- **Expect:** the sheet stays open: the form is gone, and in its place the progress since the baseline, quoting what was typed ("You started at “bench 145”. Now: “bench 160”."), then **Keep the date · Move the date · Adjust the milestone**. Close it. "bench 165" stays Next, and a quiet card under Next check-in shows the same. Latest reads "bench 160". No shame words.
- **Then:** Not yet again, and **Move the date** in the sheet: the Move the date sheet opens in its place. Cancel; the card is still there.

### MS-07 The card stays until a choice
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "Hit it moves Next on; Not yet leaves a quiet card that stays until a choice" (only on this page: checked on Today)
- **Do:** leave the page and come back.
- **Expect:** the card is still there, and only on this page.

### MS-08 Move the date pushes later ones out
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "moving a not-yet date moves the later ones by as much, up to the deadline"
- **Do:** give "bench 170" a date 70 days ahead first, from its row's sheet. Then on the card, **Move the date** of "bench 165" 14 days later.
- **Expect:** "bench 165" moves 14 days later and "bench 170" moves 14 days later too. The card goes; "bench 165" is upcoming again.

### MS-09 Capped at the deadline
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "moving a not-yet date moves the later ones by as much, up to the deadline"
- **Do:** Not yet on "bench 165" again, then Move the date far enough that "bench 170" would pass the deadline.
- **Expect:** "bench 170" lands on the deadline, not past it.

### MS-10 Keep the date, Adjust the milestone
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "Keep the date and Adjust each clear the card; editing a not-yet line keeps it"
- **Do:** Not yet again, then **Keep the date**. Then Not yet again, **Adjust the milestone**: change the line to "bench 163".
- **Expect:** Keep: the card goes, date unchanged. Adjust: the line changes, the card goes.

### MS-11 The goal is the final milestone
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "the goal is checked in on last, and an ended goal passes its milestones on the way"
- **Do:** hit every milestone, then check in on the goal itself with **Hit it**.
- **Expect:** the goal is marked reached, exactly as End goal → I reached it. Not yet on the goal instead keeps it going with the result as Latest.

### MS-12 Passed on the way
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "the goal is checked in on last, and an ended goal passes its milestones on the way"
- **Do:** on a new goal with two milestones, never check in, and **End goal → I reached it**.
- **Expect:** the milestones read "Passed on the way".

### MS-13 The timeline condenses past four
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "past four milestones the timeline folds, and stays as left for that goal" (remembered per goal: one goal checked, not that another stays folded)
- **Do:** a goal with six milestones, two of them hit.
- **Expect:** the latest hit, any not yet, Next and the goal always show; other runs of two or more fold into one tappable row ("Start and 1 hit milestone", "2 more: Wk 16, Wk 20"). Tapping a fold or **Show all** expands; **Show less** folds. Leave it expanded, go away and back: still expanded (remembered per goal).

### MS-14 Delete a milestone
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "Delete milestone asks once, Cancel first, and the count follows"
- **Do:** a milestone's row → **Delete milestone**.
- **Expect:** asks once ("Delete this milestone? Its check-ins go with it."), **Cancel** first. Confirmed, it's gone and the count follows.

### MS-15 Edit a date from the sheet
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "a new date from a milestone's sheet re-sorts it and moves no other"
- **Do:** on a goal with "bench 155" (21 days ahead), "bench 165" (49 days) and "bench 170" (70 days), all upcoming, open "bench 170" and change its date to 35 days ahead; Save.
- **Expect:** the sheet closes; "bench 170" now sits between "bench 155" and "bench 165", and their dates haven't moved.

### MS-16 Order an undated milestone
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "an undated milestone takes the place Order gives it, no higher than a hit one" (with a hit milestone above; "1st" with none is still for an agent)
- **Do:** **+ Add milestone** "bench 150", no date. Before saving, tap ↑ until it's off.
- **Expect:** Order starts at the last place and moves up one place per tap; ↑ turns off just below any hit or not-yet milestone (or at "1st" when there's none). Typing a date hides Order; clearing it shows Order again. Saved without a date, it sits where Order put it, and if it's now first among the upcoming ones (with no not-yet before it) it's Next.

### MS-17 Edit a not-yet milestone
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "Keep the date and Adjust each clear the card; editing a not-yet line keeps it"
- **Do:** Not yet on Next, then open its row and change its line; Save.
- **Expect:** the row still reads **Not yet · Next**, the not-yet card stays (until Keep, Move or Adjust), and no other date moves.
