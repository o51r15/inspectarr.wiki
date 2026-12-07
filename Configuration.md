Settings are kept in Inspectarr's database (`data/inspectarr.db`), not in a file. Change them on the [Web UI](Web-UI) **Settings** page. The few options without a form field can be changed under **Settings → System → All settings as text**, which shows everything in the YAML layout used on this page. Changes apply from the next scan without a restart; the one exception is `web.port`, which needs a restart.

Every save is kept as a version (the newest 200). **Settings → System → Earlier versions** lists them with what changed, and **Restore** makes an old one current again (as a new version, so a restore can be undone too). **Download** and **Upload** on the same page move all settings as one YAML file; downloaded copies have passwords and keys masked.

> **Upgrading from 2.x:** on the first start of 3.0 your `config.yaml` is copied into the database once (from `--config`, `INSPECTARR_CONFIG`, or `/app/config.yaml`) and never read again. The file is left exactly as it was. Comments in it do not carry over.

A few things are set by environment variables rather than settings:

| Variable | Default | Purpose |
|---|---|---|
| `INSPECTARR_DATA_DIR` | `/app/data` in Docker, `./data` from source | Where `inspectarr.db` and `backups/` live |
| `INSPECTARR_DB` | `<data dir>/inspectarr.db` | The database file itself, if it should live somewhere else |
| `INSPECTARR_PATH_MAP` | none | `<path as the download client sees it>:<path as Inspectarr sees it>`, comma-separated for several. With the download folder mounted (read-only is enough), Inspectarr confirms a removed release is really gone from disk; without it that check is skipped |
| `INSPECTARR_TRUSTED_PROXIES` | off | The number of reverse proxies in front (usually `1`). Visitor address, scheme and host are then taken from their `X-Forwarded-*` headers. Only set it with a proxy in front. See [Authentication](Authentication#behind-a-reverse-proxy) |
| `INSPECTARR_SECURE_COOKIES` | off | `1` sends the sign-in cookie over HTTPS only. See [Authentication](Authentication) |
| `FLASK_SECRET_KEY` | generated and kept in the database | Signs the sign-in cookie. Only set it to share sessions between installs |
| `INSPECTARR_CSP` | enforce | `report-only` relaxes the browser security policy to reporting only, if something on your setup is blocked by it (please open an issue) |
| `INSPECTARR_CONFIG` | `/app/config.yaml` if present | An old `config.yaml` to import on first start |

---

## Connections

### Torrent Client

Inspectarr supports three torrent clients. Set `torrent_client` to choose which one to use, then configure the matching block. Only one client is active at a time. The Settings UI shows fields for the active client only.

```yaml
torrent_client: qbittorrent   # qbittorrent | transmission | deluge

qbittorrent:
  url: http://192.168.1.100:8080
  username: admin
  password: changeme

transmission:
  url: http://192.168.1.100:9091
  username: ""
  password: ""

deluge:
  url: http://192.168.1.100:8112
  password: ""
```

| Setting | Purpose |
|---|---|
| `torrent_client` | Which torrent client to use: `qbittorrent` (default), `transmission`, or `deluge` |
| `qbittorrent.url` | qBittorrent Web UI URL including port |
| `qbittorrent.username` / `password` | qBittorrent Web UI credentials |
| `transmission.url` | Transmission RPC URL (default port 9091) |
| `transmission.username` / `password` | Transmission RPC credentials (optional — leave empty if no auth) |
| `deluge.url` | Deluge Web UI URL (default port 8112) |
| `deluge.password` | Deluge Web UI password (default: `deluge`) |

### *arr Apps

```yaml
arrs:
  sonarr:
    enabled: true
    url: http://192.168.1.100:8989/sonarr     # include the base path if you use one
    api_key: your_api_key
  radarr:
    enabled: true
    url: http://192.168.1.100:7878/radarr
    api_key: your_api_key
  lidarr:
    enabled: false
    url: ~
    api_key: ~
```

| Setting | Purpose |
|---|---|
| `arrs.<app>.enabled` | Whether this \*arr client is active |
| `arrs.<app>.url` | The \*arr URL, **including any base path** (e.g. `/radarr`) |
| `arrs.<app>.api_key` | Found in the \*arr under Settings → General |

---

## Rules

Rules decide what counts as a bad torrent. Each rule watches one qBittorrent category and ties it to one \*arr app. See [Rules](Rules) for the full breakdown.

```yaml
rules:
  - name: "TV Bad Extensions"
    category: "tv-sonarr"
    app: sonarr
    conditions:
      match_mode: any
      bad_extensions: [".exe", ".bat", ".msi", ".scr", ".lnk"]
      min_file_size_mb: ~
      bad_filename_patterns: []
```

---

## Scanning

Controls how and when Inspectarr checks for new torrents. Polling and webhooks are independent — you can use either or both.

```yaml
scanning:
  polling:
    enabled: true
    interval_seconds: 300
  webhooks:
    enabled: false
    secret: ""
    scan_delay_seconds: 60
```

| Setting | Purpose |
|---|---|
| `scanning.polling.enabled` | Whether the scheduler polls on an interval (default `true`) |
| `scanning.polling.interval_seconds` | Seconds between scheduled scans (default 300) |
| `scanning.webhooks.enabled` | Accept incoming webhook push events from \*arr apps (default `false`) |
| `scanning.webhooks.secret` | Shared secret for HMAC validation — leave empty to skip validation |
| `scanning.webhooks.scan_delay_seconds` | Delay after receiving a webhook before scanning, to let the torrent connect to the swarm (default 60) |

When webhooks are enabled, Inspectarr listens on `POST /webhook/sonarr`, `/webhook/radarr`, and `/webhook/lidarr`. Configure your \*arr app's Connect settings to point at these URLs. **Settings → Scanning → Instant checks** shows the exact URL for each app.

> **Backward compatibility:** If you have `poll_interval_seconds` at the top level from an older config, it still works — the value is used as the default for `scanning.polling.interval_seconds`.

---

## Behavior

```yaml
on_arr_failure: delete
dry_run: false
```

| Setting | Purpose |
|---|---|
| `on_arr_failure` | `delete` removes the torrent from qBittorrent even if the \*arr blocklist call fails; `abort` skips deletion and queues a retry |
| `dry_run` | `true` logs matches but takes no action — ideal for testing a new rule |

---

## Retry

```yaml
retry:
  enabled: true
  max_attempts: 10
  interval_seconds: 600
```

When an \*arr call fails and `on_arr_failure` is `abort`, the torrent is queued and retried up to `max_attempts` times, `interval_seconds` apart.

---

## Notifications

Set these up under **Settings → Notifications**, which builds the entries for you and can send a test. See [Notifications](Notifications) for each service.

```yaml
notifications:
  apprise:
    targets:
      - id: 1
        service: ntfy                  # ntfy | pushover | telegram | discord | gotify | email | apprise
        fields: {topic: inspectarr-make-this-hard-to-guess, server: https://ntfy.sh}
        events: [action, quarantine, error, startup]
        enabled: true
  digest:
    enabled: false
    use_ollama: false
  summary:
    schedule: daily
    use_ollama: true
```

| Setting | Purpose |
|---|---|
| `notifications.apprise.targets` | The places to send messages to. Each has a `service`, its `fields`, its own `events` and `enabled`. |
| `targets[].events` | Any of `action`, `quarantine`, `error`, `dry_run`, `startup` (started, stopped, stopped unexpectedly), `summary` |
| `notifications.digest.enabled` | Send everything from one check as a single message |
| `notifications.digest.use_ollama` | Have the AI write that message |
| `notifications.summary.schedule` | `daily` or `weekly`. The summary goes to places that have `summary` in their events. |
| `notifications.summary.use_ollama` | Have the AI write the summary |

> **Upgrading?** An older config with `apprise.urls`, `apprise.notify_on`, `apprise.enabled` and `summary.enabled` is converted to `targets` the first time the web app starts.

---

## Prowlarr

Enables indexer health scoring, auto-reorder, auto-manage, and grab attribution. See [Prowlarr Indexer Scoring](Prowlarr-Indexer-Scoring) for the full explanation of each weight.

```yaml
prowlarr:
  enabled: true
  url: http://192.168.1.100:9696/prowlarr
  api_key: your_api_key
  base_priority: 10
  reorder_interval_hours: 24
  min_grabs_before_scoring: 10
  scoring:
    response_time_weight: 0.25
    failure_rate_weight: 0.30
    malicious_weight: 0.20
    grab_success_weight: 0.25
    auth_failure_mult: 3.0
    grab_failure_mult: 2.0
    query_failure_mult: 1.0
    rss_failure_mult: 0.5
    backoff_penalty: 20
    malicious_penalty_per_hit: 10
```


| Setting | Purpose |
|---|---|
| `prowlarr.enabled` | Master switch for indexer health scoring |
| `prowlarr.url` | Prowlarr URL including any base path |
| `prowlarr.api_key` | Prowlarr API key (Settings → General) |
| `prowlarr.base_priority` | Priority assigned to the top-ranked indexer; others count up from here |
| `prowlarr.reorder_interval_hours` | Hours between automatic priority reorders (default 24) |
| `prowlarr.min_grabs_before_scoring` | Minimum history records before an indexer is scored (default 10) |

### Scoring weights

Four weights that must sum to 1.0:

| Weight | Default | Measures |
|---|---|---|
| `response_time_weight` | 0.25 | Average API response time |
| `failure_rate_weight` | 0.30 | Weighted failure rate across failure types |
| `malicious_weight` | 0.20 | Rate of malicious content served |
| `grab_success_weight` | 0.25 | Ratio of successful grabs to total grabs |

Failure type multipliers control how heavily each failure type counts toward the failure rate sub-score:

| Multiplier | Default | Severity |
|---|---|---|
| `auth_failure_mult` | 3.0 | Auth failures — most severe |
| `grab_failure_mult` | 2.0 | Grab failures |
| `query_failure_mult` | 1.0 | Query failures (baseline) |
| `rss_failure_mult` | 0.5 | RSS failures — least severe |

Additional penalties:

| Setting | Default | Purpose |
|---|---|---|
| `backoff_penalty` | 20 | Points deducted if the indexer is currently in Prowlarr backoff |
| `malicious_penalty_per_hit` | 10 | Points deducted per confirmed malicious torrent |

### Ollama (AI scoring)

When enabled and configured, Ollama analyzes indexer data and produces an AI-powered health score. If AI is switched off, unreachable, or not configured, the deterministic formula above is used automatically.

```yaml
  ollama:
    enabled: false
    url: http://192.168.1.125:11434
    model: gemma3:latest
    timeout: 120
    cache_ttl_hours: 24
```

| Setting | Default | Purpose |
|---|---|---|
| `ollama.enabled` | `false` | **Master switch for every AI feature.** While false, no Ollama request is made at all and the other keys here are ignored. Existing installs that had a URL configured before this key existed stay enabled. |
| `ollama.url` | `""` | Ollama API endpoint. |
| `ollama.model` | `""` | Model name. Pick and [calibrate](AI-and-Model-Validation) it under **Settings → AI**. |
| `ollama.timeout` | 120 | Seconds — hard cutoff per scoring run. 300 is safer if models load cold. |
| `ollama.cache_ttl_hours` | 24 | How long an AI result is reused. The cache key includes the model and system prompt, so changing either always rescores. |
| `ollama.update_check_hours` | 24 | How often to check whether the model behind this name has been replaced. `0` disables. |
| `ollama.max_adjustment` | 30 | How far the AI may move Inspectarr's own score, either way. The AI never disables an indexer on its own. |
| `ollama.context_window` | 8192 | Context size sent as `num_ctx`. Set by Calibrate. |
| `ollama.max_indexers_per_call` | 25 | Indexers per request. Set by Calibrate. |
| `ollama.think` | per model | How the model thinks (off, on, low, medium, high). Set by Calibrate. |

All of these are editable under **Settings → AI**. Your own scoring instructions are kept there too (in the database, not this file). See [AI & Model Calibration](AI-and-Model-Validation).

> **Context size and batch size** are measured per model by **Calibrate** and applied with **Use this model**, so you rarely need to set them by hand.

### Auto-manage

Automatically disables indexers that consistently score below a threshold and re-enables them after a cooldown. Auto-manage runs after every scan cycle independently of the reorder interval.

```yaml
  auto_manage:
    enabled: false
    disable_threshold: 30.0
    consecutive_runs: 3
    cooldown_hours: 24
```

| Setting | Default | Purpose |
|---|---|---|
| `auto_manage.enabled` | `false` | Enable automatic disable/re-enable |
| `auto_manage.disable_threshold` | 30.0 | Health score below which an indexer is flagged |
| `auto_manage.consecutive_runs` | 3 | Must score below threshold this many consecutive cycles before being disabled |
| `auto_manage.cooldown_hours` | 24 | Hours before a disabled indexer is automatically re-enabled |

You can always manually override from the [Indexers](http://localhost:8585/indexers) page.

---

## Remediation

Controls what happens when a rule matches. Every finding is graded, the worst grade wins, and two thresholds split that grade into three outcomes. Full explanation in [Quarantine & Severity](Quarantine-and-Severity).

```yaml
remediation:
  operating_mode: automatic            # monitor | quarantine | automatic
  min_severity: LOW                    # act at or above this
  remediate_at: LOW                    # delete at or above this
  quarantine_timeout_minutes: 0        # 0 = hold indefinitely
  quarantine_timeout_action: release   # "release" or "remediate"
  severity_overrides: {}
```

| Setting | Default | Purpose |
|---|---|---|
| `remediation.operating_mode` | `automatic` | How far Inspectarr may act at all. `monitor` records findings and never acts; `quarantine` never deletes, holding instead; `automatic` applies the thresholds below. A **ceiling** — it never rewrites the thresholds and can only ever reduce an outcome. A banner shows on every page when it is not `automatic`. |
| `remediation.min_severity` | `LOW` | Lowest severity that is acted on. Anything below is recorded only. |
| `remediation.remediate_at` | `LOW` | Lowest severity that is deleted. Between the two, catches are quarantined. |
| `remediation.quarantine_timeout_minutes` | 0 | How long a hold lasts. `0` holds indefinitely. |
| `remediation.quarantine_timeout_action` | `release` | What an elapsed timeout does — `release` resumes, `remediate` deletes. |
| `remediation.track_replacements` | `true` | After deleting a release, watch whether the *arr replaces it, from which indexer, and whether that one passes too. Observational only. |
| `remediation.replacement_window_hours` | 72 | How long to watch before recording a rejection as never replaced. |
| `remediation.severity_overrides` | `{}` | Reclassify an extension or signal. Extension keys win over signal keys. |

Both thresholds default to `LOW`, which means everything flagged is deleted immediately and nothing is ever quarantined — the behaviour Inspectarr has always had. Raise `remediate_at` to open a review band.

```yaml
  severity_overrides:
    ".rar": LOW                   # RAR is routine in this library
    ".iso": CRITICAL              # a disc image never is
    "bad_filename_pattern": LOW   # trust these patterns less
```

The thresholds and timeout are editable under **Settings → Protection** (*How strict to be* and *Releases held for review*). `severity_overrides` has no form field — edit it with **Settings → System → All settings as text**.

---

## Web UI

```yaml
web:
  port: 8585
  scheduler_autostart: false
  auth:
    enabled: false
    username: admin
    password: pbkdf2:...   # stored as a hash; set it in Settings
```

| Setting | Default | Purpose |
|---|---|---|
| `web.port` | 8585 | HTTP port for the web UI (**requires restart** to change) |
| `web.scheduler_autostart` | `false` | Start the scan scheduler automatically when the web UI launches |
| `web.auth.enabled` | `false` | Require signing in. See [Authentication](Authentication) |
| `web.auth.username` | `admin` | Sign-in username |
| `web.auth.password` | none | Sign-in password, stored only as a hash. Set it under **Settings → System → Login**, or with `--reset-password` |

The API key for scripts is not a setting: it is created and revoked under **Settings → System → API key**.

---

## Advanced

These settings rarely need changing.

```yaml
logging:
  retention_days: 30
  level: INFO
```

| Setting | Default | Purpose |
|---|---|---|
| `logging.retention_days` | 30 | Days before old events (System → Events) and history are pruned |
| `logging.level` | `INFO` | `DEBUG` for verbose output |

The database and the event log are no longer settings: both live in `inspectarr.db` in the data folder (see the environment variables at the top of this page).
