# Data model

The model the API is built on (Postgres, ADR-003). It was settled on 2026-11-13, before any API code, and the front end follows it, not the other way round. Column types, indexes and migrations are written in the API repo; this doc says what exists, what each thing means and which rules the data must keep.

Two ideas shape most of it:

- **A task is something you do; a milestone is something you reach.** There is no third concept. A one-off goal's steps are tasks.
- **A task is one row for its whole life, and each week it spends in play is its own record** (ADR-006). The plan, the bank, rollovers and the history of what happened all come from those records.

## At a glance

```mermaid
erDiagram
    users ||--o{ aspirations : has
    users ||--o{ goals : has
    users ||--o{ recurring_items : has
    users ||--o{ tasks : has
    aspirations |o--o{ goals : "groups"
    aspirations |o--o{ recurring_items : "groups"
    goals ||--o{ milestones : "building, quitting"
    goals ||--o{ check_ins : has
    milestones |o--o{ check_ins : "checked by"
    goals ||--o{ weekly_targets : "building"
    goals ||--o{ quit_days : "quitting"
    goals ||--o{ urge_ratings : "quitting"
    goals |o--o{ tasks : "served by"
    goals |o--o{ recurring_items : "continued as"
    recurring_items |o--o{ tasks : "creates"
    tasks ||--o{ task_weeks : "in play during"
```

## On every table

