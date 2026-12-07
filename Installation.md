Inspectarr runs three ways: a **web UI with a built-in scheduler daemon** (the recommended setup), a **systemd service**, or a **one-shot CLI** for manual runs and testing. It's distributed as source and as a prebuilt Docker image.

---

## Requirements

- Python 3.12+ (only if running from source rather than Docker)
- qBittorrent with the Web UI enabled (v4.x or v5.x both supported)
- One or more of: Sonarr v4, Radarr v3, Lidarr v2
- Prowlarr (optional — required only for indexer scoring and grab attribution)

---

## Docker

Pull the prebuilt image from GHCR:

```bash
docker pull ghcr.io/o51r15/inspectarr:latest
```

A minimal compose file:

```yaml
services:
  inspectarr:
    container_name: inspectarr
    image: ghcr.io/o51r15/inspectarr:latest
    user: "1000:1000"
    restart: unless-stopped
    ports:
      - "8585:8585"
    volumes:
      - /path/to/data:/app/data               # settings, history and event log (persistent)
    environment:
      - TZ=America/New_York
```

There is no config file to mount or prepare: every setting is made in the web UI and kept in the
database inside the data folder.

Set `user` to your host UID:GID (run `id -u` and `id -g`) so the container can write to mounted volumes. The repo's compose file uses `PUID`/`PGID` env vars defaulting to 1000.

**Unraid:** the template in the repo (`unraid-ca-template/inspectarr.xml`) runs the container as `99:100` (`nobody:users`, the owner of appdata) through *Extra Parameters*. If you set it up by hand, add `--user 99:100` there: the image does not read `PUID`/`PGID` variables, and without it the container cannot write its data folder.

Image tags:

| Tag | What it is |
|---|---|
| `:latest` | The current release. Recommended. |
| `:3.0.0` | A specific release, pinned. Note there is no `v` prefix on the image tag, though the git tag has one. |
| `:dev` | Built on every push to `main`. Tracks development; expect rough edges. |

Pin to a version tag if you want upgrades to be a deliberate act rather than a `docker compose pull`.

Start it:

```bash
docker compose up -d
```

The web UI is available at `http://your-server:8585`. On first launch:

1. **Connect your download client first** under **Settings → Connections**: settings can't be saved until one is connected.
2. **Sign-in is off.** Then set a password and turn it on under **Settings → System → Login** (see [Authentication](Authentication)).
3. **Checking is paused.** Add your rules, confirm they're correct, then press **Resume** on the Overview page.

---

## Bare Python

```bash
git clone https://github.com/o51r15/inspectarr.git
cd inspectarr
pip install -r requirements.txt
python3 web.py
```

Then open `http://localhost:8585` and set things up in **Settings**. The data folder defaults to
`./data`; set `INSPECTARR_DATA_DIR` to keep it elsewhere.

Dependencies are deliberately minimal: `requests`, `pyyaml`, and `flask`. No ORM, no async — SQLite is used through the standard library.

---

## Systemd (auto-start on boot)

An `inspectarr.service` unit is included in the repo. Copy it, then enable it:

```bash
sudo cp inspectarr.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable inspectarr
sudo systemctl start inspectarr
```

Check status and follow logs:

```bash
sudo systemctl status inspectarr
sudo journalctl -u inspectarr -f
```

---

## Updating

**Docker:**

```bash
docker compose pull && docker compose up -d
```

**Bare Python / systemd:**

```bash
cd /path/to/inspectarr
git pull
sudo systemctl restart inspectarr
```

Your data (the `data/` directory) is preserved across updates.

### Upgrading from 2.x to 3.0

3.0 moves settings and the event log into the database and replaces the browser's login pop-up with a sign-in page.

1. **Back up** the `data/` folder and your `config.yaml`.
2. **Keep the `config.yaml` mount for the first start.** Inspectarr copies the file into its database once, says so in the container log (`Settings imported from /app/config.yaml into /app/data/inspectarr.db`), and from then on uses only the database. The file is not changed. The old `inspectarr.log.json` event log is copied in the same way.
3. **Check Settings** in the web UI, then remove the `config.yaml` line from your compose file.
4. **Scripts:** anything that signed in with a username and password needs an API key now. See [Authentication](Authentication#upgrading-from-2x).

The old files are never deleted; remove them yourself once you're happy.

---

## Persistent data

Everything Inspectarr needs to remember lives in the `data/` directory — mount it as a volume so it survives container recreation.

| File | Contents |
|---|---|
| `inspectarr.db` | SQLite: settings and their earlier versions, the event log, processed hashes, retry queue, run history, indexer stats, grab attribution, inspection records, quarantine holds, model validation results |
| `backups/` | Backups made under **Settings → System → Back up now**: a zip of the database and a readable `settings.yaml` |

To copy the database by hand, stop Inspectarr first, or use **Back up now**, which takes a consistent copy while it runs. A backup holds your connection passwords and API keys as they are stored, so keep it somewhere private.

### Restoring a backup

1. Stop Inspectarr (`docker compose stop inspectarr`).
2. Copy `inspectarr.db` out of the backup zip into the data folder, replacing the one there.
3. Delete `inspectarr.db-wal` and `inspectarr.db-shm` from the data folder if they are there.
4. Start Inspectarr again.

To go back to earlier **settings** only, no restore is needed: use **Settings → System → Earlier versions**.

---

## A note on \*arr base paths

If your Sonarr, Radarr, or Prowlarr instances are served under a base path (for example `http://host:7878/radarr` rather than `http://host:7878`), you **must** include that base path in the URL you configure. The connection test may pass without it because the root API responds, but history lookups — which grab attribution depends on — will silently return nothing. See [Troubleshooting](Troubleshooting).
