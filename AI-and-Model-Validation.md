AI is entirely optional and **off by default**. Inspectarr scores indexers with a deterministic weighted formula on its own, and [detection, severity and remediation](Quarantine-and-Severity) never consult a model at all. Ollama adds an advisory overlay on top of indexer scoring, plus natural-language notification digests.

---

## The master switch

**Settings → AI** opens with an **Enable AI features** toggle. Everything else on the page depends on it.

While it is off:

- indexer AI scoring is skipped and unavailable on the Indexers page
- AI notification digests and periodic summaries are skipped
- **no request is ever made to an Ollama server**
- the rest of the AI settings, and the Ollama options on the Notifications page, are greyed out

Turning it off does **not** erase anything. Your URL, model and system prompt stay on disk, so switching back on restores exactly what you had.

Detection, severity grading, quarantine and remediation are unaffected either way — none of them use AI.

```yaml
prowlarr:
  ollama:
    enabled: false     # master switch; ships off
```

> **Upgrading?** If AI was already working before this switch existed, it stays on — a configured URL is treated as enabled unless you say otherwise. Only new installs start disabled.

---

## Setup

Turn the switch on first; the fields below stay disabled until you do.

| Setting | Purpose |
|---|---|
| **Enable AI features** | Master switch. Off by default. |
| **Ollama URL** | Base URL of your Ollama server, e.g. `http://192.168.1.10:11434`. |
| **Timeout** | Hard cutoff per scoring run, in seconds. Allow extra on the first run after a model swap — the model has to load. |
| **Model** | Which model performs scoring. Populated live from Ollama. |
| **Cache TTL** | How long an AI result is reused for identical input. |
| **Model update check** | How often to check whether your model has been replaced. `0` disables. |
| **System prompt** | The scoring prompt. Loads with the built-in default; edit to customise. |

A **Test Connection** button confirms the URL before you rely on it.

```yaml
prowlarr:
  ollama:
    enabled: true
    url: "http://192.168.1.10:11434"
    model: "qwen2.5:7b-instruct"
    timeout: 300
    cache_ttl_hours: 24
    update_check_hours: 24
    system_prompt: ""      # empty = built-in default
```

---

## Model validation

Not every model can do this job, and the ways they fail are quiet rather than loud. A model with too small a context window does not error — it loses the scoring instructions and returns fabricated data that looks like a valid score. Others return the right shape with the wrong key names, or echo the input back as "reasoning".

Validation catches all of that **before** a model can be selected.

### The three tests

**1. Discrimination.** One unambiguously good indexer and one unambiguously bad one, scored in a single call. The model must rate the good one ≥ 70, the bad one ≤ 40, **and** separate them by at least 25 points.

The margin matters: a model scoring them 55 and 50 orders them correctly while being useless. This also catches models that return a constant, and models with an inverted scale.

**2. Schema compliance.** Every returned entry must carry a numeric `health_score` in range and a non-empty `reasoning` string that is not simply the input echoed back.

**3. Context capacity.** Synthetic indexers matching **your actual indexer count** are sent in one prompt, and every one must come back with no invented IDs.

This is the test that matters most. Because it is sized to your deployment, "passed" means passed *here* — not in the abstract.

### Running it

**Settings → AI → Validate.** Selecting a model in the dropdown chooses a *candidate*; it is not applied until you click Apply.

Validation takes one to a few minutes: a cold model load plus two scoring calls, one at full indexer count. It runs in the background — you can leave the page. Only one validation runs at a time.

### The gate

A model that has not passed **cannot be applied** by accident. Apply on an unvalidated model does not start a validation run; it explains the situation and offers **Cancel** or **Apply anyway**.

Applying anyway records the model as `forced` — distinct from `failed`, because you chose it knowingly. A later successful validation supersedes that.

### Reading the results

Each model shows as `✓ validated`, `✗ failed`, `⚠ forced`, or `— untested` in the dropdown, with per-test detail below it and a comparison table of every model you have tested — model, per-test results, average response time, and date.

