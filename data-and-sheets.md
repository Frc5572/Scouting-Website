# Data and Google Sheets

[← Back to README](../README.md)

This page covers how scouting data gets into the Google Sheet, the format of each entry, and how the analysis workbook is organized.

- [Importing Data into Google Sheets](#importing-data-into-google-sheets)
- [Data Schema](#data-schema)
- [Analysis Workbook](#analysis-workbook)

---

## Importing Data into Google Sheets

1. Scan the scouter's QR code with any QR scanner app.
2. Copy the decoded text. It starts with `=SPLIT(`.
3. Click the next empty cell in **column A** of the **Raw Scouting Data** tab and paste.
4. The formula spreads the entry across 34 columns.

Fields are separated with `|`. Any `|` a scouter types is replaced with a space, and double quotes are escaped, so free-text comments can't break the formula.

> **Tip:** To keep the values but drop the formula, copy the filled row and use **Paste special → Values only**.

---

## Data Schema

Each QR code encodes **34 fields in this order**. The columns of the Raw Scouting Data tab have to match it.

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

## Analysis Workbook

A [public copy of the workbook](https://docs.google.com/spreadsheets/d/1sPNwj-m0IOaSf8M8xfv1pg5dpSF5GQ5KrUr_-SHD5zM/edit?gid=1997457660#gid=1997457660) (2026 Cap City event, scout names redacted) shows the full setup.

| Tab | What it does |
|-----|--------------|
| **Raw Scouting Data** | One row per robot per match, pasted in from the QR codes |
| **Individual Team Data** | Dashboard for one team: averages, RAV, odds of passing point thresholds, and per-match charts |
| **Team Comparison** | Several teams side by side on the same metrics |
| **Ranking Stats** | Leaderboards: average, last 3, last match, best 3, RAV, and most underrated teams |
| **RAV Ranking** | RAV score for every team (formula in the [README](../README.md#rav-rating)) |
| **All The Averages** | Per-team averages and most common answers for every question |
| **Awards** | Top teams in each category (auto fuel, teleop fuel, accuracy, driving, defense) |
| **Scouters Accuracy** | Compares scouted alliance totals with official scores to check data quality |
| **TBA Matches / TBA Rankings** | Official scores and rankings pulled from The Blue Alliance by Apps Script |
| **Scouting Schedule** | Which scouts cover which lanyard in each rotation |

The TBA tabs are filled by Google Apps Script functions (`importMatches`, `importRankings`) that call The Blue Alliance API. Re-run them during the event to keep the accuracy and ranking comparisons current.

