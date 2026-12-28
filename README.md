# Invite Countdown

![Single file](https://img.shields.io/badge/single--file-HTML%2FCSS%2FJS-blue)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)

A single-file web tool that tracks invite redemption windows
(24 hours, 48 hours, or 7 days).

When you invite friends to a product where an invite only counts if the
friend redeems within a fixed window after joining, you need three times
per person: the midpoint follow-up, the pre-deadline nudge (deadline
minus 2 hours), and the deadline itself. This page computes all three
from one join time and the program's window.

**Live demo:** see the website link in this repository's About section
(GitHub Pages), or open `index.html` locally — everything runs in your
browser, nothing is uploaded.

## Screenshot

![Invite Countdown showing sample friends in urgent, follow-up due, pending and redeemed states](docs/screenshot.png)

*Sample data shown for illustration. The live demo starts empty, and
everything you add stays in your own browser's local storage.*

## Features

- Add a friend by nickname + join time + redemption window
  (24h / 48h / 7d), with quick presets
  (now, 1h ago, 3h ago, 12h ago, same time yesterday)
- Auto-computes the midpoint follow-up, the pre-deadline nudge
  (deadline minus 2 hours) and the deadline from a single join time;
  records saved before multi-window support default to 48h
- Status badges: pending / follow-up due / under 2 hours left /
  expired / redeemed
- Live countdown per person, sorted by nearest deadline
- One-click, copy-ready follow-up and pre-deadline reminder messages
  with the exact deadline filled in
- Mark friends redeemed, with a stats header
  (redeemed / pending / urgent)
- Optional browser notifications 2 hours before each deadline and
  at the deadline itself (while the page stays open); each alert
  fires once per person, and redeemed friends stay silent
- CSV export and a copyable summary
- Chinese / English UI toggle (top-right button); the choice is
  remembered, and dates, badges, reminder messages and CSV headers
  follow the selected language
- Data persists in `localStorage`; no backend, no accounts,
  no tracking

## How it works

1. Enter a friend's nickname, the time they joined, and the window.
2. The page derives the midpoint follow-up, the pre-deadline nudge and
   the deadline, with a live countdown sorted by nearest deadline.
3. Copy a ready-to-send reminder with the exact deadline filled in,
   mark friends redeemed as they confirm, and export CSV anytime.

## Quick start

- **Online:** open the GitHub Pages demo linked in the About section.
- **Local:** download `index.html` and open it in any modern browser.
  No install, no build step.

## Tech

Vanilla HTML/CSS/JavaScript in one file (~26 KB), `localStorage`
persistence, zero dependencies, no build step, no backend.

## Privacy

All data stays in your browser's local storage. The tool makes no
network requests and collects nothing.

## Roadmap

- AI-drafted reminders: use the Grok API to draft follow-up messages
  in the sender's tone, and Grok Build to develop the features above
  against this live tool

## Why I built it

I invited friends to a new AI assistant and had no way to see who had
actually redeemed. I built this in an evening to run the follow-ups
without missing anyone's 48-hour window.

## Author

Joseph Sun — GitHub [@sunzxingood](https://github.com/sunzxingood) · X [@sunzxingood](https://x.com/sunzxingood)

## License

MIT — see [LICENSE](LICENSE).
