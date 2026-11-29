# Getting Started

[← Back to README](../README.md)

This page covers running the app locally, deploying it, and installing it on scouters' phones.

- [Run Locally](#run-locally)
- [Deploy](#deploy)
- [Install on a Phone](#install-on-a-phone)
- [Using the App at an Event](#using-the-app-at-an-event)

---

## Run Locally

There is no build step. The app is plain HTML, CSS, and JavaScript.

Service workers won't register from a `file://` URL, so serve the folder over HTTP:

```bash
git clone https://github.com/Frc5572/Scouting-Website.git
cd Scouting-Website
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

> **Testing on phones:** Phones on the same network can open `http://<laptop-ip>:8000` to try the form. Installing the app and using it offline needs HTTPS, though, so test the full offline install on the hosted site.

---

## Deploy

The site is hosted on **GitHub Pages** at **<https://scouting.frc5572.org>**. The custom domain is set in the `CNAME` file.

1. Push your changes to the branch GitHub Pages serves (check **Settings → Pages**).
2. **Bump the version in `sw.js`** before pushing. If you don't, phones that already installed the app keep running the old version. See [Maintenance](maintenance.md#always-bump-the-version).

---

## Install on a Phone

Each scouter does this **once**, while connected to the internet.

**iPhone (Safari)**

1. Open <https://scouting.frc5572.org> in **Safari**. Other iOS browsers can't install it.
2. Tap the **Share** icon (square with an arrow).
3. Tap **Add to Home Screen**, then **Add**.

**Android (Chrome)**

1. Open <https://scouting.frc5572.org> in **Chrome**.
2. Tap the **⋮** menu.
3. Tap **Install app** or **Add to Home screen**, then confirm.

The app opens full-screen from the home-screen icon and works in airplane mode.

---

## Using the App at an Event

1. Pick your name and lanyard number. Both stay filled in for the rest of the session.
2. Enter the match number and the team number of the robot you're watching.
3. Fill out the Pre-Match, Auto, Teleop, and Post-Game sections. Answered fields turn gray so you can see what's left.
4. Tap **Submit!** A QR code appears right away, with or without a connection.
5. Show the QR code to the scouting lead to scan, then tap **Done — Next Match**. The match number goes up by one automatically.

If the phone is online when you submit, the entry is also sent to the Google Form in the background. The QR code is still the main way data gets to the sheet.

To bring the data into the Google Sheet, see [Importing Data](data-and-sheets.md#importing-data-into-google-sheets).
