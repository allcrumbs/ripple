# CLAUDE.md

Design for Ripple, a simple period tracker. No build step, no code to run.

## Writing

Write simple English. Keep repo text short: only what a reader needs.

## Git

- Use Conventional Commits: imperative, lowercase, no trailing period, for example `feat(design): add partner screens`. Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `design`. The scope is the top-level folder.
- A commit message describes the change. Never quote or retell the chat.
- Work on a branch and open a pull request. Keep history linear: rebase, no merge commits.
- Commit or push only when the owner asks.

## Docs

- Keep `README.md` in step with the repo. Update it when folders, files or usage change.
- Update this file when the facts below change.

## Facts

- `design/`: export of the design canvas (https://claude.ai/artifact/19khFcXXgdnrjDxTCzWT35). Design on the canvas, then re-export. `canvas.json` holds the board layout and the notes under each screen. Each `.dc.html` file is one screen.
- Screen numbers: `S` is the owner's app, `P` is the partner view.
- Name: Ripple. Logo: the water circle (white round pool with two waves on pink).
- Tokens: font Nunito; pink #C2417A; plum #7A2450; ink #3D2233; blush #FFF4F8; ovulation teal #0B5F5D; luteal teal #2A9D94; late amber #FDE9C4 (never red); cards white, 24 px corners; touch targets at least 44 px; sheets blur the screen behind.
- Prediction: cycle length is the mean of the last 6 start gaps of 15 to 60 days (default 28); period length is the mean of finished periods (default 5); ovulation window is 3 days, centred 14 days before the next period.
- Reminders for the owner are two local notifications at 09:00: the day before the period, and 3 days after the expected start. Partner reminders are server pushes.
