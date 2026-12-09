# Recurring items and Keep life running

Flow 3, step 3, and the Keep life running page. A fresh user. Name today's weekday **T**, and pick a weekday **L** later this week (skip the checks that need one if today is Sunday).

**Unit tests:** API `test_recurring_items`, `test_recurring_items_table`, `test_item_tasks`, `test_item_edits`, `test_rework`, `test_fixed_day_moves`, `test_fixed_schedule`, `test_due`; front end `domain/recurring.test.ts`, `domain/taskSheet.test.ts`, `domain/upkeep.test.ts`, `screens/Upkeep.test.tsx`, `hooks/useRecurringEdit.test.tsx`.

**Setup:** aspiration "Be fit".

### REC-01 The Recurring form
- **Do:** **+**, the **Recurring** tab.
- **Expect:** a name, **Fixed day** or **Flexible**, and an optional aspiration. Fixed day shows **Every week · Every month**, every week to start, with **On** and **Mon** to **Sun**, Monday on. Tapping Monday alone leaves it on. Every month shows **Day**: the 1st to the 30th, then **Last day**; the 29th or 30th shows "In shorter months, the last day." Flexible offers once a week, 2 to 6 times a week, every two weeks, once a month. No yearly, no "every N weeks", no time of day.

### REC-02 A fixed-day item due today
- **Do:** "Water the plants", Fixed day, every week on **T** alone (turn **T** on, then Monday off unless T is Monday), no aspiration. Save.
- **Expect:** "Added. It will show up in the plan when it's next due." A task "Water the plants" is on today (Today and Week), with nothing under its title (upkeep shows no aspiration).

### REC-03 A fixed-day item later this week
- **Do:** "Take out the trash", every week on **L** alone.
- **Expect:** a task on **L**, not in the bank.

### REC-04 A flexible item
- **Do:** "Laundry", Flexible, once a week.
- **Expect:** one task placed on a day from today on.

### REC-05 Under an aspiration
- **Do:** "Stretch", Flexible, 3 times a week, under "Be fit".
- **Expect:** its tasks are spread over the days left (at most one a day). On the day it's on, a "Stretch" task shows "Be fit" under its title. It's listed on "Be fit", not on Keep life running.

### REC-06 The repeat reads back
- **Expect:** the rows read "Every <T>", "Every <L>", "Once a week" (or as the app words it), "3 times a week". Add a monthly item on the 1st: "Monthly on the 1st".

### REC-06a Several weekdays, and the last day of the month
- **Do:** "Recycling", every week on **T** and **L**. Then "Pay the card", every month, **Last day**.
- **Expect:** the rows read "Every <T> and <L>" and "Monthly on the last day". "Recycling" has a task on today and one on **L**, each checked off on its own. On Week, step to the week holding this month's last day: "Pay the card" is listed on that day (Nov 30 in November, Feb 28 in February). Edit "Recycling" to **L** alone: today's task goes if it's still open, and the **L** task stays; done, today's stays done. Then delete both (made by mistake) so the later steps read as written.

### REC-07 Keep life running
- **Do:** add a task with no goal, "Fill out my ballot", to the bank. Open Aspirations → **Keep life running**.
- **Expect:** the items with no aspiration, each with its repeat, then **+ Add recurring**, and the not-done task with no goal with where it sits (a day, the bank, a later week, or "Later").
- **Then:** **+ Add recurring** opens Add on the Recurring tab with no aspiration; one saved shows here. Tap "Fill out my ballot": the task sheet, as on Week's bank. Put it on a day: its row reads that day at once, and "Moved to <Wkd, Mon D>." opens that day when tapped. Tick another task in its sheet: it leaves the list. **Not doing it** on a third, confirmed: it goes.

### REC-08 Edit an item's name
- **Do:** tap "Laundry" → the edit sheet. Rename it "Wash clothes". Save.
- **Expect:** Save is off until something changes. After saving, the row shows the new name, and its open task on the week is renamed too.

### REC-09 Edit an item's day
- **Do:** edit "Take out the trash" to a weekday later than **L** (if any).
- **Expect:** its task moves to the new day. A task already done, or one you moved yourself this week, stays.

### REC-10 Edit an item's count
- **Do:** edit "Stretch" from 3 to 2 times a week.
- **Expect:** one open "Stretch" task goes, the bank first, then the latest day. Raise it to 4: tasks are added from today on, at most one a day: the week has 4 "Stretch" tasks if 4 days are left that hold none, and otherwise one on each day left.

### REC-11 Move an item to another aspiration
- **Do:** edit "Water the plants" and give it "Be fit".
- **Expect:** it leaves Keep life running and shows on "Be fit"; its task shows "Be fit" on Today.

### REC-12 Pause and resume an item
- **Do:** on its edit sheet, **Pause** "Wash clothes".
- **Expect:** it acts at once; the row reads "Paused" and stays listed; its open task leaves the week. **Resume**: the task comes back, on a day from today on (a fixed-day item's on its day if that's today or still ahead), or in the bank if no days are left.

### REC-13 A failed save keeps what was typed
- **Do:** with the browser offline (DevTools network emulation), edit a name and Save.
- **Expect:** the sheet stays with what was typed and "Couldn't save that. Try again."

### REC-14 Move a fixed-day task within its week
- **Do:** on Week, open **L**'s day and tap "Take out the trash": its sheet opens.
- **Expect:** "Keep life running · fixed day" at the top and "Moves this week only; it stays on <L>s." (the item's weekday, written out: "Thursdays"); **When** has no In the bank, and **Day** allows that week's days from today on only. No Swap; **Not this time**; no Delete. Moved, the task sits on the new day; the item keeps its day for later weeks. Open its sheet again on the new day: it still says "it stays on <L>s."

### REC-15 A monthly item's task names its date
- **Do:** "Check the smoke alarm", every month on today's date (the 9th on Dec 9; **Last day** if today is the month's last). On Today, tap it: its sheet opens.
- **Expect:** "Moves this week only; it stays on the 9th." (today's date as an ordinal: "the 1st", "the 22nd"; "the last day" for **Last day**), never a weekday. Then delete the item (made by mistake).
