# 5572 Scouting

**The offline-first match scouting app for FRC Team 5572, The Rosbots.**

[![Live site](https://img.shields.io/badge/live-scouting.frc5572.org-961409)](https://scouting.frc5572.org)
![Version](https://img.shields.io/badge/version-3.004-961409)
![PWA](https://img.shields.io/badge/PWA-offline%20ready-343a40)
![No build step](https://img.shields.io/badge/build-none-brightgreen)

5572 Scouting is a Progressive Web App (PWA) that scouters install on their phones straight from the browser. You don't need the App Store, the Play Store, or a developer account. Once it's installed, the whole app runs with **no Wi-Fi or cell signal**. Each finished match report becomes a QR code, and the scouting lead scans it into the team's Google Sheet for analysis.

The team built it for competition venues where the network is overloaded or missing, so collecting data never depends on a connection.

---

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Installing on a Phone](#installing-on-a-phone)
- [Importing Data into Google Sheets](#importing-data-into-google-sheets)
- [Data Schema](#data-schema)
- [Maintaining the App](#maintaining-the-app)
- [Updating Match Data (Optional)](#updating-match-data-optional)
- [Adapting for a New Season](#adapting-for-a-new-season)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Terms of Use](#terms-of-use)

---

## Features

- **Works with no connection.** A service worker precaches the app (HTML, CSS, JS, icons, and match data), so it loads instantly even in airplane mode.
- **Installable on any phone.** It's added from Safari or Chrome with "Add to Home Screen" and opens full-screen like a native app.
- **QR code export.** Submitting generates the QR code on the device right away. No network round trip is needed.
- **Google Sheets import in one paste.** The QR code holds a ready-made `SPLIT` formula, so pasting it into one cell fills a whole row.
- **Optional background sync.** If the phone happens to be online, the entry is also sent to the Google Form quietly. Nothing waits on that request, and nothing breaks if it fails.
- **Optional team suggestions.** If a match schedule is loaded, the team-number field suggests the six robots in that match. Otherwise scouters type the team number in, which is how the team normally runs it (see [Updating Match Data](#updating-match-data-optional)).
- **Made for fast scouting.** The scout's name and lanyard number carry over between submissions, the match number goes up automatically, answered fields are highlighted, and fuel counts have +/− buttons.
- **Online/offline indicators.** An offline badge confirms QR export still works, and a version badge shows which build the phone is running.
- **No build step.** It's plain HTML, CSS, and JavaScript with vendored libraries. There's nothing to compile or install.

---

## How It Works

```mermaid
flowchart LR
    A[Scouter's phone<br/>fills out form offline] -->|Submit| B[QR code generated<br/>on device]
    B -->|Scanned at pit / stands| C[Scouting lead's laptop]
    C -->|Paste into column A| D[(Google Sheet<br/>data + visualizations)]
    A -.->|Best-effort, only if online| E[Google Form]
    E -.-> D
```

1. **Before the event,** scouters open the site once while they have internet and install it. The service worker caches everything it needs.
2. **During matches,** each scouter watches one robot, enters its team number, and fills out the Pre-Match, Auto, Teleop, and Post-Game sections.
3. **On submit,** the app builds the QR code locally and resets for the next match.
4. **The scouting lead scans each QR code** and pastes the result into the Google Sheet, where the data is analyzed for match strategy and alliance selection.

The QR code **is** the transfer mechanism. Nothing has to reach the internet when the data is collected.

---

## Repository Structure

```
Scouting-Website/
├── index.html                  # The whole app: form, About page, QR modal, and logic
├── sw.js                       # Service worker: offline caching and version source of truth
├── manifest.json               # PWA manifest: name, colors, icons, display mode
├── match-data.js               # Optional match schedules (window.MATCH_DATA); empty by default
├── CNAME                       # Custom domain for GitHub Pages (scouting.frc5572.org)
├── icons/
│   ├── icon-192.png            # Android / Chrome install icon
│   ├── icon-512.png            # Large / splash icon
│   └── apple-touch-icon.png    # iOS home-screen icon
├── vendor/
│   ├── bootstrap.min.css       # Bootstrap, bundled locally for offline use
│   └── qrcode.min.js           # QRCode.js, bundled locally for offline use
└── .github/
    ├── CODEOWNERS              # @Frc5572/Scouting reviews all changes
    └── workflows/
        └── update-match-data.yml   # Optional: pulls match schedules from The Blue Alliance
```

---

## Getting Started

### Prerequisites

- A modern browser (Safari on iOS, Chrome on Android or desktop)
- HTTPS hosting for production. Service workers only run on HTTPS or `localhost`.

### Run Locally

Service workers won't register from a `file://` URL, so serve the folder over HTTP:

```bash
git clone https://github.com/Frc5572/Scouting-Website.git
cd Scouting-Website
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

> **Testing on phones without internet:** Host the site from a laptop as shown above and have phones on the same local network open `http://<laptop-ip>:8000`. Note that service worker installation needs HTTPS on any address other than `localhost`, so full offline install only works from the hosted site.

### Deploy

The site is hosted on **GitHub Pages** at **<https://scouting.frc5572.org>** (set in `CNAME`).

1. Push your changes to the deployed branch.
2. In the repository, go to **Settings → Pages** and confirm the source branch and folder.
3. **Bump the version in `sw.js`** (see [Maintaining the App](#maintaining-the-app)). If you skip this, phones will keep running the old version.

---

## Installing on a Phone

Each scouter only has to do this **once**, while connected to the internet.

**iPhone (Safari)**

1. Open <https://scouting.frc5572.org> in **Safari**. Other iOS browsers won't install it.
2. Tap the **Share** icon (square with an arrow).
3. Tap **Add to Home Screen**, then **Add**.

**Android (Chrome)**

1. Open <https://scouting.frc5572.org> in **Chrome**.
2. Tap the **⋮** menu.
3. Tap **Install app** or **Add to Home screen**, then confirm.

The app opens full-screen from the home-screen icon and works in airplane mode.

---

## Importing Data into Google Sheets

1. Scan the scouter's QR code with any QR scanner app or a webcam scanner on the laptop.
2. Copy the decoded text. It starts with `=SPLIT(`.
3. Click the next empty cell in **column A** of the data sheet and paste.
4. The formula spreads the entry across 34 columns.

Fields are separated with `|`. Any `|` a scouter types is replaced with a space, and double quotes are escaped, so free-text comments can't break the formula.

> **Tip:** To keep the values but drop the formula, copy the filled row and use **Paste special → Values only**.

---

## Data Schema

Each QR code encodes **34 fields in this order**. The Google Sheet's columns have to match it.

| # | Field | Source | # | Field | Source |
|---|-------|--------|---|-------|--------|
| 1 | Timestamp | Auto-generated | 18 | Teleop Passed Cycles | *Reserved (blank)* |
| 2 | Scout Name | Pre-Match | 19 | Teleop Climb | Teleop |
| 3 | Lanyard Number | Pre-Match | 20 | Teleop Climb Location | Teleop |
| 4 | Match Number | Pre-Match | 21 | Shooting Accuracy | Teleop |
| 5 | Team Number | Pre-Match | 22 | Role (Hub Active) | Post-Game |
| 6 | Robot Attendance | Pre-Match | 23 | Role (Hub Inactive) | Post-Game |
| 7 | Starting Location | Pre-Match | 24 | Fuel Intake Method | Post-Game |
| 8 | Exited Starting Line | Auto | 25 | Scoring Method | Post-Game |
| 9 | Auto Fuel Scored | Auto | 26 | Driving (1–5) | Post-Game |
| 10 | Auto Scored Cycles | *Reserved (blank)* | 27 | Defense (1–5) | Post-Game |
| 11 | Auto Fuel Passed | Auto | 28 | Can Go Under Trench | Post-Game |
| 12 | Auto Passed Cycles | *Reserved (blank)* | 29 | Can Go Over Bump | Post-Game |
| 13 | Auto Climb | Auto | 30 | Tipped Over | Post-Game |
| 14 | Auto Climb Location | Auto | 31 | Got Beached | Post-Game |
| 15 | Teleop Fuel Scored | Teleop | 32 | Passing Accuracy | Teleop |
| 16 | Teleop Scored Cycles | *Reserved (blank)* | 33 | Comments (≤200 chars) | Post-Game |
| 17 | Teleop Fuel Passed | Teleop | 34 | Password | Pre-Match |

The reserved columns are left blank on purpose. They keep the layout lined up with the existing sheet.

To change the schema, edit the `fields` array in `buildQRData()` in `index.html` **and** update the sheet's columns to match.

---

## Maintaining the App

### Always Bump the Version

The browser checks for updates by comparing `sw.js` **byte for byte**. If you change `index.html` (or any other file) and leave `sw.js` alone, installed phones will keep serving the old cached copy forever, even when they're online.

**Every time you push a change, bump the version at the top of `sw.js`:**

```js
const CACHE_NAME = "rosbots-5572-scouting-v3.004";  // → v3.005
```

The version badge at the top of the app reads this value directly from `sw.js`, so it's the only place you need to change it. Keep the `rosbots-5572-scouting-vX.XXX` format, or the badge will show `v?`.

When a phone gets the new service worker, the app reloads itself automatically so scouters see the update.

### Adding New Files

Any new file the app needs offline (images, scripts, styles) has to be added to the `PRECACHE_URLS` list in `sw.js`. Files that aren't on the list won't be available without a connection.

### External Resources

The logos, field-layout images, and game video are loaded from external hosts (ibb.co and YouTube). They show up when the phone is online and are skipped quietly when it isn't. The form still works either way. To make them available offline, save them into the repo and add them to `PRECACHE_URLS`.

---

## Updating Match Data (Optional)

> **This step is optional and isn't part of the normal event workflow.** Qualification schedules are usually posted the day of the event, when the team is already at the venue with a poor connection. Scouters can't reliably download an updated version of the app there, so `match-data.js` is left empty and scouters type team numbers in by hand. Mistyped team numbers can be caught later in the Google Sheet.

If you do have the schedule ahead of time and a reliable connection, the **Update Match Data from The Blue Alliance** workflow can fill `match-data.js` so the team-number field suggests the robots in each match.

### One-Time Setup

1. Get a read API key from your [The Blue Alliance account page](https://www.thebluealliance.com/account).
2. In the repository, go to **Settings → Secrets and variables → Actions** and add a secret named `TBA_API_KEY`.

### Running the Update

1. Go to the **Actions** tab and choose **Update Match Data from The Blue Alliance**.
2. Click **Run workflow** and enter the event key (for example, `2026txsan`).
3. The workflow fetches the qualification matches, merges them into `match-data.js`, and commits the result.
4. **Bump the version in `sw.js`** so installed phones pick up the new schedule.

Data from earlier events stays in the file, keyed by event code:

```js
window.MATCH_DATA = {
  "2026txsan": {
    "1": [
      { "key": "frc5572", "number": "5572", "alliance": "blue" },
      ...
    ]
  }
};
```

The app reads the event set by `DEFAULT_EVENT_KEY` in `index.html`. If a match isn't in the data, or the file is empty, the team-number field works as a plain text box.

Phones only get the new schedule after they download the updated app while online, so this only helps if scouters can open the app with a connection after the workflow runs.

---

## Adapting for a New Season

Each season, update these parts of `index.html`:

| What | Where |
|------|-------|
| Event name and key | The "Event" fieldset and `DEFAULT_EVENT_KEY` |
| Scout roster | The `<select id="name">` options |
| Game-specific questions | The Auto, Teleop, and Post-Game sections |
| QR field order | The `fields` array in `buildQRData()` |
| Google Form field IDs | The `name="entry.XXXXXXX"` attributes, if you use background sync |
| Field and climb diagrams | The `<img class="field-image">` sources |
| Game overview video | The `<iframe>` in the video section |
| About page stats | The `.stat-card` values |

Then update the Google Sheet columns to match the new schema and **bump the version in `sw.js`**.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Phones aren't showing my latest changes | Bump `CACHE_NAME` in `sw.js` and push. Have scouters open the app once while online. |
| Version badge shows `v?` | `CACHE_NAME` no longer matches the `rosbots-5572-scouting-vX.XXX` pattern. |
| Team number field gives no suggestions | That's expected. `match-data.js` is empty by default, so scouters type the number in. Suggestions only appear if you've run the [optional workflow](#updating-match-data-optional). |
| App won't install on iPhone | It has to be opened in Safari over HTTPS. |
| Pasted QR text stays as plain text | Make sure the copied text starts with `=` and is pasted into one cell, not the formula bar of a cell that's already filled. |
| Logos or video missing at the venue | That's expected offline. They load from external hosts. |
| Optional workflow fails | Check that the `TBA_API_KEY` secret is set and the event key is valid. |

---

## Contributing

All changes are reviewed by the **@Frc5572/Scouting** team (see `.github/CODEOWNERS`).

1. Create a branch for your change.
2. Test locally with `python3 -m http.server`.
3. **Bump the version in `sw.js`.**
4. If you changed the QR fields, update the [Data Schema](#data-schema) table and the Google Sheet.
5. Open a pull request with a short description of what changed and why.

---

## Terms of Use

Other teams are welcome to learn from and adapt this scouting system. **Please give credit to FRC Team 5572, The Rosbots, where it's appropriate.**

---

<p align="center">
  Built by the <strong>FRC Team 5572 Rosbots</strong> scouting team
</p>
