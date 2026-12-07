Welcome to the **Inspectarr** wiki — a torrent watchdog for \*arr ecosystems.

Inspectarr watches your torrent client for bad downloads (wrong extensions, suspicious filenames, undersized files), grades how bad each catch is, then either records it, holds it for review, or blocklists it in Sonarr / Radarr / Lidarr and deletes it. Scans run on a poll interval, on webhooks from your \*arr apps, or both.

It also scores your Prowlarr torrent indexers by health — response time, weighted failure rate, malicious content, grab success, and historical trend — then reorders them so your best indexers are searched first. Indexers that consistently score badly are disabled automatically and re-enabled after a cooldown.

![The Overview page](https://raw.githubusercontent.com/o51r15/inspectarr/main/assets/screenshots/dashboard.jpg)

---

## Upgrading to v2.0?

**Nothing changes until you change it.** Every new default reproduces v1.6
behaviour exactly, so a straight `docker compose pull` behaves as before.

Three things are worth turning on deliberately:

| Set | To get |
|---|---|
| `remediation.remediate_at: CRITICAL` | Archives and filename matches [held for review](Quarantine-and-Severity); executables still deleted on sight |
| `remediation.operating_mode: monitor` | Watch what your rules *would* do before letting them act |
| `prowlarr.ollama.enabled: true` | [AI indexer scoring](AI-and-Model-Validation), once you choose a model (Calibrate it first) |

New tables are created on first run — there is no migration step. AI is off
by default for fresh installs, but stays on if you already had it configured.

---

## New here?

> **Version note:** this wiki describes **3.0**, available now as the `:dev` image. Until 3.0 is released, `:latest` is **2.2**, which still uses `config.yaml` and the browser's login pop-up: see the [2.2 README](https://github.com/o51r15/inspectarr/blob/v2.2.0/README.md) for it.

1. **[Installation](Installation)** — Docker, bare Python, or systemd
2. **[Configuration](Configuration)** — connect your torrent client and \*arr apps
3. **[Rules](Rules)** — define what "bad" means for your library
4. **[Detection & Actions](Detection-and-Actions)** — what happens when a rule fires

Start in **Watch only** mode (Settings → Protection) and check the **Activity** page for a cycle or two before letting it act.

```bash
docker compose up -d
```

Then open `http://your-server:8585`, connect your apps under **Settings → Connections** (settings can't be saved until a download client is connected), set a password under **Settings → System → Login**, and press **Resume** on the Overview page to start checking. There is no config file to edit.

---

## Key features

**Detection and remediation**
- Configurable rules per category — extensions, filename patterns, minimum file size
- Severity grading, so an `.exe` and a `.rar` are not treated identically
- [Quarantine](Quarantine-and-Severity) — hold questionable catches for review instead of deleting them
- Blocklist + delete + retry, with a durable evidence trail for every catch
- [Operating modes](Quarantine-and-Severity) — Monitor, Quarantine or Automatic, as a single ceiling on how far Inspectarr may act
- [Replacement tracking](Prowlarr-Indexer-Scoring) — after deleting a release, records whether the \*arr found a good replacement, and from which indexer

**Indexer intelligence**
- [Prowlarr health scoring](Prowlarr-Indexer-Scoring) with auto-reorder and auto-manage
- Optional [AI scoring](AI-and-Model-Validation) via Ollama — off by default, behind a single switch, with calibration and ranking of the models on your server
- Malicious-content attribution back to the serving indexer

**Operations**
- Multi-client: qBittorrent, Transmission, Deluge
- Webhook and polling scan triggers
- [Notifications](Notifications) to ntfy, Pushover, Telegram, Discord, Gotify, email or any Apprise service, each with its own events
- [JSON API](API) and a `/api/health` endpoint for monitoring
- Full web UI, mobile responsive, Docker-native, non-root
- [CLI](CLI-Usage) daemon mode for headless operation

---

## All pages

| Page | Covers |
|---|---|
| [Installation](Installation) | Docker, bare Python, systemd, updating, persistent data |
| [Configuration](Configuration) | Every setting, and the few environment variables |
| [Rules](Rules) | How detection rules work |
| [Detection & Actions](Detection-and-Actions) | The scan cycle and action sequence |
| [Quarantine & Severity](Quarantine-and-Severity) | Severity grading and holding catches for review |
| [Prowlarr Indexer Scoring](Prowlarr-Indexer-Scoring) | Health formula, auto-manage, position model |
| [AI & Model Calibration](AI-and-Model-Validation) | Ollama setup, calibrating and ranking models, scoring instructions, AI limits |
| [Web UI](Web-UI) | Page-by-page guide |
| [Notifications](Notifications) | Places to send messages, events, digests, summaries |
| [CLI Usage](CLI-Usage) | Command-line flags and daemon mode |
| [JSON API](API) | Endpoints for monitoring and automation |
| [Authentication](Authentication) | Protecting the web UI |
| [FAQ](FAQ) | Common questions |
| [Troubleshooting](Troubleshooting) | When something isn't working |

---

## Links

- [GitHub repo](https://github.com/o51r15/inspectarr)
- [Releases](https://github.com/o51r15/inspectarr/releases)
- [Issues](https://github.com/o51r15/inspectarr/issues)
