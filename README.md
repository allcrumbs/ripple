# Ripple

A very simple period tracker. Log a period by dragging across days in a calendar. Ripple predicts the next period, the ovulation window and the luteal phase. It sends two reminders only. The owner can share the phase wheel with a partner.

This repository holds the design. There is no app code yet.

## Contents

| Path | What it is |
| --- | --- |
| `design/*.dc.html` | One file per screen or board (35 in all) |
| `design/canvas.json` | Board layout and the notes under each screen (backend, rules) |
| `CLAUDE.md` | Working rules for Claude Code |

## Screens

- **Onboarding:** S1 splash, S2 welcome, S3 usual lengths, S4 last period, S5 allow reminders.
- **Home and its states:** S6 home (the interactive file is `Main.dc.html`), S6a to S6e, S7 day selected, S7b drag, S8 remove, S8b undo.
- **Settings and reminders:** S9 settings, S9b and S9c sign-in, S9d enter code, S10 history, S11 and S12 reminders.
- **Partner sharing:** S13 to S16 for the owner, P1 to P5 for the partner.
- **Reference:** style guide, user journey, logo options.

## How to view

The files are design components for the design canvas. Open the live canvas: https://claude.ai/artifact/19khFcXXgdnrjDxTCzWT35. The files here are an export and do not run on their own.

## Workflow

Design on the canvas, then re-export into `design/`. See `CLAUDE.md` for commit rules.
