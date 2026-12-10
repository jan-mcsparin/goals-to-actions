# ADR-013: The app places only recurring work; the rest waits in the bank

**Date:** 2026-11-19 · **Status:** Accepted

## Context

ADR-008 and ADR-009 have the server draft the whole week onto days when it opens: maintenance first, tasks with a due date by their date, then goal work by priority, all under the intensity cap. Writing up the planner slice showed what that costs. It is the slice with the most rules, and every guess it makes about which day a task belongs on is one the person may have to undo. For a first version used by one person, placing a task by hand is cheaper than undoing a wrong placement.

Some work has an obvious place, though. A fixed-day item has one right day. Repeating work like workouts only needs spreading across the week.

## Decision

- **The app places recurring work, and nothing else:**
  - a fixed-day recurring task goes on its day;
  - a building goal's weekly sessions and a flexible recurring item's tasks are spread evenly across the week (3 a week: Monday, Wednesday, Friday).
- **Everything else waits in the bank** for the person to place: tasks added by hand, a one-off goal's steps, tasks now due, and carry-overs.
- **The cap is a guide, not a rule.** Intensity still sets 3, 4 or 6 tasks a day, and Week shows a day over it as full (later made "once it reaches it": `flows.md`, decided Nov 19). The app never moves or refuses anything because of it, and changing intensity moves nothing.
- **When placement happens is unchanged from ADR-009,** except for carry-overs. Recurring work is placed when a week opens, and after that as it arrives (a new goal's sessions, a raised target, a new or changed recurring item), on days after today. Carry-overs go to the bank.
- **Smart placement can come later** as something the person asks for, such as a "suggest a plan" button. The bank-first design leaves room for it.

## Consequences

- The planner slice shrinks to the placement of recurring work and the full-day mark on the week's read. There is no due-date placement, no fitting under the cap, no taking turns between goals and no lifting work off days when intensity drops.
- Monday's Today holds recurring work and whatever the person placed. Placing the rest is a few taps on Sunday evening, on Next week, or as the week goes.
- The rules that keep Today still are unchanged: the app never writes to a task placed by hand, and after a week's first placement it writes only to days after today.
- "The bank holds more than the week can" is no longer worked out or suggested about. The bank is the person's list to place from, and nothing in it is late.
- ADR-008 still holds: what the app does place, it places on the server.

## Revisited 2026-12-09: re-plan on request

Accepted and built 2026-12-09 (API #77, spec `replan`; front end #123). From [design review round 1](../briefs/design-review-round-1.md), part E.

Planning a week shouldn't be a one-time button. When plans change, the person can ask the app to place its recurring work again. This is the first time the planner moves rows already on a day, and it does so only on request. It's the "something the person asks for" this ADR left room for. It adds no new placement rule.

- **What moves:** the app's own open goal sessions and flexible recurring tasks, not placed by hand, not on a fixed day and never carried over. That covers the ones on days still ahead and the ones in the bank (Jan, 2026-12-09). The bank holds what the person means to do that week, so recurring work waiting there is placed too.
- **What stays:** anything placed by hand, fixed-day tasks, done tasks, carry-overs, days already past, and everything else in the bank (tasks added by hand, a one-off goal's steps). Placing those would need a guess about their day, which is what this ADR set aside. It waits for smarter scheduling, if that's ever taken up.
- **Which days:** the current week from tomorrow, or from today if the person asks (today changes only because of them). Next week once it's open, all of it. After a mid-week wrap-up, the current week's days include the ones it left, so re-plan uses them (Jan, 2026-12-09, API #95): an early wrap-up must never leave days with nothing planned. Re-plan then spreads the goals' and items' work together, evenly, over the leftover days and the week after them, taking turns, so neither is left empty. New recurring work arriving still starts at Monday.
- **How:** `place`, as a week's opening uses it, over the tasks as if lifted. A task already on a day the rule picks stays, so the moves are as few as the rule allows. Nothing goes to the bank: if a group's task on a day would find no day, the whole group stays as it is.
- **Undo:** the answer lists the moves, and the phone sends them back while its toast shows. A row goes back only if it's still where the re-plan put it, open and not placed by hand. No table keeps re-plans.
- The app still never re-plans on its own, and never suggests it.

## Revisited 2026-12-04: new recurring work lands from today on

Built with API #70 (design review round 1, C1), noted here 2026-12-09. ADR-008 was revisited then; this ADR still said "days after today". Recurring work that arrives after a week's opening (a new goal's sessions, a raised target, a new, changed or resumed recurring item) is placed from today on, today included, at most one a day from each: the person just asked for it, so it's a change they made (product rule 4). The planner still never writes to a task placed by hand, and never moves what's on today otherwise.
