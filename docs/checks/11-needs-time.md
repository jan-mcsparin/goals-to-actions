# Needs time to pass

These need the clock to reach a moment (Sunday 6 p.m., Monday, two weeks later) or a past with history in it. The API reads the real time (`clock` in `api/app/time_zone.py`, pinned only in its tests), and the browser has the real date, so they can't be made to happen on demand. The API tests cover each rule with a pinned clock; what's missing is seeing them on the screens.

**Two ways to run them today:**
- **On the right day.** The Sunday-evening checks run on a Sunday after 6 p.m.; the closing checks on the Monday after.
- **With a user that has a past.** A long-lived user, `check-history`, made once and used for a few minutes on several days: on day one it sets up tasks; later runs check what became of them. Never delete it.

**What would make them runnable on demand** (not built; for when the checks become automated tests): a development-only setting that shifts the API's clock, refused unless the app runs locally, plus the browser's clock set to match (Playwright can; the DevTools MCP can't easily). That's a decision for later.

**Unit tests:** API `test_close_week`, `test_at_close`, `test_wrap_up`, `test_still_matters`, `test_open_week`, `test_weeks`, `test_time_zone`, `test_check_off` (late check-offs), `test_any_week`, `test_goals` (slipped deadlines); front end `components/WrapUpSheet.test.tsx`, `components/StillMattersCard.test.tsx`, `api/nextWeek.test.ts`, `screens/Day.test.tsx` (past days), `storage/stillMattersNotNow.test.ts`.

## Sunday evening (from 6 p.m.)

### TIME-01 Next week opens
- **Expect:** Week's › shows **Next week** as an open week: its days with recurring work placed, its bank, Progress. Its tasks can be placed, sent back and swapped, not checked off.

### TIME-02 Wrap up this week
- **Expect:** **Wrap up this week** at the bottom of Next week, and nowhere else. It opens a sheet listing what **Carries over to next week** and what **Ends with this week** (an empty list left out). **Not yet** closes it. **Wrap up this week** confirms; next week becomes the current one. No undo. Nothing prompts it.

### TIME-03 After wrapping up
- **Expect:** Today is still Sunday's date; a task added to today goes onto today and, like a check-off that night, counts towards the new week (API #76).

### TIME-04 A target change once next week is open
- **Do:** change a goal's target.
- **Expect:** this week's count changes to the new target, and next week's sessions follow (API #76: a target change no longer waits for next week).

## A week closing (Monday, or after wrapping up)

### TIME-05 What rolls over and what lapses
- **Setup (the week before):** leave unfinished a hand-added task, a one-off goal's step, a fixed-day item's task, a goal session and a flexible item's task.
- **Expect:** the hand-added task, the step and the fixed-day task are in the new week's bank (carry-overs wait in the bank, not on days). The session and the flexible task lapsed: the new week has the usual 3 sessions, not 3 plus the missed ones. Nothing says "missed".

### TIME-06 A week not opened is skipped
- **Setup:** set a task On a day in a week, then don't open the app until after that week.
- **Expect:** the task carries once into the week the app is next opened in. A fixed-day item due in the gap doesn't appear.

### TIME-07 Still matter?
- **Setup:** a hand-added task left unfinished for two week closes.
- **Expect:** a quiet card at the top of Today only: "Still matter?", the task's title, **Keep**, **Reschedule** (the day picker), **Drop**, and **Not now**. It never says how long. Not now hides it until tomorrow. Keep: asked again only after two more carry-overs. Drop: gone from the plan, kept in history. Only hand-added tasks and fixed-day items are asked.

## Looking back

### TIME-08 Last week
- **Expect:** ‹ from This week shows "Last week": Progress, days and bank as they were, rolled-over and lapsed tasks included; the bank can't be placed from. ‹ stops at the first week with anything in it.

### TIME-09 A past day
- **Do:** open a past day with an unfinished task.
- **Expect:** "This day has passed. You can still tick off what you did." at the top; every task that was on it. Unfinished: "Moved on to the next week · tap if you did it" (rolled over) or "Tap if you did it" (lapsed). A task's name opens its sheet to tick it only, with "This day has passed. Tick it off if you did it."; no Pull from bank, no Swap.

### TIME-10 A late check-off
- **Do:** tick a rolled-over task on its past day.
- **Expect:** it counts for that day, and it leaves this week's bank. Untick: it's back in the bank. A task dropped since reads "Moved on to the next week" and can't be ticked.

### TIME-11 A past day of this week
- **Do:** on a Wednesday or later, open Monday.
- **Expect:** dimmed on Week; opened, the past-day note; Pull from bank and Swap hidden; a tick counts for Monday.

## Deadlines and quitting

### TIME-12 This one slipped
- **Setup:** an active goal whose opt-in deadline has passed (set a deadline a day or two ahead, and come back after it).
- **Expect:** a quiet card first on its page only: "The deadline was <Wkd, Mon D>.", **Push it back** and **End it for now**. Push it back: a sheet with **New deadline**, today on, empty to start; saved, the card goes. End it for now: ended, with Go again.

### TIME-13 A quitting goal's past days
- **Expect:** an opened past day shows the quitting row to fill in; the run ("<n> days held · <m> not answered") counts held days since the last slip, and unknown days don't break it.

### TIME-14 Today follows the date
- **Do:** leave the app open past midnight.
- **Expect:** Today shows the new day without a reload.
