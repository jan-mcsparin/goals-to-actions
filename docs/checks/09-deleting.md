# Deleting and removing

Flow 7, "Deleting", and spec 038: Delete on everything, for mistakes; Not doing it on a task you added, a drop. A fresh user.

**Unit tests:** API `test_delete_task`, `test_delete_milestone`, `test_delete_goal`, `test_delete_aspiration`, `test_delete_item`, `test_deleted_rows`; front end `domain/deleting.test.ts`, `hooks/useDelete.test.tsx`.

**Setup:** aspiration "Be fit"; building goal "Be strong: bench 175" under it with one milestone and 3 sessions; recurring "Stretch", flexible twice a week, under "Be fit"; task "Call the dentist" on today; task "Pay rent" in the bank.

### DEL-01 Delete is always last, and asks once
- **Scripted:** `web-frontend/e2e/deleting.spec.ts` › "a task's Delete is its sheet's last choice, asks once with Cancel first, and takes it away", `web-frontend/e2e/deleting.spec.ts` › "deleting a recurring item takes its open tasks, and its done one stays" and `web-frontend/e2e/deleting.spec.ts` › "a goal goes with its sessions and says no undo; an aspiration goes and leaves its goals and items" (each sheet's Delete last, Cancel first, no undo only on a goal)
- **Expect:** on every sheet below, Delete is the last choice, in plain text. Each asks once in a sheet that says what goes with it (naming the thing, except a milestone's), and puts **Cancel** first. Only a goal's adds "There's no undo."

### DEL-02 A task on a day
- **Scripted:** `web-frontend/e2e/deleting.spec.ts` › "a task's Delete is its sheet's last choice, asks once with Cancel first, and takes it away"
- **Do:** tap "Call the dentist" → **Delete (made by mistake)** at the end of its sheet.
- **Expect:** "Delete “Call the dentist”? It goes as if it was never made." Cancel: nothing changes. Confirm: gone from Today and Week.

### DEL-03 A task in the bank
- **Scripted:** `web-frontend/e2e/deleting.spec.ts` › "a task's Delete is its sheet's last choice, asks once with Cancel first, and takes it away"
- **Do:** Week, tap "Pay rent" → **Delete (made by mistake)** at the end of the sheet.
- **Expect:** asks once; gone from the bank.

### DEL-04 A milestone
- **Scripted:** `web-frontend/e2e/milestones.spec.ts` › "Delete milestone asks once, Cancel first, and the count follows"
- **Do:** the milestone's row → **Delete milestone**.
- **Expect:** "Delete this milestone? Its check-ins go with it."; gone from the timeline.

### DEL-05 A recurring item
- **Scripted:** `web-frontend/e2e/deleting.spec.ts` › "deleting a recurring item takes its open tasks, and its done one stays"
- **Do:** check off one "Stretch" task first. Then "Stretch"'s edit sheet → **Delete**.
- **Expect:** "Delete “Stretch”? Its open tasks go with it; the ones done stay in your history." Its open tasks leave the week; the done one stays on its day.

### DEL-06 A goal
- **Scripted:** `web-frontend/e2e/deleting.spec.ts` › "a goal goes with its sessions and says no undo; an aspiration goes and leaves its goals and items"
- **Do:** "Be strong" → **Delete goal**.
- **Expect:** "Delete “Be strong”? Its tasks, milestones and check-ins go with it. There's no undo." Confirmed, it goes back to where the goal was opened from, and its sessions are gone from the week.

### DEL-07 An aspiration
- **Scripted:** `web-frontend/e2e/deleting.spec.ts` › "a goal goes with its sessions and says no undo; an aspiration goes and leaves its goals and items"
- **Do:** add a goal and a recurring item under "Be fit" again. "Be fit" → Edit name and why → **Delete aspiration**.
- **Expect:** "Delete “Be fit”? Its goals and recurring items stay, with no aspiration." Confirmed, it lands on the Aspirations tab; the goal is under Other goals and the item on Keep life running.

### DEL-08 Delete needs a connection
- **Scripted:** `web-frontend/e2e/deleting.spec.ts` › "a delete offline changes nothing and says it couldn’t"
- **Do:** go offline (DevTools), try a delete.
- **Expect:** nothing changes, and "Couldn't delete that. Try again." shows.

### DEL-09 Not doing it is a drop, not a delete
- **Scripted:** `web-frontend/e2e/deleting.spec.ts` › "Not doing it, just above Delete, drops a task and keeps it in history; offline it fails as Delete does" (that it stays in history is the API's: the week no longer lists it)
- **Do:** add "Dentist cleaning" On a day 3 days ahead. Its sheet → **Not doing it**, just above Delete.
- **Expect:** "Not doing “Dentist cleaning”? It stays in your history, and nothing counts against you.", **Cancel** then **Not doing it**. Gone from its day. Offline, it fails as Delete does: "Couldn't remove that. Try again."

### DEL-10 No Delete on what the app made
- **Scripted:** `web-frontend/e2e/deleting.spec.ts` › "a goal session and a recurring task offer Not this time, never Delete"
- **Do:** open the sheet of a goal session and of a recurring task.
- **Expect:** no Delete (made by mistake); **Not this time** in its place.
