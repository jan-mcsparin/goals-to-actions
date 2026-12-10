# On the phone

For Jan, on the iPhone, using the app for real. Two kinds of check: the ones only a real installed app can show (web-frontend #8, spec 008), and how it feels day to day, which no agent can judge.

**What it needs:** the app at an HTTPS address. A service worker and a passkey don't work on the laptop's Wi-Fi address (ADR-011), so these wait for hosting, or a local HTTPS address if that's decided first. Note anything that surprises, annoys or is missing, with the screen and what you expected; each becomes an issue.

## The installed app (web-frontend #8)

### PHONE-01 Install
Safari → Share → Add to Home Screen. The right name and icon; it opens standalone, with no Safari bars.

### PHONE-02 Sign in inside the installed app
On a fresh install: a one-time code, Add passkey (Face ID), then sign out and back in with Face ID, all inside the installed app.

### PHONE-03 Opens instantly
Close it from the app switcher and reopen. Today shows at once, before the network answers.

### PHONE-04 Opens offline
Airplane mode, reopen. The app opens on what's stored; check off a task, and it sends when you're back.

### PHONE-05 Comes back where it was
**Scripted:** `web-frontend/e2e/today.spec.ts` › "reopened, the app comes back on the day, the goal page and the view it was left on" (a new page in the same browser; a real restart is still for an agent)

Leave it on an opened day, a goal page and By goal; close it from the switcher; restart the phone; reopen. Each time it's where you left it.

### PHONE-06 Stays signed in
Over a few days away, closed and restarted, it never asks to sign in again.

### PHONE-07 Follows the date
Open in the background overnight; in the morning Today is the new day.

### PHONE-08 New versions arrive quietly
After a deploy, the next open uses the new version, with no prompt and no reload in the middle of use.

## How it feels

### FEEL-01 A morning
Open it, read the day, check things off. One tap each? Is the order right? Does free time read as yours?

### FEEL-02 Adding on the go
Add a task in a few seconds, from wherever you are in the app. Does the line saying where it went tell you enough?

### FEEL-03 Planning next week
On whatever day suits you, plan next week, place what's in the bank, wrap up. Is that a few taps, and does it feel optional? Does leaving it to the setting feel just as fine?

### FEEL-04 A week of real use
Real goals, real recurring items. After a week: does the plan match your life? Anything placed where you didn't want it, or missing? Anything that felt like nagging?

### FEEL-05 Reading it
Text size, tap targets, contrast in daylight; the tab bar and the Add sheet with the keyboard up.
