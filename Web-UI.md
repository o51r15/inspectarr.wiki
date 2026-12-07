Inspectarr's web interface runs on port 8585 (change it with `web.port`). It works on desktop and
phone, in light and dark themes; the moon icon at the top right switches between them.

The sidebar has five sections: **Overview**, **Activity**, **Indexers**, **Settings** and **System**.

---

## Overview

The home page answers three questions at a glance: does anything need me, what has Inspectarr
caught, and is everything connected?

![The Overview page](https://raw.githubusercontent.com/o51r15/inspectarr/main/assets/screenshots/dashboard.jpg)

- **The banner at the top** says what needs your attention, such as releases waiting for review,
  a service that can't be reached, or checking being paused. It also shows when the last check
  ran and when the next one is due.
- **Three counts:** downloads checked in the last scan, releases caught in the last seven days
  (and how many were removed), and releases waiting for you.
- **Connections:** a dot for each service. **Details** opens System → Status.
- **Recent catches:** the latest releases your rules flagged, with their risk and what happened.
  **See all** opens Activity → History.

**Scan now** runs a check straight away. **Pause** stops scheduled checks and **Resume** starts
them again. On a fresh install Inspectarr starts paused, so nothing happens until you press
**Resume**. After that it remembers your choice across restarts.

---

## Activity

Everything Inspectarr has caught, in three tabs.

**Needs review** lists releases being held for your decision. Each is paused in your download
client. For each one you can:

| Action | What happens |
|---|---|
| **Release** | Resumes the download and clears the hold. Use it for a false alarm. |
| **Keep paused** | Clears the hold but leaves the download paused. |
| **Delete** | Blocks the release in Sonarr, Radarr or Lidarr and removes it from the download client. Asks for confirmation first. |

A release marked *Still downloading* is one the download client refused to pause. Below the queue,
**Recently decided** shows what happened to earlier holds.

Nothing is held unless your settings open a review band. See
[Modes, Quarantine & Severity](Quarantine-and-Severity).

**History** is every release your rules have flagged, whether or not anything was done about it.
Filter by outcome, and click a row to see exactly which files were flagged, which check caught
them, and how they were graded.

**Torrents** shows what's in your download client, with pause, resume and delete.

---

## Indexers

Needs Prowlarr. Three tabs.

### Health

![Indexers, Health tab](https://raw.githubusercontent.com/o51r15/inspectarr/main/assets/screenshots/indexers.jpg)

Your torrent indexers in Prowlarr's priority order (lowest number is searched first), with their
response time, success rate, bad releases caught and health score.

- **Click a score** to see what it is made of: Speed, Searches, Downloads and Safety, plus any
  points taken off while Prowlarr has paused it, the trend, and what the AI changed.
- **▲ / ▼** next to a score shows how much it changed since the last different score. Hover over
  it to see the old score and when it was.
- **↑** marks an indexer that now scores higher than one above it and will move up at the next
  reorder.
- The line above the table says when Inspectarr last set the order and when it will next.
- **Pin** keeps an indexer where it is when Inspectarr reorders. **Reset** clears its stats.
  **Disable / Enable** switches it in Prowlarr.

The buttons at the top:

| Button | What it does |
|---|---|
| **Rescore & reorder** | Scores every indexer now (with the AI, if it's on) and sets the order in Prowlarr. It runs in the background; a panel shows its progress, and stays there if you leave the page and come back. |
| **Sync to apps** | Asks Prowlarr to push the current indexer list to Sonarr, Radarr and Lidarr. |
| **Save order** | Saves priorities you've typed in yourself. |

Below the table, **Scoring schedule** shows when scoring last ran and next runs, and
**Health over time** charts every indexer's score.

### Stats

Grabs, bad releases and the share of bad releases for each indexer. Below that, **What happened
after a bad release was removed** shows, per indexer, whether its bad releases were replaced with
a good copy or never replaced at all. See [Prowlarr Indexer Scoring](Prowlarr-Indexer-Scoring).

### AI scoring

Fills in once AI scoring is turned on. See [AI & Model Calibration](AI-and-Model-Validation).

![Indexers, AI scoring tab](https://raw.githubusercontent.com/o51r15/inspectarr/main/assets/screenshots/llm-logs-reasoning.jpg)

- **Latest run:** for each indexer, Inspectarr's own (rules) score, the AI's score, the change,
  and the model's reasoning under **Show**.
- **AI score trend:** pick an indexer to chart its AI score against its rules score over time.
- **Run history:** each scoring run, the model used and the average score.

![AI score trend chart](https://raw.githubusercontent.com/o51r15/inspectarr/main/assets/screenshots/llm-logs-trend-chart.jpg)

---

## Settings

Seven tabs, one **Save Configuration** button. Settings are kept in the database and apply from
the next check, with no restart needed except for the web port. **Show advanced** at the top
reveals less common options.

| Tab | Contains |
|---|---|
| **Connections** | Your download client (qBittorrent, Transmission or Deluge), Sonarr, Radarr and Lidarr, and optionally Prowlarr and Ollama. Each has a **Test** button. |
| **Protection** | The mode (**Watch only**, **Hold for my review** or **Remove automatically**), your rules, how long releases are held for review, how strict to be, and what to do if an \*arr can't be reached. |
| **Scanning** | How often to check, instant checks from Sonarr and Radarr webhooks (with the URL to paste into each app), and retry timing. |
| **Notifications** | The places to send messages and what each one gets, plus the summary. See [Notifications](Notifications). |
| **Indexer health** | How often to reorder, automatic switch-off for unhealthy indexers, and how the score is worked out. |
| **AI** | The **Use a local AI model (Ollama) for indexer scoring and summaries** switch (off by default), the Ollama server, your models ranked with **Calibrate**, how much the AI can change a score, and scoring instructions. |
| **System** | Login, API key, backups, start-up behaviour, port and logging, **All settings as text** and **Earlier versions**. |

![Settings, Notifications tab](https://raw.githubusercontent.com/o51r15/inspectarr/main/assets/screenshots/notifications.jpg)

**All settings as text** (with **Show advanced** on) opens every setting in one editor. Use it for
options that have no field on the page, such as `remediation.severity_overrides`. Stored passwords
and keys show as dots; leave them as they are to keep them. **Download settings** and **Upload
settings** move everything as one YAML file.

**Earlier versions** lists every saved version of your settings (the newest 200): when, what saved
it, and which settings changed. **Restore** makes one current again, saved as a new version so the
restore can be undone too.

**API key** creates the key scripts use while sign-in is on; see [Authentication](Authentication).

---

## System

| Tab | Shows |
|---|---|
| **Status** | Version, whether checking is running or paused, storage used, and a live check of every connection |
| **Events** | The event log, filterable by level, with live updates and export |
| **Notifications** | Every message Inspectarr tried to send and whether it got through |
| **Tasks** | Scheduled jobs with when they last ran and next run, and recent scans |
| **Updates** | Your version against the latest release |

---

## Signing in

With sign-in on (**Settings → System → Login**), Inspectarr shows its own sign-in page, with
**Keep me signed in for 30 days**. **Sign out** is at the bottom of the sidebar. Scripts use an API
key from **Settings → System → API key** instead of the password. See
[Authentication](Authentication).

`/api/health` stays reachable without signing in so container health checks keep working. It
shows only the version, database and scheduler state. See the [JSON API](API).

## On a phone

The layout adapts to narrow screens, and the sidebar folds into a menu button.