| Column | Set by | Notes |
| --- | --- | --- |
| `id` | The device | A UUID made where the row is created, so something added offline keeps its id and a repeated send is harmless (ADR-004). |
| `user_id` | The server | The owner. A row can only point at rows with the same owner. |
| `created_at`, `updated_at` | The server | Moments in UTC. Phone clocks aren't trusted for ordering. |
| `deleted_at` | The server | Empty unless deleted. See [Drop and delete](#drop-and-delete). |

Three kinds of time are stored three ways, none with an offset:

- **A moment** (when a row changed, when a task was checked off) is a `timestamptz`: a UTC instant. The API sends and returns ISO 8601 ending in `Z`.
- **A day** (a planned day, a due date, a week, the day a check-off counts for) is a plain `date`. It has no zone, so it can't shift when you travel.
- **A time of day** ("at 6 p.m.") is a plain `time`: 6 p.m. wherever you are.

A **week** is named by the date of its Monday.

## Tables

### users

| Field | Notes |
| --- | --- |
| Name | A short name (lowercase letters, digits and dashes, unique) that the sign-in command finds the user by. Only the command reads it. The founder's account is `founder`. |
| Intensity | Going hard, normal (the default) or easing off. Sets the daily task cap (3, 4 or 6) that Week shows a day against. A guide, never enforced (ADR-013). |
| Last-known time zone | A zone name (`America/Denver`), sent by the phone with each request. Not a setting; there's nothing to change when you travel. |
| Planned through week | The latest week that has been opened: its bank filled and its recurring work placed. Once the person plans next week, or it opens at the time they chose, this is next week (ADR-009). |
| Plan next week | When an unplanned next week opens on its own: when the week starts (the default), Sunday at 6 p.m., Saturday at 7 a.m. or Friday at 6 p.m., by the phone's clock. |
| Next week opened on | The day next week was last opened ahead of its start, for Week's "Planned Tuesday." |
| Wrapped up on | The day of the last wrap-up. The rest of that week's days belong to the week after (see the rules below). |
| Closed through week | The latest week that has been closed. The current week is the one after it or the phone's week, whichever is later, so the week never goes backwards. |

Sign-in is a passkey with a session in a cookie ([ADR-012](adr/0012-sign-in-with-a-passkey.md)). A user is added by a command run inside AWS, which also makes their first one-time code; there is no sign-up.

### Sign-in

Four tables hold everything sign-in remembers; the API holds nothing between requests. Their ids are made on the server, since nothing here is created offline. Nothing secret is kept: a token or a code is stored only as its SHA-256.

| Table | Fields | Notes |
| --- | --- | --- |
| `passkeys` | Credential id, public key, sign count | A person can have several. Audited. |
| `sign_in_codes` | Code hash, expires at, used at | Long, random, used once, gone in ten minutes. Audited: who was given a code and when. |
| `sessions` | Token hash, last used at, signed in with (passkey, or code alone locally) | A passkey's lasts 90 days from its last use, a code's 14 (ADR-014); last use is written at most once a day. Ending one sets its deleted time. Not audited: no token hashes in the log, and no row each day a session is used. |
| `sign_in_challenges` | Kind (add a passkey, sign in), challenge, expires at | A sign-in under way. Has an owner only when adding a passkey: a sign-in's user isn't known until the passkey says. Deleted when used, gone in five minutes. Has only `id`, `user_id` and `created_at` of the shared columns, and isn't audited. |

### aspirations

| Field | Notes |
| --- | --- |
| Name, why | Why is optional. |
| Status | Active or retired. |
| Position | Priority among active aspirations: 1, 2, 3 with no gaps. Empty when retired; brought back, it goes last. |
| Retired on | A day, shown as "Retired Nov 10". Empty when active. |

### goals

| Field | Notes |
| --- | --- |
| Aspiration | Optional. |
| Type | Building, quitting or one-off. Picked by the person, never inferred. |
| Label, measurable line | Both text. Every goal has a line it could cross. |
| Baseline | Text, optional: "Where are you now?" |
| Status | Active, paused, reached or ended. |
| Start date | A day. For a quitting goal, the first day of its daily record. |
| Deadline | A day, optional and opt-in, never before the start date. |
| Ended on | A day, set when the goal is reached or ended, cleared by Reopen and Go again. |

What differs by type lives in the tables below, not in separate goal tables:

| Type | Has | Doesn't have |
| --- | --- | --- |
| Building | Weekly targets, milestones | Quit days |
| Quitting | Quit days, urge ratings, milestones | Weekly targets |
| One-off | Steps, which are tasks | Weekly targets, milestones |

- **Go again is the same goal.** It becomes active with its target, milestones and history as they were.
- **A passed deadline needs no extra field.** The "This one slipped" card shows while the goal is active and its deadline is in the past. Pushing the date back or ending the goal both make it go away. A goal ended this way is plainly "ended"; there's no "missed" status and no hard-deadline flag.

### milestones

Building and quitting goals only.

| Field | Notes |
| --- | --- |
| Goal | Required. |
| Position | The timeline order. Milestones checked in (hit, or the one not yet) come first, in the order they were checked in; then the upcoming ones, where a dated one is placed by its date when its date is set and an undated one where the person puts it. Stored, not sorted at read time, so nothing moves without an edit. |
| Measurable line | Text. |
| Target date | A day, optional, between the goal's start and its deadline. |
| Status | Upcoming, hit or not yet. |

- **The goal is its own final milestone** and isn't stored as one: progress counts the goal's milestones plus one ("1 of 6").
- **"Passed on the way"** isn't stored: it's a milestone that isn't hit on a goal that's reached.
- Status is stored, not read off the latest check-in, because choosing keep, move or adjust after a "not yet" puts the milestone back to upcoming without a new check-in.

### check_ins

One row each time you check in, so results have a history. "Latest" on a goal's page is its most recent check-in with a result.

| Field | Notes |
| --- | --- |
| Goal | Required. |
| Milestone | Empty when the check-in is for the goal's own line. |
| Outcome | Hit or not yet. |
| Result | Text, optional. |
| Checked in on | A day. |

### weekly_targets

Building goals only. A change adds a row, so earlier weeks keep the target they had.

| Field | Notes |
| --- | --- |
| Goal | Required. |
| Kind | **Count** ("3 lifting sessions") or **amount** ("25 miles over 4 runs"). |
| Sessions | How many tasks the week gets. |
| Amount | Amount targets only: the total to reach. |
| Unit | "lifting sessions", "miles". A count target's unit names its sessions. |
| Effective from | A week. One row per goal per week: a second change in the same week replaces the first. A change takes effect in the current week, or from next week once next week is open (ADR-009), so Sunday night's score doesn't move. |

- **A session's title** is a count target's unit in the singular ("Lifting session"), or the goal's label for an amount target, whose unit isn't a session. A change of unit, kind or (amount) label renames the open sessions still carrying the old title; one renamed by hand keeps its name.
- **Count progress** is the goal's tasks done this week, out of sessions.
- **Amount progress** is the sum of the values logged on the goal's tasks done this week, out of amount. The value's unit is the target's.
- **A task counts for the week of the row it was done in,** not the date it was checked off. After the week is wrapped up, something done on Sunday night counts for the new week.

### recurring_items

Maintenance, or a practice kept up. Each creates tasks.

| Field | Notes |
| --- | --- |
| Name | |
| Aspiration | Optional. With none, the item belongs to Keep life running. |
| From goal | Optional: the goal whose practice this continues, set when a reached goal is kept as a recurring item. |
| Schedule kind | **Weekly on** one to seven weekdays, **monthly on** a day from the 1st to the 31st, or **flexible**. |
| Weekdays, day of month | For the two fixed kinds. Each weekday is its own task that week (Monday and Thursday: two). A day of the month past a month's end is that month's last day, so the 31st is the last day of every month. |
| Times, period | Flexible only: 1 to 6 times a week, once every two weeks, or once a month. |
| Starts on | The first day it can be due; a fixed item is first due on its first matching day from here. Also anchors a two-week period. |
| Active | One on/off state. Turned off by hand and paused by retiring its aspiration are the same state; the audit log holds which. Retiring its aspiration and keeping its work going, or turning it on after its aspiration was retired, leaves it with no aspiration. |

- **Neither the readable repeat ("Every Tuesday", "3 times a week") nor a next due day is stored.** The front end words the repeat from the schedule fields; the planner works out which days and periods are due when a week opens.
- **A flexible item's period is whole weeks.** A week is its own period. A two-week period is the week of starts-on and the one after, repeating. A month is the weeks whose Monday falls in it, so four or five.
- **With an aspiration, an item is placed as goal work** at that aspiration's priority; with none it is maintenance, placed first. A fixed item goes on its day; a flexible item's tasks are spread evenly across the week (ADR-013).
- **Not yet offered:** yearly repeats, "every N weeks" and a time of day. Each is another schedule kind or one more column.

### tasks

| Field | Notes |
| --- | --- |
| Title | |
| Origin | **By hand**, **weekly target** or **recurring item**. Decides what happens when the task isn't finished (below). |
| Goal | Optional. Required when the origin is weekly target. A one-off goal's tasks are its steps. |
| Recurring item | A task with an item has the origin recurring item. Not the other way round: deleting an item empties the link on its done tasks, which keep their origin. |
| State | Open, done, dropped or lapsed. |
| Due date | A day, optional. A real constraint, unlike the planned day. |
| Time of day | Optional: a kind ("by" or "at") and a time. Tasks without one float around the timed ones. |
| Value logged | A number, optional (miles, minutes). Counts towards an amount target. |
| Completed at, completed on | The moment the phone recorded the check-off, and the day it counts for as the phone saw it. A 12:30 a.m. check-off counts for the new day. |
| Period start, number | Generated tasks only: which week or period the task is for, and which one of that period's it is (session 2 of 3). Unique per goal or recurring item, so a week can't be filled twice. |
| Step position | A one-off goal's steps only: their hand order on the goal's page, changed with ↑ ↓. Unique per goal among steps not dropped or deleted; a new step goes last. Empty for every other task. |
| Still matters answered on | A day: when "Still matter?" was last answered Keep or Reschedule. Only tasks added by hand and fixed-day recurring tasks are ever asked. |

A task with no goal and no recurring item is a one-time life task, part of Keep life running.

### task_weeks

One row for each week a task is in play. This is the plan: there is no separate plan table.

| Field | Notes |
| --- | --- |
| Task, week | One row per task per week, among rows not deleted. |
| Planned day | A day in that week, or in the remaining days of the week before after a wrap-up. Empty means the task is in that week's bank. |
| Placed by hand | Set when you put the task on a day yourself; cleared when it goes back to the bank. The planner never moves these. |
| Outcome | Empty while the week is in play for the task. Then **done**, **rolled over**, **lapsed**, **dropped** or **set aside**. |

What the screens show comes from these rows:

| On screen | In the data |
| --- | --- |
| A day's plan | The week's rows planned for that day, with no outcome or done. |
| The bank | This week's rows with no planned day and no outcome. |
| "Back to bank" | The planned day cleared. Nothing else changes. |
| Upcoming list | Open tasks with a later due date and no row yet. |
| A one-off goal's waiting steps | Its open tasks with no row yet. |
| A waiting step checked off on the goal's page | A done row on the day it was done, in that day's week. Unchecking puts it back in play on that day, as any uncheck does. |
| A waiting step put in the bank | A row in the current week's bank (`moveTaskToBank`), set aside if the goal isn't active. |
| A step sent Later | Its row in play is deleted, so the week never had it, and it waits on the goal again (`sendTaskLater`). Only a step that isn't done. |
| A waiting step put on a day from the goal's page | A row on that day, in that day's week, placed by hand (`placeTask`), set aside if the goal isn't active. Any waiting task can be placed this way. |
| Times carried over | The task's rows with the outcome rolled over. A flexible item carrying inside its period is rolled over too, which is why it is never asked "Still matter?". |
| Next week, once it's open | The next week's rows, made when it opens. They can be moved but not checked off until that week is the current one. |
| Pinned to a later week | A row for that week with a planned day, placed by hand. Offered by the Add sheet's **On a day** (built in the API, the Add sheet to come; `briefs/scheduling-and-other-weeks.md`). A move to another week moves this row; set aside with its goal, it comes back on its day. |

**How a week ends for an unfinished task:**

| Task | At the end of the week |
| --- | --- |
| Weekly target | **Lapses.** Next week gets its own fresh sessions; missed ones don't pile on top. |
| Flexible recurring | **Lapses at the end of its period** (week, two weeks or month). Inside a longer period it carries from week to week. The next period's task replaces it. |
| Fixed-day recurring | **Rolls over.** Rent missed on the 1st still has to be paid. |
| By hand, steps included | **Rolls over.** |
| Set aside, generated | **Ends with its week or period.** The task closes as lapsed, but its row still says set aside, so it never reads as a miss. |
| Set aside, by hand | **Waits.** The row stays set aside and the task stays open, with no row in play. |

Rolling over closes this week's row as rolled over and opens one in the next week's bank. Lapsing closes the row and the task; the miss stays in history.

A lapse isn't final. A check-off can come late from a past day the person opens, any number of weeks later (built in the API, `api/specs/any-week.md`, and on the screens, web-frontend spec 081), as well as from the offline queue. Its `completedOn` is the day it was on, not the day of the tap. The week read shows each past row with how it ended (rolled over, lapsed) and the task's state now. A check-off that arrives late, dated inside the closed week (done offline on Sunday night, sent on Monday), turns the row and the task to done. For a task that rolled over, the late check-off lands on its row in the new week. An uncheck that arrives late works the same way round: the task gets the ending its week would have given it, rolled over or lapsed.

A week ends when its Sunday is over, or when the person wraps it up (ADR-009). A week that was never opened is never filled after the fact. It can hold rows only for tasks pinned to a day in it; when it is skipped, those carry over like any unfinished hand-added task.

**Set aside** is what happens to a goal's unfinished tasks when it's paused, ended or reached, to a recurring item's when it's turned off, and to both when an aspiration is retired with its work paused. It includes tasks placed by hand, and covers every open week: this one and, once it's open, the next. The row keeps its planned day but no day shows it. A task added under a goal that isn't active (queued offline while another device paused it) is saved set aside too, and comes back with the goal: a create is never refused. Unchecking a task whose goal isn't active, or whose item is off, leaves it set aside too. (The first model called this "skipped", which read like "Back to bank". It isn't.)

