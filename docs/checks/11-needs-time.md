# Needs time to pass

These need the clock to reach a moment (Sunday 6 p.m., Monday, two weeks later) or a past with history in it. The API reads the real time (`clock` in `api/app/time_zone.py`, pinned only in its tests), and the browser has the real date, so they can't be made to happen on demand. The API tests cover each rule with a pinned clock; what's missing is seeing them on the screens.

**Two ways to run them today:**
- **On the right day.** The Sunday-evening checks run on a Sunday after 6 p.m.; the closing checks on the Monday after.
- **With a user that has a past.** A long-lived user, `check-history`, made once and used for a few minutes on several days: on day one it sets up tasks; later runs check what became of them. Never delete it.

**Runnable on demand in the end-to-end tests** (ADR-015): with `E2E=1` the API takes each request's moment from `X-E2E-Now`, and Playwright sets the browser's clock to match. The checks marked **Scripted:** run that way on any day; the rest still need the right day or `check-history`.

**Unit tests:** API `test_close_week`, `test_at_close`, `test_wrap_up`, `test_still_matters`, `test_open_week`, `test_weeks`, `test_time_zone`, `test_check_off` (late check-offs), `test_any_week`, `test_goals` (slipped deadlines); front end `components/WrapUpSheet.test.tsx`, `components/StillMattersCard.test.tsx`, `api/nextWeek.test.ts`, `hooks/useWeek.test.tsx`, `screens/Day.test.tsx` (past days), `storage/stillMattersNotNow.test.ts`.

## Sunday evening (from 6 p.m.)

Planning and wrapping up on any day are in `07-later-weeks.md` (LATER-18 to LATER-21). What needs the clock is the setting planning next week on its own.

### TIME-01 The setting plans next week
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "set to Sunday evening, next week is planned at 6 p.m., not before" and "set to when the week starts, nothing is planned on Sunday evening" (Friday evening and Saturday morning are the API's tests)
- **Do:** set **If I haven't planned next week, plan it** to **Sunday evening, 6 p.m.** (or Friday evening, or Saturday morning, and run at that time). Don't plan next week by hand.
- **Expect:** after 6 p.m., this week's header reads **Next week ›**, and next week shows its recurring work placed with "Planned Sunday, <Mon D>. …". Before that moment it read **Plan next week ›**. With the setting on When the week starts, nothing is planned until Monday.

### TIME-02 Wrap up on Sunday
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "wrapped up on Sunday, next week is this week with Sunday its one leftover day, and tonight counts toward it"
- **Expect:** **Wrap up this week** at the bottom of this week once next week is planned. Confirmed, next week becomes the current one, with that Sunday as its one leftover day ("Dec 20–27"). No undo. Nothing prompts it.

### TIME-03 After wrapping up on Sunday
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "wrapped up on Sunday, next week is this week with Sunday its one leftover day, and tonight counts toward it"
- **Expect:** Today is still Sunday's date and a day of the week wrapped up; a task added to today and a check-off that night count towards the new week (API #76).

## A week closing (Monday, or after wrapping up)

### TIME-05 What rolls over and what lapses
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "at the week turn, what you added carries over to the bank and sessions lapse"
- **Setup (the week before):** leave unfinished a hand-added task, a one-off goal's step, a fixed-day item's task, a goal session and a flexible item's task.
- **Expect:** the hand-added task, the step and the fixed-day task are in the new week's bank (carry-overs wait in the bank, not on days). The session and the flexible task lapsed: the new week has the usual 3 sessions, not 3 plus the missed ones. Nothing says "missed".

### TIME-06 A week not opened is skipped
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "a week the app never opened is skipped: the task carries once, and the gap adds nothing"
- **Setup:** set a task On a day in a week, then don't open the app until after that week.
- **Expect:** the task carries once into the week the app is next opened in. A fixed-day item due in the gap doesn't appear.

### TIME-07 Still matter?
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "Today asks if it still matters, without saying how long; Not now waits a day" and "Keep leaves it be, and asks again only after two more carry-overs", "Reschedule puts it on the day picked" and "Drop takes it off the plan"
- **Setup:** a hand-added task left unfinished for two week closes.
- **Expect:** a quiet card at the top of Today only: "Still matter?", the task's title, **Keep**, **Reschedule** (the day picker), **Drop**, and **Not now**. It never says how long. Not now hides it until tomorrow. Keep: asked again only after two more carry-overs. Drop: gone from the plan, kept in history. Only hand-added tasks and fixed-day items are asked.

## Looking back

### TIME-08 Last week
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "last week shows as it was, its bank fixed, and ‹ stops at the first week"
- **Expect:** ‹ from This week shows "Last week": Progress, days and bank as they were, rolled-over and lapsed tasks included; the bank can't be placed from. ‹ stops at the first week with anything in it.

### TIME-09 A past day
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "a past day says it passed and how each unfinished task ended, and its sheet only ticks"
- **Do:** open a past day with an unfinished task.
- **Expect:** "This day has passed. You can still tick off what you did." at the top; every task that was on it. Unfinished: "Moved on to the next week · tap if you did it" (rolled over) or "Tap if you did it" (lapsed). A task's name opens its sheet to tick it only, with "This day has passed. Tick it off if you did it."; no Pull from bank, no Swap.

### TIME-10 A late check-off
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "a late tick counts for its day and leaves the bank; untick puts it back; dropped since, it can’t be ticked"
- **Do:** tick a rolled-over task on its past day.
- **Expect:** it counts for that day, and it leaves this week's bank. Untick: it's back in the bank. A task dropped since reads "Moved on to the next week" and can't be ticked.

### TIME-11 A past day of this week
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "Monday, seen on Wednesday, is dimmed, says it passed, offers no pulling, and a tick counts for Monday"
- **Do:** on a Wednesday or later, open Monday.
- **Expect:** dimmed on Week; opened, the past-day note; Pull from bank and Swap hidden; a tick counts for Monday.

## Deadlines and quitting

### TIME-12 This one slipped
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "the goal page asks first; Push it back takes a new deadline from today on, and the card goes" and "End it for now ends the goal, with Go again"
- **Setup:** an active goal whose opt-in deadline has passed (set a deadline a day or two ahead, and come back after it).
- **Expect:** a quiet card first on its page only: "The deadline was <Wkd, Mon D>.", **Push it back** and **End it for now**. Push it back: a sheet with **New deadline**, today on, empty to start; saved, the card goes. End it for now: ended, with Go again.

### TIME-13 A quitting goal's past days
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "a past day's quiet row is answered there, and the run counts held days since the last slip, unanswered ones not breaking it"
- **Expect:** an opened past day shows the quitting row to fill in; the run ("<n> days held · <m> not answered") counts held days since the last slip, and unknown days don't break it.

### TIME-14 Today follows the date
- **Scripted:** `web-frontend/e2e/needs-time.spec.ts` › "Today follows the date past midnight without a reload" (the app going to the background and coming back; left on screen, it checks once a minute)
- **Do:** leave the app open past midnight.
- **Expect:** Today shows the new day without a reload.
