Inspectarr can score your torrent indexers by health and automatically reorder them in Prowlarr so the best performers get the highest priority. NZB indexers are never touched.

## How it works

1. **Data collection** — Inspectarr pulls stats from Prowlarr's API: average response time, query/grab/RSS/auth counts and failures, and backoff status. It also tracks malicious content hits from its own scan results.
2. **Scoring** — Each indexer gets a health score from 0–100% based on four weighted sub-scores plus penalties and trend data.
3. **Reorder** — The healthiest indexer is assigned `base_priority`, the next gets `base_priority + 1`, and so on. Ignored indexers keep their current priority.
4. **Auto-manage** — Optionally, indexers that consistently score below a threshold are automatically disabled, then re-enabled after a cooldown.

## Health score formula

```
Health = rt×w_rt + fr×w_fr + m×w_m + gr×w_gr − backoff + trend
```

Clamped to [0, 100].

### Sub-scores

On the Indexers page these are the four named parts you see when you click a score:
**Speed** (`rt`), **Searches** (`fr`), **Downloads** (`gr`) and **Safety** (`m`), each out of 100
with its share of the score, plus the *paused* and *trend* adjustments.

| Sub-score | Default weight | Formula | Notes |
|---|---|---|---|
| Response time (`rt`) | 0.25 | `100 × (1 − log(1+avg_ms) / log(1+5000))` | Logarithmic curve — gentle on fast indexers, harsh on slow ones |
| Failure rate (`fr`) | 0.30 | `(1 − weighted_failure_rate) × 100` | Weighted across failure types (see multipliers below) |
| Malicious (`m`) | 0.20 | `100 − (malicious_hits/grabs) × 100 × penalty_per_hit` | Uses malicious *rate*, not raw count |
| Grab success (`gr`) | 0.25 | `grab_success_rate × 100` | Successful grabs ÷ total grabs |

### Failure type multipliers

Not all failures are equal. Auth failures are weighted 6× more heavily than RSS failures:

| Type | Multiplier | Rationale |
|---|---|---|
| Auth | 3.0 | Indexer is fundamentally broken |
| Grab | 2.0 | Direct impact on downloads |
| Query | 1.0 | Baseline |
| RSS | 0.5 | Least impactful |

### Penalties

| Penalty | Default | Effect |
|---|---|---|
| `backoff_penalty` | 20 | Flat deduction if the indexer is in Prowlarr's backoff state |
| `malicious_penalty_per_hit` | 10 | Multiplied by the malicious rate in the malicious sub-score |

### Trend

Inspectarr records each indexer's health score over time. The trend value (positive = improving, negative = declining) is added directly to the raw score before clamping. This means an indexer on a downward trend gets penalized even if its current metrics look okay, and a recovering indexer gets a small boost.

## AI scoring (Ollama)

When AI is on and a model is chosen under **Settings → AI**, Inspectarr sends the indexer data to the model, which may **adjust** each indexer's score and gives a one-line reason.

- The adjustment is limited: 30 points either way by default (`prowlarr.ollama.max_adjustment`, also in Settings → AI, Advanced).
- Click a score on the Indexers page to see Inspectarr's own score, what the AI changed, its reason, and whether the limit held it back.
- If Ollama is unreachable or the answer can't be read, Inspectarr's own score is used.

**Caching:** results are cached by a hash of the input, the model and its build, and the scoring prompt, and reused until `cache_ttl_hours` (default 24) expires.

See [AI & Model Calibration](AI-and-Model-Validation) for choosing and calibrating a model.

## Auto-manage

When `prowlarr.auto_manage.enabled` is `true`, Inspectarr runs auto-manage checks after every scan cycle (independent of the reorder interval):

1. If an indexer scores below `disable_threshold` for `consecutive_runs` consecutive cycles, it is automatically disabled in Prowlarr. When the AI has scored it, Inspectarr's own score must be below the threshold too: the AI can't switch an indexer off on its own.
2. After `cooldown_hours`, if the indexer's score has recovered above the threshold, it is automatically re-enabled.

You can always manually enable or disable an indexer from the [Indexers](http://localhost:8585/indexers) page — manual overrides are respected.

## Replacement tracking

A health score tells you how an indexer *performs*. It cannot tell you what
happens after it serves you something bad — and those are different questions.

When Inspectarr deletes a release, it records who served it and then watches
the *arr to see what arrives next:

| Outcome | Meaning |
|---|---|
| **Replaced cleanly** | A replacement was grabbed and imported without being flagged. |
| **Replacement also bad** | The next release was flagged too. The cycle repeated. |
| **Never replaced** | Nothing arrived before the window closed. |

Results appear on **Indexers → Stats**, grouped by the indexer that served the
*bad* release — the question is "when this indexer fails, does the failure get
fixed", which is a property of the indexer that failed, not the one that
rescued it.

The distinction that matters is between the last two rows. An indexer whose
mistakes are quickly replaced by good releases is an ordinary indexer having an
ordinary bad day. An indexer whose mistakes are never replaced at all is
costing you the episode, not just the download — and nothing else in the UI
surfaces that.

### Recovery rate

The percentage counts **settled** cases only. Watches still waiting are
excluded rather than counted as failures, so a new install shows `—` rather
than a misleading 0%.

### Configuration

```yaml
remediation:
  track_replacements: true       # default
  replacement_window_hours: 72   # give up after this long
```

Tracking is purely observational — it never causes or prevents an action. It
costs a small number of extra *arr API calls, polled with a backoff that widens
as a watch ages (10 minutes, then 20, 40, 80… capped at 6 hours), so a
rejection costs roughly ten checks over three days rather than one per scan.
Set `track_replacements: false` for none at all.

### Lidarr is not tracked

Replacement tracking needs history scoped to a single episode, movie or album.
The endpoint that provides this differs per app, and the obvious symmetric
guess is wrong for both Sonarr and Radarr — each app's wrong form returns
`HTTP 200` with plausible but unfiltered data rather than an error.

Because that failure is silent and would attribute a replacement to the wrong
media, Inspectarr verifies every response is genuinely scoped and refuses it
otherwise. Lidarr's endpoint could not be verified against a live instance, so
replacement tracking is switched off for it rather than guessed. Detection,
blocklisting, quarantine and scoring are all unaffected.

---

## Position model

Inspectarr uses a two-tier position model:

- **Protocol filter** — NZB indexers are filtered out at the data layer (`protocol == "torrent"`). They are never scored, reordered, or touched.
- **Pinned** — Tick **Pin** on the Indexers page to lock a torrent indexer at its current priority. Ignored indexers are skipped during reorder; free indexers fill the remaining priority numbers around them.

## Indexers page

The web UI Indexers page shows all torrent indexers with their current scores. Actions available:

- **Rescore** — Recalculates health scores without changing anything in Prowlarr
- **Reorder & Sync** — Applies scores as Prowlarr priorities, then syncs the new order to Sonarr, Radarr, and Whisparr
- **Health score** — Click it to see its parts and what the AI changed
- **Pin** — Locks an indexer at its current priority
- **Reset** — Clears grabs, malicious hits, and cached scores for an indexer
- **Enable/Disable** — Manually toggle an indexer's enabled state in Prowlarr
