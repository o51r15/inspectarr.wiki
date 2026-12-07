A practical guide to the problems people actually hit. Most issues fall into three buckets: connections, detection, and attribution.

---

## Connection problems

### A connection test passes but features don't work

The most common cause is a missing **base path**. If your \*arr or Prowlarr is served under a sub-path — `http://host:7878/radarr`, `http://host:9696/prowlarr` — that path has to be in the URL you configure. The connection test hits the root API, which often responds either way, so the test passing doesn't prove the path is right. History and indexer queries *do* need the correct path.

Fix: add the base path to the URL in Settings → Connections (Prowlarr is under *Optional* on the same tab), then re-test.

### A service shows "Unreachable" on the System → Status page

- Confirm the URL and port are reachable from wherever Inspectarr runs (inside the container, if Dockerized — `localhost` on the host is not `localhost` in the container).
- Confirm the API key is correct.
- For qBittorrent, confirm the Web UI is enabled and the username/password are right.

---

## Detection problems

### A bad torrent wasn't caught

Work through these:

- **Is it in a category a rule watches?** A rule only sees torrents in its configured category. A torrent in an unwatched category is ignored.
- **Does the rule's condition actually match?** If you're catching by extension, confirm the bad file's extension is in `bad_extensions`. Set **Log detail** to *Everything* under Settings → System to see per-file evaluation.
- **Has it already been processed?** Once Inspectarr actions a hash it records it and skips it next time. A torrent that was handled won't be touched again.
- **Was the file list available?** If the torrent hadn't started and had no files yet when the scan ran, there was nothing to evaluate. It'll be checked on the next scan once files appear.

### A good torrent was deleted

Almost always an overly broad rule. Check your `bad_filename_patterns` for something like `.*` (matches everything) and your `bad_extensions` for an extension that legitimately appears in your downloads — `.rar` and `.zip` are the usual culprits, since plenty of legitimate releases ship as archives.

To find out exactly why it went: every catch writes an inspection record with each finding, its severity, and the specific extension or pattern that matched. Filter the log to the `ACTION` level and look for the `inspection_id` on the deletion event; every event for that catch shares it.

To stop it happening again, you have three options in increasing strength:

1. **Fix the rule** and validate the correction with Dry Run.
2. **Reclassify the extension** — `severity_overrides: {".rar": LOW}` demotes it without removing the check.
3. **Open a quarantine band** — raise `remediation.remediate_at` so lower-severity catches are paused and held for review instead of deleted. See [Quarantine & Severity](Quarantine-and-Severity).

---

## Attribution problems

Attribution is the part that credits an indexer with a grab or a malicious hit. If **Indexers → Stats** stays empty or an indexer never gets credited:

### Confirm the torrent was grabbed by the \*arr

Attribution reads the \*arr's grab history. A torrent added manually to qBittorrent or grabbed in Prowlarr's UI has no \*arr history entry and can't be attributed. This is expected, not a fault.

### Confirm the \*arr URL has its base path

This is the single most common attribution failure. The history endpoint needs the correct base path even when the connection test passed without it. See the connection section above.

### Understand the "(Prowlarr)" suffix

The \*arr stores the indexer name with `(Prowlarr)` appended (e.g. `TorrentProject2 (Prowlarr)`) while Prowlarr's own list calls it `TorrentProject2`. Inspectarr normalizes this automatically — but if you've renamed an indexer in Prowlarr so the base names no longer correspond, the match can fail. Keep the Prowlarr indexer name and the synced name aligned.

### Attribution builds going forward

Stats only count torrents seen *after* attribution started working. Torrents already in qBittorrent before then won't be counted until they're seen on a scan.

---

## Reading the logs

The richest diagnostic is the event log (System → Events; **Export** downloads it as JSON Lines). Set **Log detail** to *Everything* under Settings → System (`logging.level: DEBUG`) for verbose per-torrent and per-file detail, then reproduce the issue and read back through the events. Attribution failures are logged at `WARNING` with an event like `grab_attribution_no_match`, which includes the indexer name that couldn't be matched and the list of available indexers — usually enough to spot a base-path or naming mismatch immediately.

---

## Nothing scans at all

- Confirm the scheduler is **running** (the Overview page shows **Resume** while it is paused) — it starts paused on a fresh install unless `scheduler_autostart` is on.
- Check the service is up: `sudo systemctl status inspectarr`, or `docker logs inspectarr`.
- Check the container log (`docker logs inspectarr`) for a settings problem. **Settings → System → All settings as text** checks the settings load before saving them, and **Earlier versions** can put back a version that worked.

---

## A release is stuck in Needs review

Quarantine holds are resolved by you, not by a timer, unless you set `quarantine_timeout_minutes`. If an entry will not clear:

- **"Release" reports the client refused to resume.** The hold stays deliberately — resolving it would drop the torrent from the queue while leaving it paused. Confirm the torrent still exists in your client.
- **The entry says *Still downloading*.** The client refused to pause it when it was held, so it kept downloading. The hold is still valid; the torrent just is not stopped.
- **The torrent is gone from the client entirely.** Release or Delete both detect this and clear the hold, reporting that it was already absent.

## Nothing is ever quarantined

That is the default. Both `min_severity` and `remediate_at` ship as `LOW`, which means everything flagged is deleted immediately and the quarantine band is empty. Under **Settings → Protection → How strict to be**, set **Remove straight away** to a stricter grade than **Act on** to open one.

## Ollama scoring returns nonsense

Usually context size. The scoring prompt is roughly 5,700 tokens at 39 indexers, and a model with a 4k window silently loses the instructions and fabricates scores rather than erroring.

Run **Settings → AI → Calibrate** on the model: it measures how many of your indexers the model handles in one request and the context size it needs, and an answer that leaves indexers out fails. **Use this model** applies what it found. See [AI & Model Calibration](AI-and-Model-Validation).

---

## Does editing `config.yaml` by hand still work?

No, not since 3.0. Settings live in the database; `config.yaml` is read only once, on the first
start after upgrading, and never again. Edit settings in the web UI, or all at once under
**Settings → System → All settings as text**, or download them, edit the file and upload it.

---

## I can't sign in

- **Forgot the password:** `docker exec -it inspectarr python inspectarr.py --reset-password`.
- **"Too many wrong passwords":** wait out the pause shown (it grows with each wrong try, up to 15
  minutes) or restart the container to clear it.
- **Signed out unexpectedly:** changing the username or password signs every browser out, and a
  session without **Keep me signed in** ends after 12 hours.
- **A page says Inspectarr "could not read its settings":** it refuses everyone rather than let
  anyone in. `docker logs inspectarr` shows why.
- **The sign-in page says no password has been set:** sign-in is on without one. Run the
  `--reset-password` command above.
- **Behind a reverse proxy, a few wrong passwords lock everyone out, or Save says "Cross-origin
  request rejected":** set `INSPECTARR_TRUSTED_PROXIES=1`. See
  [Authentication](Authentication#behind-a-reverse-proxy).
- **The browser shows its own username/password pop-up:** you are still running a 2.x image. Pull
  the new one.

## A script or dashboard stopped working after upgrading

3.0 no longer accepts a username and password on `/api/*`. Create a key under **Settings →
System → API key** and send it as an `X-Api-Key` header. See [Authentication](Authentication).
