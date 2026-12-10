# Aspirations

Flow 1, and the Aspirations tab and aspiration page (`../screens/README.md`). A fresh user (`README.md`, "Running a file").

**Unit tests:** API `test_aspirations`, `test_aspirations_table`; front end `screens/Aspirations.test.tsx`, `domain/startStep.test.ts`, `screens/loading.test.tsx`, `screens/Aspiration.test.tsx`, `domain/aspiration.test.ts`, `domain/aspirations.test.ts`, `hooks/useAspiration.test.tsx`.

### ASP-01 An empty start
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "an empty tab has the start card, Keep life running and the gear, and no hint"
- **Do:** open the Aspirations tab.
- **Expect:** no aspiration cards; a card, "Start with what matters to you", with **Name your first aspiration**; Keep life running is a row; the gear is in the header. Nothing else asks to set anything up. (The footer hint, "In order of priority. The first comes first when goals compete for time. Add one with +.", shows once there's an aspiration.)

### ASP-02 Add an aspiration with a why
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "an aspiration saved with a why shows what is next, then its card"
- **Do:** tap **+**, the **Aspiration** tab. Name "Be fit", why "so I can keep skiing for decades". Save.
- **Expect:** under the fields: "Who you want to be, or what you want your life to have. You'll add goals under it next." Save is off until the name is filled. After saving, the sheet stays open on "**Be fit** is saved." and "Next, a goal: something you can measure on the way there.", with **Done** and **Add a goal for this**. Done closes it, and the tab shows a "Be fit" card with its why.

### ASP-03 Add a goal for this
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "Add a goal for this opens the goal types, then selects the new aspiration"
- **Do:** add an aspiration "Keep a calm home" with no why. On "**Keep a calm home** is saved.", tap **Add a goal for this**.
- **Expect:** the sheet switches to the Goal tab, showing only the three type cards. Pick **Building**: the "Keep a calm home" chip is selected under What's this for?. Close it without saving.

### ASP-04 Priority order
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "a new aspiration goes last, and moving it up puts it first"
- **Do:** look at the tab, then open "Keep a calm home".
- **Expect:** "Be fit" first, "Keep a calm home" second (a new one goes last). The page shows **Priority** "2nd of 2 aspirations" with move up and move down.

### ASP-05 Reorder
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "a new aspiration goes last, and moving it up puts it first"
- **Do:** on "Keep a calm home", move up. Go back.
- **Expect:** it now reads "1st of 2 aspirations", and the tab shows it first.

### ASP-06 Edit name and why
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "a why added in the edit sheet shows on the page and the card"
- **Do:** on its page, **Edit name and why**: add the why "so home feels restful". Save.
- **Expect:** the page and the tab card show the new why. The edit sheet ends with **Delete aspiration** (don't tap it).

### ASP-07 The aspiration page
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "the aspiration page has its way back, adds, priority, edit and retire, and no review"
- **Do:** open "Be fit".
- **Expect:** "‹ Aspirations", the name and why, **+ Add a goal for Be fit**, **+ Add recurring**, Priority, **Edit name and why** and **Retire**. No Review anywhere. The This week bar shows once the aspiration has a goal (ASP-08).

### ASP-08 Retire
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "retiring pauses its goals by default, takes their sessions off the week, and the page offers Bring back" (the goal is seeded, not added through the sheet; the history line's words are still for an agent)
- **Do:** first add a building goal under "Be fit" (Add sheet, Goal tab: building, "Be strong", "bench 175", Where are you now? "bench 145", 3 a week of "lifting sessions"). Back on "Be fit", tap **Retire**.
- **Expect:** the sheet leads with what the aspiration has seen (goals active, recurring items), then one choice, **Pause them** selected by default, or **Keep them going**. Confirm with Pause them. "Be fit" moves to **Retired (1)**, collapsed, on the tab. Nothing counts against anyone; no shame words.
- **Then:** "Be strong" is paused, and its sessions are gone from this week's days and bank (Week).

### ASP-09 A retired aspiration's page
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "retiring pauses its goals by default, takes their sessions off the week, and the page offers Bring back"
- **Do:** open Retired (1), then "Be fit".
- **Expect:** **Bring back** is offered; **+ Add a goal** and **+ Add recurring** don't show.

### ASP-10 Bring back
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "a retired aspiration comes back last, its goal still paused"
- **Do:** tap **Bring back**.
- **Expect:** "Be fit" is active again, last in priority. "Be strong" stays paused until resumed on its own page.

### ASP-11 Retire and keep them going
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "retired with Keep them going, its goal carries on under Other goals and is listed as kept" (from a goal never paused, not one resumed)
- **Do:** resume "Be strong" (its page, **Resume**). Retire "Be fit" again, choosing **Keep them going**.
- **Expect:** "Be strong" stays active and shows under **Other goals** on the tab. Its sessions stay on the week. On the retired "Be fit" page it's listed under **Kept going**.
- **Then:** bring "Be fit" back for later files' sake (each file has its own user, so this is tidiness only).

### ASP-12 Navigation follows the model
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "a goal row opens its goal and a card opens its aspiration, each back to the tab"
- **Do:** from the tab, tap a goal row on a card; then tap a card's body.
- **Expect:** a goal row goes straight to its goal page; the card opens the aspiration. Back from each returns where it came from.

### ASP-13 A new account's first step
- **Scripted:** `web-frontend/e2e/aspirations.spec.ts` › "a new account's first step leads from an aspiration to a goal, then gets out of the way" (not Loading: no screen opening blank on a slow read is still for an agent)
- **Do:** as a fresh user, before anything else, open Today, Week and the Aspirations tab. On Today, tap **Name your first aspiration**; name it "Be fit"; tap **Done**. Look at the three screens again. Then from the card, **Add a goal**, and save a building goal.
- **Expect:**
  - **Before:** Today shows the "Start with what matters to you" card above "Nothing planned today. The day is yours.", with no "0 of 0 done" and no bar. The Aspirations tab shows the same card. Week shows "Your weeks fill from your goals." with **Name your first aspiration ›**, and no counts line or bar. The card's button opens Add on the Aspiration tab, and so does **+**.
  - **After the aspiration:** each reads "Next: a goal for Be fit" (Week: **Add a goal ›**), and **Add a goal** opens Add on the Goal tab with "Be fit" selected.
  - **After the goal:** no card or line anywhere; Week's counts line is back.
  - **Loading:** no screen opens blank; if a read is slow, the heading and "Loading…" show.