**Coming back** (resume, reopen, go again, turning an item on):

- A set-aside task whose week is still open returns to that week's bank.
- A task added by hand whose week has closed gets a row in the current week's bank.
- The current week's sessions or recurring tasks are made if the week has none. Last week's don't come back.

### quit_days

Quitting goals only. Not tasks: they never enter the bank or count against the day's cap.

| Field | Notes |
| --- | --- |
| Goal, day | One row per goal per day. |
| Held | Yes or no. |

**No row means unknown**, not a slip. A week away is a week of no answers, not seven failures. Streaks are worked out, never stored. A run of held days counts held answers since the last no; an unknown day neither ends it nor adds to it, and the read counts the unknown days inside it so they can be filled in. Any day from the goal's start to today can be answered, changed or cleared later. Once a goal is ended or reached, its record stops on that day: later days aren't answered or counted as unknown.

A day is named by its goal and date, so the server makes the row's id. Clearing an answer sets `deleted_at`: the day is unknown again. The same goes for urge ratings.

### urge_ratings

| Field | Notes |
| --- | --- |
| Goal, rated on | One row per goal per day. |
| Level | Low, some or strong. |

"The urge has stayed low for a while" is worked out. The app can point it out; only you mark the goal reached.

### audit_log

Written by a database trigger on every table above: one row per insert, update or delete (ADR-005).

