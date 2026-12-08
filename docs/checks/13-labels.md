# Labels

Every field says what it is, out loud as on screen: a screen reader names each control by the label you can see (web-frontend #122, design review round 1, L9). Read the accessibility tree (`take_snapshot`) with each sheet open.

**Unit tests:** `web-frontend/src/test/labels.ts` (`unlabelledControls`) runs in the Add sheet's, the sheets', Settings' and Sign in's tests; this run checks the same in the real app.

**Named on purpose without a visible label:** the task sheet's name field (it is the sheet's title) and the "at / by" choice beside Time (optional) (it shows its choice). Groups of buttons (Repeats, Kind of goal) are named by each button's text.

### LABEL-01 Every field is named by its visible label
**Do:** at 390 × 844, open each in turn and take a snapshot:
- Add: the Task tab with each When (On today, In the bank, On a day); the Goal tab as Building with Amount, as Quitting and as One-off, with + New aspiration chosen; the Aspiration tab; the Recurring tab, Fixed day and Flexible.
- After saving an aspiration, a building goal with a milestone, and a task: the task's sheet; Edit goal; the aspiration's Edit name and why, and Retire; the milestone's sheet and Check in (then Not yet, and Move the date and Adjust the milestone from the card); Settings.

**Expect:** every textbox, combobox, spinbutton, radio and date field in the tree has a name, and the name is the text of its label on screen: "What's this for?", "Under an aspiration (optional)", "For a goal (optional)", "Name", "Aspiration name", "Urge (optional)" and the rest. None is named by its placeholder ("Be fit", "Take out the trash") or by the choice it shows. The two above are the only exceptions.
