# Brief: plan next week on any day

**Status:** from claude.ai, 2026-12-04. Issues made 2026-12-04: API [#76](https://github.com/jan-mcsparin/goals-to-actions-api/issues/76) (plan next week), front end [#118](https://github.com/jan-mcsparin/goals-to-actions-web-frontend/issues/118) (Week, wrap up, setting). Specs drafted 2026-12-04: API [`plan-next-week`](../../api/specs/plan-next-week.md), front end [118](../../web-frontend/specs/118-plan-next-week.md). ADR-009 revisited 2026-12-04. API built 2026-12-07 (#76); front end built 2026-12-07 (#118).
**Changes:** ADR-009 (the week opens Sunday at 6 p.m.; revisited 2026-12-04) and product rules 1 and 5.
**Screens:** part D of `design-review-round-1.md`, and the "Goals to Actions prototype" canvas.

## What and why

Today next week opens at one fixed moment, Sunday at 6 p.m., and only from then can you see its recurring work or wrap up this week. That moment fits some weeks and not others: some weeks Jan wants to settle next week on Friday and forget about it for the weekend, sometimes Sunday at 11 a.m., sometimes Sunday night. Seeing next week also shapes this one: if cleaning the fish tank is on next Tuesday, it doesn't need doing this week.

A fixed time is a gate. Planning once and leaving it is calming; being made to plan at a set time when it doesn't fit is stressful. A setting doesn't fix it either, because the right time changes from week to week.

**Principle (new):** a time in the app is a default, never a gate. The app plans once by default and never re-plans on its own, but the person can do things whenever they choose. Prompts stay timed (the no-nagging rules); capabilities don't.

## What the person can do

1. **Plan next week, any day.** Week shows "Plan next week" on any day of the current week. Tapping it opens next week: its recurring work is placed (the same draft as today's Sunday opening) and the person can arrange it. This week keeps running unchanged; planning next week does not wrap this week up.
2. **Do nothing and it still happens.** If the person never taps it, next week opens on its own at the first visit on or after the start of the week (Monday). Nothing appears or asks for attention on Sunday evening. (Today's Sunday 6 p.m. opening goes away.)
3. **Wrap up this week when they choose.** Wrapping up stays separate from planning. It's available once next week is open, and is never asked for. If nobody wraps up, the week closes on its own as now.
4. **Optional setting:** "If I haven't planned next week, plan it" (default: when the week starts, Monday). Most people never touch it.

## Rules

- **An early draft stays current until the person touches it.** If next week was opened on Tuesday and a recurring item is added or a target changes on Thursday, next week picks up the change. Anything placed by hand stays put (rule 6).
- **Carry-overs still arrive when this week closes.** Planning on Tuesday can't know what will be left undone, so next week can get fuller after it was planned. They go to the bank, as now (ADR-013). This is intended: it's how life works, and a gentle reason to finish what's planned this week. Only tasks added by hand and fixed-day items carry over; weekly-target sessions and flexible recurring items lapse, so a skipped workout never overloads next week.
- **Make it visible, never a scold.** When carry-overs land in a week that was already planned, the bank says so plainly ("3 carried over from last week"). Week can show what's left this week as a plain count, never a prompt. It shows in next week's counts too, and is never framed as a warning ("you'll have a full week").
- **Two weeks open at once** already happens from Sunday evening to the close (ADR-009). This brief widens that window to any day. Pausing a goal, adding a task, and changing a recurring item must act on both weeks, as they already should.
- **Today only changes because of something you did.** Unchanged: opening next week early never touches today or the rest of this week.

## Suggested work

API:
1. Let next week open on request (any day of the current week), reusing the Sunday opening's draft. Drop the Sunday 6 p.m. trigger; open on the first request in the new week if not opened yet.
2. Keep an opened-but-not-current week in step with changes to recurring items, targets and pauses, without moving hand placements.
3. Optional: the per-user "open next week on" time.

Front end:
1. "Plan next week" on Week only (not Coming up or Today, so nothing prompts); once planned, it becomes "Next week ›".
2. Wrap up visible on Week whenever next week is open, with its current confirmation.
3. Settings: the optional time, under Week starts.

## Decided

- **Wrapping up mid-week** (leaving on a trip Thursday): decided by Jan, 2026-12-04. Yes, once next week is open. What carries over goes to next week's bank as usual, and the leftover days of the old week keep only what the person puts there.

## Related, from the 2026-12-04 design review

- C1: the planner places two of the same goal session or recurring item on one day when a week opens mid-week. Opening early makes that case rarer but doesn't fix it.
- M8: a recurring item under an aspiration counts as "upkeep", but product rules say it's planned as goal work.
