The continuous scheduler lives in `web.py`. The CLI entry point, `inspectarr.py`, is for one-off scans and testing — it runs a single scan and exits.

---


## Testing your connections

```bash
python3 inspectarr.py --test
```

Tests every configured service and exits without scanning anything:

```
Testing connections from data/inspectarr.db

  Torrent Client (qbittorrent)  OK
  Sonarr                        OK
  Radarr                        OK
  Lidarr                        skipped (not configured)
  Prowlarr                      OK
  Ollama (qwen2.5:7b-instruct)  OK

All 5 configured service(s) reachable.
```

These are the same checks that **System → Status** runs, so the command and
the page can never disagree about whether something is reachable.

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Every configured service answered. |
| `1` | At least one configured service did not. |
| `2` | The settings could not be loaded, or failed validation. |

Settings that will not load are a different problem from a service that will
not answer, which is why they are separate codes — useful if you are calling
this from a script or a health check.

Services you have switched off report as `skipped` and do not affect the exit
code. Settings with nothing configured at all exit `1` rather than reporting
success at having tested nothing.

`--test` is safe to run at any time, including against a running install
mid-scan: it only reads the settings and starts nothing.

---

## Resetting the web interface password

```bash
python3 inspectarr.py --reset-password
docker exec -it inspectarr python inspectarr.py --reset-password   # in Docker
```

Asks for a new password twice (at least 8 characters), keeps the username, saves only the hash,
and signs every browser out. Exits `0` when the password was changed and `1` when nothing was
changed. See [Authentication](Authentication).

---

## Flags

```bash
python3 inspectarr.py                    # run a single scan, then exit
python3 inspectarr.py --config /path     # import an old config.yaml on first start
python3 inspectarr.py --dry-run          # force dry run regardless of settings
python3 inspectarr.py --retry-now        # flush the retry queue first, then scan
python3 inspectarr.py --daemon           # continuous scan loop (poll_interval_seconds)
```

| Flag | Effect |
|---|---|
| `--config <path>` | An old `config.yaml` to import when the database has no settings yet (upgrading from 2.x). Ignored once settings are stored |
| `--reset-password` | Set a new web interface password, then exit |
| `--test` | Test every configured connection, then exit |
| `--dry-run` | Override `dry_run` to `true` for this run — log matches, take no action |
| `--retry-now` | Process any due entries in the retry queue before running the scan |
| `--daemon` | Run a continuous scan loop instead of single-shot, with graceful SIGINT/SIGTERM handling. Also processes retries and quarantine timeouts each cycle, exactly as the web scheduler does. |

---

## Running a one-off scan in Docker

If Inspectarr is running as a container, you can run a single CLI scan against it without disturbing the daemon:

```bash
docker exec inspectarr python inspectarr.py --dry-run
```

---

## When to use the CLI vs the web UI

- **Web UI / scheduler** — normal operation. Set it and forget it; the daemon scans on your interval.
- **CLI** — testing a settings change, validating a new rule with `--dry-run`, or forcing a retry flush. Use `--daemon` for a headless continuous loop without the web UI.