That table is the practical way to answer "which of these models actually works here", especially when hunting for one model that serves several applications.

### Model updates

If the model behind a name is replaced (a re-pull of the same tag), the stored digest no longer matches and Inspectarr flags it so you can re-validate. It checks the local digest only and never pulls — the check is free and changes nothing on your Ollama host.

---

## AI indexer scoring

When a URL and model are configured, Inspectarr sends all indexer data in one batch and the returned scores replace the deterministic ones. See [Prowlarr Indexer Scoring](Prowlarr-Indexer-Scoring).

Results are cached by a hash of the payload **plus the model and system prompt**, so changing either always rescores rather than silently reusing the previous model's answers.

### Context requirements

Measured against 39 indexers, the scoring prompt is roughly **5,700 tokens**. A 4k-context model cannot hold it and will fail validation's context test. **8k is the practical minimum; 16k is comfortable.**

---

## AI notifications

Independently of scoring, Ollama can narrate notification digests and periodic summaries — `notifications.digest.use_ollama` and `notifications.summary.use_ollama`. Both controls are disabled on the Notifications page until AI is enabled and an Ollama URL is configured. See [Notifications](Notifications).

---

## Related

- [Prowlarr Indexer Scoring](Prowlarr-Indexer-Scoring) — what the AI score overlays
- [Configuration](Configuration) — every `prowlarr.ollama` key

---

## Model updates

Inspectarr checks whether a newer build of your model has been published, and
can pull it for you.

The check costs one request and never downloads anything to find out — Ollama's
local model digest happens to be the hash of the published manifest, so
comparing them is enough. The badge tells you **which** kind of update it
found, because they call for opposite responses:

| Badge | Meaning | What to do |
|---|---|---|
| *Model changed since validation* | The build installed locally is not the one you validated | Re-validate |
| *Newer build available upstream* | A newer build is published | Pull it, then re-validate |

Pulling runs in the background with a progress bar and can be several
gigabytes; scoring keeps using the current build until it finishes. **The new
build is not validated** — a different build of the same name can score
differently, which is the entire reason the validation gate exists.

```yaml
prowlarr:
  ollama:
    auto_update_check: true    # ask the registry; false to never call out
    update_check_hours: 24     # how often to check
```

`auto_update_check` is the one check that leaves your network, so it is
opt-out. Everything else Inspectarr does with Ollama stays on your LAN.

Cached AI scores cannot go stale across a rebuild: the scoring cache is keyed
on the model's digest as well as its name, so a re-pulled model can never
serve the previous build's scores.

---

## Small context windows

Scoring used to send every indexer in one prettified prompt. At 37 indexers
that is roughly 5,500 tokens, so a model with a 4k window lost the
instructions and returned invented data instead of erroring.

The prompt is now compact and uses short field names — about 3,000 tokens for
the same 37 — and Inspectarr splits the work across several calls when
needed, merging the results. You do not have to do anything; it simply takes
a little longer when it splits.

### Fitting the window is not the whole story

This is worth knowing if you are choosing a model. Measured on
`qwen2.5-coder:7b`:

| Indexers | Window | Result |
|---|---|---|
| 25 | 4k | All 25 scored correctly |
| 30 | 4k | **Echoes the input back** instead of scoring — in 3 seconds, with the window barely half full |
| 37 | 8k | Well-formed JSON that **silently leaves five out** |

The last row is the one to watch for. It looks exactly like success: nothing
errors, the response parses, and the missing indexers quietly keep their
deterministic score.

So how many indexers a model will actually *reason about* is a separate limit
from how many *fit*, and it is much lower.

```yaml
prowlarr:
  ollama:
    context_window: 4096         # also sent to Ollama as num_ctx
    max_indexers_per_call: 25    # the item limit, not the token limit
```

Both are properties of your model. If yours is larger, raise them and re-run
validation — the context test is exactly the check that tells you whether it
copes.
