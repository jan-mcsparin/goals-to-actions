# Design prototypes

Snapshots of the click-through prototype that design briefs were written against. They are a **reference for what to build, not code to port**: the data is fake, the logic is written for the click-through, and the real app's rules live in `docs/product-rules.md`, the ADRs and the briefs. **Where a snapshot and its brief differ, the brief wins.**

| Snapshot | Brief | Taken |
| --- | --- | --- |
| `round-1.dc.html` | `docs/briefs/design-review-round-1.md` and `docs/briefs/plan-next-week-any-day.md` | 2026-12-04 |

Screenshots for each round are in `docs/screens/<round>/`.

The live prototype is a private claude.ai design canvas ("Goals to Actions prototype"). A snapshot is replaced, not edited, when a new brief is written.

## How to read a snapshot

It's one HTML file in a templating format used by the design canvas. It doesn't run on its own.

- **The markup (top half)** is every screen and sheet, inside `<sc-if value="{{…}}">` blocks. Section comments name them: `SIGN IN`, `TODAY`, `WEEK`, `DAY`, `COMING UP`, `ASPIRATIONS TAB`, `ASPIRATION PAGE`, `GOAL DETAIL`, `SETTINGS`, `ADD SHEET`, `TASK SHEET`, `EDIT GOAL SHEET`, `MILESTONE / STEP SHEET`, `RE-PLAN SHEET`, `WRAP UP SHEET`, `SIGN OUT SHEET`.
  - `{{name}}` is a value from the script; `<sc-for list="{{x}}" as="y">` repeats; `onClick="{{fn}}"` is the handler.
  - Visible text, labels, button names and `aria-label`s are the designed copy. Use them as written.
  - Inline styles and the `<style>` block give sizes, spacing and colours (green `#2f6f4f`; fullness blues `#1E4E8C`, `#4F86C6`, `#A9C5E8`).
- **The script (bottom, `class Component`)** is the behaviour. `renderVals()` builds every screen from `this.state`. Useful parts:
  - `taskRow`, and the `// ---------- Task sheet` section: the task sheet (brief part A), including Not this time, Not doing it, Delete, Swap, fixed-day items (`isFixed`) and steps (`isStep`, `moveStep`).
  - `nextOf` / `nextIdx`, `// ---------- Editing a goal and its milestones`, `byDate`, and the `ge` / `me` objects: brief part B (Next stays on a not-yet milestone; check in on Next only; date order with undated milestones placed by hand). The goal object's `steps` is a one-off goal's page.
  - `blankAdd`, `openAdd`, `start`, and `// ---------- Add sheet`: brief part C (which tab Add opens on from each page; per-type goal forms; one-a-day placement in `saveGoal`).
  - `planNext` and `wrap`: brief part D.
  - `replanWeek`: brief part E. **Illustrative only:** the real re-plan runs the planner's existing placement again; don't port this function's rule.
- **Fake data:** `seed()` (Jan's tasks; "today" is Saturday Nov 21, 2026, day 5 of the week starting Nov 16), `MARKS`, `GOALS`, `ASP`, `fixedOn`, `FIXED`. "Plan the ski trip" is the one-off example; its steps are tasks in `seed()`. A new account (`fresh: true`) starts empty.
- **Placeholders:** anything that calls `say(...)` or shows "works as it does in the app" isn't part of the design (for example the Recurring tab of Add, and Retire).
