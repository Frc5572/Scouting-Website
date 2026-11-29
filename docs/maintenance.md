# Maintenance

[← Back to README](../README.md)

This page is for whoever maintains the app: how to ship updates, prepare for a new season, and fix common problems.

- [Always Bump the Version](#always-bump-the-version)
- [Adding New Files](#adding-new-files)
- [External Resources](#external-resources)
- [Adapting for a New Season](#adapting-for-a-new-season)
- [Match Schedule Data (Optional)](#match-schedule-data-optional)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

---

## Always Bump the Version

The browser checks for updates by comparing `sw.js` **byte for byte**. If you change `index.html` (or any other file) and leave `sw.js` alone, installed phones keep serving the old cached copy, even when they're online.

**Every time you push a change, bump the version at the top of `sw.js`:**

```js
const CACHE_NAME = "rosbots-5572-scouting-v3.006";  // → v3.007
```

The version badge at the top of the app reads this value directly from `sw.js`, so it's the only place you need to change it. Keep the `rosbots-5572-scouting-vX.XXX` format, or the badge shows `v?`.

When a phone gets the new service worker, the app reloads itself so scouters see the update.

---

## Adding New Files

Any new file the app needs offline (images, scripts, styles) has to be added to the `PRECACHE_URLS` list in `sw.js`. Files that aren't on the list won't be available without a connection.

---

## External Resources

The logos, field-layout images, and game video load from external hosts (ibb.co and YouTube). They show when the phone is online and are skipped when it isn't. The form works either way. To make them available offline, save them into the repo and add them to `PRECACHE_URLS`.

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

Then update the Google Sheet columns to match the new schema (see [Data Schema](data-and-sheets.md#data-schema)) and **bump the version in `sw.js`**.

---

## Match Schedule Data (Optional)

> **This isn't part of the normal event workflow.** Qualification schedules are usually posted the day of the event, when the team is already at the venue with a poor connection. Scouters can't reliably download an updated version of the app there, so `match-data.js` is left empty and scouters type team numbers in by hand. Mistyped team numbers can be caught later in the Google Sheet.

If you do have the schedule ahead of time and a reliable connection, the **Update Match Data from The Blue Alliance** workflow can fill `match-data.js` so the team-number field suggests the robots in each match.

**One-time setup**

1. Get a read API key from your [The Blue Alliance account page](https://www.thebluealliance.com/account).
2. In the repository, go to **Settings → Secrets and variables → Actions** and add a secret named `TBA_API_KEY`.

**Running it**

1. Go to the **Actions** tab and choose **Update Match Data from The Blue Alliance**.
2. Click **Run workflow** and enter the event key (for example, `2026txsan`).
3. The workflow fetches the qualification matches, merges them into `match-data.js`, and commits the result.
4. **Bump the version in `sw.js`** so installed phones pick up the new schedule.

The app reads the event set by `DEFAULT_EVENT_KEY` in `index.html`. If a match isn't in the data, or the file is empty, the team-number field works as a plain text box.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Phones aren't showing my latest changes | Bump `CACHE_NAME` in `sw.js` and push. Have scouters open the app once while online. |
| Version badge shows `v?` | `CACHE_NAME` no longer matches the `rosbots-5572-scouting-vX.XXX` pattern. |
| Team number field gives no suggestions | That's expected. `match-data.js` is empty by default, so scouters type the number in. |
| App won't install on iPhone | It has to be opened in Safari over HTTPS. |
| Pasted QR text stays as plain text | Make sure the copied text starts with `=` and is pasted into an empty cell. |
| Logos or video missing at the venue | That's expected offline. They load from external hosts. |
| Optional workflow fails | Check that the `TBA_API_KEY` secret is set and the event key is valid. |

---

## Contributing

All changes are reviewed by the **@Frc5572/Scouting** team (see `.github/CODEOWNERS`).

1. Create a branch for your change.
2. Test locally with `python3 -m http.server` (see [Getting Started](getting-started.md#run-locally)).
3. **Bump the version in `sw.js`.**
4. If you changed the QR fields, update the [Data Schema](data-and-sheets.md#data-schema) table and the Google Sheet.
5. Open a pull request with a short, descriptive summary of what changed and why.