| Field | Notes |
| --- | --- |
| Table, row id | What changed. |
| Operation | Insert, update or delete. |
| Before, after | The whole row as JSON. |
| User, action | Who, and the name of the API action ("skip task", "pause goal"), which the API sets for each transaction. |
| Changed at | A moment. |

No screen reads it. It's for recovery, debugging, and questions nobody has asked yet.

## Drop and delete

- **Drop** is "I decided not to do this": the answer No to "Still matter?". The task's state becomes dropped and it stays in history.
- **Delete** is "this was a mistake". It's offered on tasks, milestones, goals, aspirations and recurring items. The row gets a deleted time and is hidden everywhere. The row stays in the database so the delete reaches your other devices. What goes with it:
  - a task: its week records;
  - a milestone: its check-ins; the milestones after it move up;
  - a goal: its tasks and their week records, milestones, check-ins, weekly targets, quit days and urge ratings. A recurring item continued from it stays and forgets the goal;
  - an aspiration: nothing. Its goals and recurring items stay with no aspiration; the aspirations below it move up;
  - a recurring item: its open tasks. Its done, dropped and lapsed tasks stay as history, with no item and the origin "recurring item".
- A deleted session or recurring task is never made again: the rule that keeps one task per goal or item, period and number counts deleted rows. One removed because a count went down takes a number no count reaches (from 100), so raising the count again makes the full count. Positions don't: a new aspiration or milestone can take a deleted one's place.

