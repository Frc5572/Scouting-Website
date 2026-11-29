# 5572 Scouting

**An offline-first scouting app and Google Sheets analytics system for FRC Team 5572, The Rosbots.**

[![Live app](https://img.shields.io/badge/live-scouting.frc5572.org-961409)](https://scouting.frc5572.org)
![PWA](https://img.shields.io/badge/PWA-works%20offline-343a40)
![Google Sheets](https://img.shields.io/badge/analysis-Google%20Sheets%20%2B%20Apps%20Script-0F9D58)
![No build step](https://img.shields.io/badge/build-none-brightgreen)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**1,768+ robot-matches scouted** · **20 scouts** · **Used by other FRC teams** · **[Documented on Chief Delphi](https://www.chiefdelphi.com/t/frc-5572-scouting-system-data-and-strategy-overview-2026/519045)**

Scouts record every robot in every match on their phones, with no internet needed. Each report becomes a QR code that pastes into a Google Sheet in one step. The sheet turns that raw data into team rankings, scoring odds, and dashboards the team uses for match strategy and alliance selection.

<p align="center">
  <img src="docs/images/app-form.png" alt="Scouting form on a phone" width="240">
  &nbsp;&nbsp;
  <img src="docs/images/app-qr-export.png" alt="QR code export after submitting" width="240">
</p>
<p align="center"><em>The scouting form (left) and the QR code it creates on submit (right), both working in airplane mode.</em></p>

**Links:** [Live app](https://scouting.frc5572.org) · [Chief Delphi write-up](https://www.chiefdelphi.com/t/frc-5572-scouting-system-data-and-strategy-overview-2026/519045) · [Sample analysis workbook](https://docs.google.com/spreadsheets/d/1sPNwj-m0IOaSf8M8xfv1pg5dpSF5GQ5KrUr_-SHD5zM/edit?gid=1997457660#gid=1997457660) · [Documentation](#documentation)

---

## Contents

- [My Role](#my-role)
- [The Problem](#the-problem)
- [How It Works](#how-it-works)
- [Design Decisions](#design-decisions)
- [From Data to Decisions](#from-data-to-decisions)
- [Tech Stack](#tech-stack)
- [Documentation](#documentation)
- [Credits and License](#credits-and-license)

---

## My Role

I'm Cole Roberts, Scouting and Strategy Lead for FRC Team 5572. I designed and built the whole system:

- **The app:** the scouting form, offline support (service worker, manifest, bundled libraries), QR code export, and background sync to Google Forms
- **The data pipeline:** the 34-field format that carries each report from a phone to the sheet in one paste
- **The analysis workbook:** formulas, dashboards, and the RAV rating, plus Google Apps Script that pulls official scores and rankings from The Blue Alliance
- **The scouting team:** I lead and train the 20 scouts who use it at events

All commits in this repository are mine. The custom domain was set up by Alex Resnick.

---

## The Problem

FRC teams pick alliance partners for the playoffs based on how each robot performs. The official results only show alliance totals, three robots combined, so a team needs its own data to know what each robot actually contributes.

Collecting that data at a competition is hard:

- **Venue internet is unreliable.** Thousands of people share the same Wi-Fi and cell towers, so online forms fail or lose data.
- **Data has to move fast.** Strategy decisions happen between matches, sometimes minutes apart.
- **It has to be free and easy.** Scouts use their own phones, and the team has no budget for apps or servers.

---

## How It Works

```mermaid
flowchart LR
    A[Scout's phone<br/>fills out form offline] -->|Submit| B[QR code generated<br/>on the phone]
    B -->|Scanned by lead| C[Paste into<br/>Google Sheet]
    C --> D[(Analysis workbook<br/>RAV, odds, dashboards)]
    E[The Blue Alliance API] -->|Apps Script| D
    D --> F[Match strategy and<br/>alliance selection]
    A -.->|Background sync,<br/>only if online| G[Google Form]
```

1. Scouts install the app once from the browser. After that it runs with no connection.
2. Each scout watches one robot per match and fills out the form.
3. Submitting creates a QR code on the phone right away.
4. The scouting lead scans each code and pastes it into the sheet, which fills a whole row.
5. The workbook updates its rankings, odds, and dashboards automatically.

---

## Design Decisions

| Decision | Why |
|----------|-----|
| **Offline-first web app (PWA)** | A service worker caches the whole app, so it loads and works in airplane mode. Scouts install it from the browser, with no app store, developer account, or review process. |
| **QR codes instead of the network** | Data moves from phone to laptop through the camera, so a dead connection can't lose a report. |
| **QR holds a ready-made `SPLIT` formula** | One paste fills all 34 columns. The lead doesn't need special software, and the text is escaped so comments can't break the formula. |
| **Background sync is best-effort only** | If a phone happens to be online, it also sends the entry to a Google Form. Nothing waits on that request, so a slow network never blocks a scout. |
| **Team numbers typed by hand** | Match schedules are posted the day of the event, when phones can't reliably download updates. Typos are caught later in the sheet. |
| **One place to set the version** | The app version lives only in `sw.js`. Changing it pushes the update to every phone, and the version badge reads it from there. |
| **Google Sheets as the backend** | It's free, the whole team already knows it, and formulas recalculate the moment a row is pasted in. |

---

## From Data to Decisions

<p align="center">
  <img src="docs/images/team-dashboard.png" alt="Individual team dashboard in Google Sheets" width="900">
</p>
<p align="center"><em>Individual team dashboard: averages, RAV rating, scoring odds, and per-match trends for any team picked from the dropdown.</em></p>

### RAV Rating

A plain average treats a team's first match the same as its last. RAV (my own rating) mixes several views of a team's scoring so that teams improving during the event rise, and teams falling off drop:

```math
\text{RAV} = 0.20\,S_{\text{last}} + 0.25\,\bar{S}_{\text{all}} + 0.35\,\bar{S}_{\text{last 3}} + 0.20\,\bar{S}_{\text{best 3}}
```

where $S_{\text{last}}$ is the most recent match score, and $\bar{S}_{\text{all}}$, $\bar{S}_{\text{last 3}}$, and $\bar{S}_{\text{best 3}}$ are the averages over all matches, the last three matches, and the three best matches. The weights add up to 1, so RAV stays on the same points scale as a normal average.

**Example (The Rosbots at the 2026 Cap City event):** a plain average of 82.1 points, but a RAV of about 98.7, because the latest and best matches were much stronger:

```math
0.20(119) + 0.25(82.1) + 0.35(81) + 0.20(129.7) \approx 98.6
```

(The dashboard shows 98.7 because it uses unrounded averages.)

### Other Metrics

**Scoring odds** are the share of a team's matches above each point threshold. They're calculated over all matches, over the last three, and as an average of the two:

```math
P(\text{score} > t) = \frac{\text{matches with score} > t}{\text{matches played}}, \qquad t \in \{0, 10, 25, 50, 100, 200\}
```

- **Underrated teams:** compares each team's official ranking from The Blue Alliance with its RAV rank. Official rankings depend on alliance partners, so a team can rank low while scoring well on its own. These are the teams other alliances tend to overlook.
- **Scouter accuracy:** adds up the scouted points for each alliance (using lanyard numbers to know which robots are on which side) and compares the total with the official score minus foul points. This measures data quality and shows when matches were missed.
- **Team comparison, leaderboards, and awards:** side-by-side views and category leaders for picklist meetings.

### Case Study: San Antonio 2026

For our alliance's second pick (with Droid Rage, 3035), I had my eye on **D.A.D.S. (10518)**. Our scouts rated their defense 4.2 out of 5, the highest at the competition, and the data showed their defense was very effective at shutting other teams down. They were still available when our turn came, so we picked them. **Our alliance made it all the way to the finals.**

<details>
<summary><strong>Raw scouting data</strong> (one row per robot per match, scout names redacted)</summary>
<br>
<img src="docs/images/raw-scouting-data.png" alt="Raw scouting data tab in Google Sheets">
</details>

---

## Tech Stack

- **App:** HTML, CSS, JavaScript, Bootstrap
- **Offline and install:** Service Worker, Web App Manifest (Progressive Web App)
- **Data transfer:** QRCode.js, Google Forms (background sync)
- **Analysis:** Google Sheets (`FILTER`, `SORT`, `INDIRECT`, lookups, charts), Google Apps Script
- **Data sources:** The Blue Alliance API
- **Hosting and automation:** GitHub Pages (custom domain), GitHub Actions

---

## Documentation

| Guide | What's in it |
|-------|--------------|
| [Getting Started](docs/getting-started.md) | Running locally, deploying, installing on phones, using the app at an event |
| [Data and Google Sheets](docs/data-and-sheets.md) | Importing QR data, the 34-field schema, the analysis workbook |
| [Maintenance](docs/maintenance.md) | Shipping updates, new-season checklist, optional match schedules, troubleshooting, contributing |

### Repository Structure

```
Scouting-Website/
├── index.html        # The app: form, About page, QR export, and logic
├── sw.js             # Service worker: offline caching and the app version
├── manifest.json     # Install settings: name, colors, icons
├── match-data.js     # Optional match schedules (empty by default)
├── icons/            # Home-screen icons
├── vendor/           # Bootstrap and QRCode.js, bundled for offline use
├── docs/             # Guides and screenshots
├── LICENSE           # MIT License
└── .github/          # Code owners and the optional match-data workflow
```

---

## Credits and License

Designed and built by **Cole Roberts**, Scouting and Strategy Lead, FRC Team 5572. Custom domain set up by **Alex Resnick**.

This project is released under the [MIT License](LICENSE). Other teams are welcome to use and adapt it, as long as the copyright notice stays with the code. **Please give credit to FRC Team 5572, The Rosbots, where it's appropriate.**
