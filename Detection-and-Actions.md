This page explains exactly what Inspectarr does on each scan: how it decides a torrent is bad, and the sequence of actions it takes when one is found.

---

## The scan cycle

On each cycle (every `poll_interval_seconds`, or when you click Run Now), Inspectarr:

1. Loads `config.yaml` fresh from disk.
2. For each rule, fetches the torrents in that rule's qBittorrent category.
3. For each torrent not already processed, pulls its file list and evaluates the rule's [conditions](Rules).
4. If a torrent is flagged, runs the action sequence below.
5. Writes a `scan_complete` summary to the event log: torrents checked, flagged, and actioned.

Torrents already actioned in a previous scan are skipped — their hashes are recorded in SQLite so they're never reprocessed.

---

## The action sequence

When a torrent is flagged and Dry Run is off, Inspectarr runs these steps in order:

1. **Grab attribution (Prowlarr only).** Before anything else, Inspectarr looks up which indexer served this torrent by querying the relevant \*arr's grab history. This must happen first, because the next step adds a new history event that would otherwise hide the original grab. See [Prowlarr Indexer Scoring](Prowlarr-Indexer-Scoring).
2. **Blocklist in the \*arr.** The release is marked as failed in Sonarr, Radarr, or Lidarr. This blocklists it so the \*arr never grabs the same release again, and triggers a re-search for a good copy.
3. **Delete from qBittorrent.** The torrent and its files are removed.
4. **Record the result.** The hash is stored as processed, the indexer's malicious-hit counter is incremented, and an `ACTION` event is written to the log.
5. **Notify.** A Pushover notification fires if `action` is in your `notify_on` list.

---

## When an \*arr call fails

If the blocklist call fails (the \*arr is down, a network blip, etc.), the `on_arr_failure` setting decides what happens:

- **`delete`** (default) — the torrent is removed from qBittorrent anyway, and the failure is logged and notified. The bad torrent is gone, but the \*arr may grab it again since it wasn't blocklisted.
- **`abort`** — the torrent is left in place and queued for retry. Inspectarr will try again up to `retry.max_attempts` times, `retry.interval_seconds` apart. Nothing is deleted until the blocklist succeeds.

Choose `abort` if you'd rather keep a bad torrent temporarily than risk it being re-grabbed; choose `delete` if you want the bad payload gone immediately no matter what.

---

## Dry Run

With `dry_run: true`, the detection logic runs exactly as normal but the action sequence stops before any blocklisting or deletion. Matches are written to the log as `dry_run` events. This is the safe way to validate rules — see [Rules](Rules).

---

## What Inspectarr does *not* do

- It does not delete torrents just because a video was removed from an \*arr or a release was upgraded — it only acts on rule matches.
- It does not touch torrents in categories no rule watches.
- It cannot attribute or act on the indexer for torrents added manually to qBittorrent or grabbed directly in Prowlarr's UI — those have no \*arr history entry. See the [FAQ](FAQ).
