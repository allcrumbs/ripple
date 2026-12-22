<p align="center">
  <img src="docs/ripple-mark.svg" alt="" width="104">
</p>

<h1 align="center">Ripple</h1>

<p align="center">A simple, private period tracker. No account, no ads, no tracking.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Svelte-5-FF3E00?style=flat-square&logo=svelte&logoColor=white" alt="Svelte 5">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Go-1.26-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go 1.26">
  <img src="https://img.shields.io/badge/Expo-58-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo 58">
</p>

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/phone-home.png" alt="Home: 17 days until your period, and the month below" width="190"><br>See what is next</td>
    <td align="center" width="25%"><img src="docs/screenshots/phone-log.png" alt="Five days selected on the calendar, ready to save" width="190"><br>Drag to log</td>
    <td align="center" width="25%"><img src="docs/screenshots/phone-cycle.png" alt="The dates of each phase in this cycle" width="190"><br>This cycle</td>
    <td align="center" width="25%"><img src="docs/screenshots/phone-history.png" alt="Past periods, with a bar for each cycle" width="190"><br>Look back</td>
  </tr>
</table>

## What it does

- Logs a period with one drag across the calendar, or one tap on the day it starts
- Predicts the next period, likely ovulation and the luteal phase
- Learns from your last six cycles, and says when a date is a guess
- Puts two reminders in your calendar: the day before, and if it is late
- Shows past cycles, and writes a short summary to share with a doctor
- Exports your data to a file, and restores it
- Light and dark
- Works offline and installs as an app (from `https` or `localhost`)

Your data stays on your device. The server only sends the app's files.

Dates are estimates. Ripple is not a contraceptive.

<p align="center"><img src="docs/screenshots/laptop.png" alt="Ripple on a laptop, with the month beside the answer" width="760"></p>

<details>
<summary>Dark</summary>
<br>
<p align="center"><img src="docs/screenshots/phone-dark.png" alt="Home in the dark theme" width="300"></p>
</details>

## Not yet

- The full iPhone app. `mobile/` has a trial of Home and the calendar, with made-up periods. It saves nothing.
- Sharing with a partner. The screens are in `design/`.

## Run

You need [Nix](https://nixos.org/download/) with flakes.

```sh
nix run github:hjelpalabs/ripple   # http://127.0.0.1:8080
```

To open it from other devices on your network, add `-- -addr 0.0.0.0:8080`.

For the iPhone trial, install Expo Go on the phone, run this in a clone and scan the code with the camera:

```sh
nix develop -c just mobile
```

## Develop

```sh
nix develop      # Go, Node, just and Chromium
just dev         # live reload
just test        # every test, both apps
just audit       # UI checks. Set UICHECK=github:awalvie/uicheck if you have no copy beside this folder
nix fmt          # format Nix files
nix flake check  # check the format
```

| Path | What it is |
| --- | --- |
| `design/` | The design: one file for each screen, exported from the [canvas](https://claude.ai/artifact/19khFcXXgdnrjDxTCzWT35) |
| `web/` | The web app. `web/src/lib/` has the rules for days, periods and cycles, for both apps |
| `mobile/` | The iPhone app |
| `cmd/ripple/` | The server |
| `docs/design/DESIGN.md` | How it looks, and where it differs from the canvas |
| `docs/adr/` | Decisions |
| `GLOSSARY.md` | Words we use |

## Thanks

[Nunito](https://fonts.google.com/specimen/Nunito), the font.

## Licence

Not chosen yet.