## Rules the data must keep

- Every row has an owner, and never points at another owner's row.
- Active aspirations are numbered 1 to n with no gaps; a retired one has no position.
- Milestones and weekly targets belong only to goals of a type that has them (see the table under goals).
- A task has a goal or a recurring item or neither, never both.
- A generated task is unique for its goal or recurring item, its period and its number. A deleted one still counts, so a deleted session isn't made again.
- A task has at most one row per week, and at most one row with no outcome.
- A task's state and its rows agree: done, dropped and lapsed tasks have no row still in play, and a done task's last row is done.
- A planned day falls inside its row's week, with one exception: after a wrap-up, the rest of the closed week's days belong to the new current week (API #76). When today is before the current week (after a wrap-up, or a flight west), a task put on today or a later day of that week gets a row in the current week, and counts there. The database allows a day up to a week before the row's Monday.
- Nothing is placed on a day before today. A fixed-day recurring task never goes to the bank and moves only to another day of its own week, placed by hand (so a change to its item leaves it there). One that carried over is placed like any task.
- The planner places only recurring work: fixed-day tasks, goal sessions and flexible recurring tasks (ADR-013). It never writes to a row placed by hand. Every placement uses days from today on, never earlier ones. New recurring work can join today (at most one task from each new goal or item), but nothing already on a day moves, so Today changes only because of something the person did.
- A milestone's date falls between its goal's start and deadline; a deadline is never before the start date.

## What the phone keeps

The server is the source of truth. The phone keeps three things (ADR-010), none of them a second copy of the model:

- **The week document:** the week read as the server sent it, one per open week. Today, a day and the bank are drawn from it. It is never edited on the phone.
- **The queue:** changes not yet sent, in order. The screen shows the week document with these replayed on top.
- **The last response of every other read,** for opening a screen instantly and reading it offline.

Only these changes can wait in the queue: check off, uncheck, place on a day, send to the bank, swap, add a task, and a quitting goal's daily answer and urge rating. Three rules make that safe:

- Each states its end result, so sending it twice changes nothing more.
- A plan edit names the week it was made in, and is refused once the task has moved to another week.
- A create is never refused over where it goes: a task added to a day that is no longer allowed is saved in the current week's bank.

## Where history lives

The rule: **if a feature reads it, it's a table or a column; everything else is in the audit log** (ADR-005).

| History | Where |
| --- | --- |
| Which weeks and days a task was on, how each week ended, how often it rolled over | `task_weeks` |
| Weekly target changes | `weekly_targets` |
| Check-in results | `check_ins` |
| Daily quitting answers, urge ratings | `quit_days`, `urge_ratings` |
| When a goal was paused and resumed, when an aspiration was retired and brought back, intensity changes, edits to names and lines | `audit_log` only |

## Designed, not built: metrics

Measurable lines, baselines and results are text, so the app can show "Started at" and "Latest" side by side but can't calculate progress. Metrics are an optional layer on top of the text that would let it. The text is always kept; a goal with no metrics works exactly as it does now. The tables aren't created until something fills them: a small "add numbers" form on the goal's page, or a feature that reads the numbers out of the text.

**goal_metrics**

| Field | Notes |
| --- | --- |
| Goal | Required. |
| Name, unit | "Bench", "lb". |
| Direction | Higher is better, or lower is better. |
| Position | Display order. |

**metric_values**

| Field | Notes |
| --- | --- |
| Metric | Required. |
| For | Exactly one of: the goal's baseline, the goal's line, a milestone, or a check-in. |
| Value | A number. |

A value logged on a task doesn't feed a metric: it counts only towards the weekly amount, and metric values come only from check-ins. Connecting the two later is one added link.

## Room for later

Not built, and checked only to make sure each is an ordinary migration, not a redesign.

| Later feature | What it would take |
| --- | --- |
| A task serving two goals | Move the task's goal into a join table. |
| Ordering tasks within a day by hand | A nullable position on `task_weeks`; empty means the default order. |
| Partial credit | A fraction or amount on the task alongside its state. |
| Yearly repeats, "every N weeks", a time on a recurring item | New schedule kinds; one more column. |
| Intensity that expires, or its history as data | An until date on the user; an intensity table shaped like `weekly_targets`. |
| Events fixed to a moment (a flight) | A zone on the task's time. Today a time shows as typed wherever you are. |

## Dropped from the first model

| Was | Now |
| --- | --- |
| Task status (in bank, planned, done, skipped) | Task state plus `task_weeks` |
| Task week, planned day, placed by hand | On `task_weeks` |
| Rollover count | Counted from `task_weeks` |
| Milestone result and checked-in date | `check_ins` |
| A one-off goal's steps as milestones | Tasks |
| Recurring repeat rule as a string, next due | Structured schedule fields; next due is worked out |
| Goal last reviewed | Gone: there's no Review |
| Settings week start day, intensity set on | Gone: weeks start Monday; the audit log has the date |
| Settings as its own entity | Fields on `users` |
