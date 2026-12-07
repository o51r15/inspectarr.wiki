AI is entirely optional and **off by default**. Inspectarr scores indexers with its own weighted formula, and [detection, severity and remediation](Quarantine-and-Severity) never consult a model at all. A local [Ollama](https://ollama.com) model can add two things: an **adjustment** to each indexer's health score, with a one-line reason, and plain-English notification digests and summaries.

---

## The master switch

**Settings → AI** opens with a **Use a local AI model (Ollama) for indexer scoring and summaries** switch. While it is off:

- indexer AI scoring is skipped
- AI digests and summaries are skipped
- **no request is ever made to an Ollama server**
- the rest of the AI settings, and the AI options on the Notifications page, are greyed out

Turning it off does **not** erase anything: your server, model, calibration results and prompts stay, and switching back on restores exactly what you had.

```yaml
prowlarr:
  ollama:
    enabled: false     # master switch; ships off
    url: "http://192.168.1.10:11434"
```

---

## What the AI is allowed to do

The AI **advises**. Inspectarr scores each indexer from its own rules first, and the AI may only adjust that score:

- **Within a limit.** By default the AI may move a score 30 points either way. Change it under **Settings → AI → How much the AI can change a score** (Advanced): 10, 15, 20 or 30.
- **Never enough to switch an indexer off on its own.** Auto-disable needs Inspectarr's own score below the line as well. Measured on a real install, every model scored *below* Inspectarr's rules on average (one by 12.5 points), so an AI score alone would push borderline indexers off. Ordering in Prowlarr still uses the AI's score.
- **In the open.** Click a health score on the Indexers page: the breakdown shows Inspectarr's own score, what the AI changed, its reason, and whether the limit held it back.

Any AI failure (server down, timeout, an answer that can't be read) falls back to Inspectarr's own score.

```yaml
prowlarr:
  ollama:
    max_adjustment: 30        # points either way
    max_mean_deviation: 25    # a whole batch further off than this is thrown out
```

---

## Choosing a model: Calibrate

Not every model can do this job, and the ways they fail are quiet rather than loud: leaving indexers out of the answer, echoing the input back, or returning a confident number that follows nothing. **Calibrate** finds out, on your server, before you rely on a model.

**Settings → AI** lists every model on your Ollama server, best first. Each has **Calibrate**, **Results** and **Use this model**.

### What Calibrate does

1. **Grades the model.** It scores 14 test indexers whose right answers are known (they follow the points table in the scoring prompt), and the answer is graded out of 100:

   | Part | Points | What it checks |
   |---|---|---|
   | Accuracy | 60 | each indexer's score is in the expected range |
   | Order | 25 | the indexers are ranked in the right order |
   | Reasons | 15 | every score has a real reason, not an echo |

   An answer that leaves any indexer out fails outright, whatever its score. **The pass mark is 70.**
2. **Tries each way the model can think.** Off and on, or each level (low / medium / high) for models such as gpt-oss, twice each, and keeps the best. Some models score better thinking; others only get slower.
3. **Finds the batch size.** How many of *your* indexers the model handles in one request, and the context size that needs (4K to 32K, never more than the model supports).
4. **Sets a timeout** from the slowest real call: 2.5 times it, between 120 and 900 seconds.

The result is a score out of 100 and a set of settings. **Use this model** applies them: model, thinking, context size, indexers per call and timeout. Nothing switches by itself.

### The ranking

Models are listed by score. Among models within 2 points of the best, the one that **fits on your graphics card** (pick your card at the top of the page) and **answers fastest** comes first. Each model shows its score, speed, where it ran (GPU or CPU) and a **Results** panel with what Calibrate tried and why it chose what it did, plus earlier runs.

### Calibrate all, and overnight

**Calibrate all…** tests several models one after another, now or **tonight** (Advanced → Testing models sets the hour). Runs can be paused, resumed and cancelled, and carry on after a restart. Calibration waits for live scoring to finish, so they never compete for the AI server.

Models newly added to the server are noticed (checked every 6 hours) and calibrated overnight on their own, unless you turn that off. If a calibrated model clearly beats the one in use, a banner says so; switching is still your click.

### Results belong to a server

A model's score and batch size are properties of the **model and the machine together**. Results are kept per Ollama server: change the server URL and you see that server's results; switch back and the old ones return.

Re-calibrate when you change server, when its hardware changes (a GPU added or removed), after `ollama pull` replaces a model, or when your indexer count grows a lot.

### Community versions of a model

A re-upload of a model ("uncensored", "abliterated", a different quantization) is a different model. In testing, two re-uploads of `gpt-oss:20b` failed while the original scored 93: one was saved uncompressed (F16), about three times the size, and ran mostly on the CPU; the other's template had lost the model's thinking levels. Calibrate them like any new model rather than assuming they behave like the original.

---

## Settings for the model in use

Calibrate sets these when you choose a model. Change them only if you know why:

| Setting | What it is |
|---|---|
| **Context size** | How much text the model can hold per request (`context_window`, sent as `num_ctx`). Moving it away from what was measured marks the model for re-calibration. |
| **How the model thinks** | Off / on / low / medium / high, as the model supports. |
| **Indexers per call** | `max_indexers_per_call`. How many the model reasons about reliably in one request, which is lower than how many *fit*. |

---

## Scoring instructions (your own prompt)

**Settings → AI → Scoring instructions** (Advanced). The **Default** is built in and can be read but not edited, so updates can keep improving it. **New prompt** makes *Prompt 1*, *Prompt 2*… as a copy of the Default for you to change. Exactly one is used for scoring.

A prompt is only the **instructions**. The **answer format** (the JSON Inspectarr reads) is always added after them, for every prompt, and is shown read-only, because without it Inspectarr can't read the answer at all.

**Test this prompt** grades it on the 14 test indexers with each chosen model's calibrated settings, next to that model's Default score. Results are kept per prompt, and marked when the prompt has changed since. The test grades against the Default's points table, so if your prompt changes the points on purpose, a lower score means it disagrees with the built-in table, not that it is worse.

Calibrate and the model ranking always use the Default, so scores stay comparable between models.

> **Upgrading?** The old `prowlarr.ollama.system_prompt` setting moves out of the main settings at start. A copy of the Default is simply removed; anything else becomes a prompt named "from config.yaml" and stays in use.

---

## Model updates

Inspectarr checks whether a newer build of your model has been published, and can pull it for you. The check costs one request and downloads nothing.

| Badge | Meaning | What to do |
|---|---|---|
| *Model changed since calibration* | The build installed locally is not the one calibrated | Re-calibrate |
| *Newer build available upstream* | A newer build is published | Pull it, then re-calibrate |

Pulling runs in the background with a progress bar; scoring keeps using the current build until it finishes. The scoring cache is keyed on the model's build as well as its name, so a re-pulled model never serves the previous build's scores.

```yaml
prowlarr:
  ollama:
    auto_update_check: true    # false to never ask the registry
    update_check_hours: 24
```

`auto_update_check` is the one check that leaves your network, so it is opt-out.

---

## AI notifications

Independently of scoring, the model can write notification digests and the daily or weekly summary in plain English (`notifications.digest.use_ollama`, `notifications.summary.use_ollama`). See [Notifications](Notifications).

Asking for prose does not guarantee prose: a model fine-tuned on a structured task may answer in its own JSON. Inspectarr checks the shape of the answer and, if there is nothing readable in it, sends its own plain summary instead. Length is capped, not just requested.

---

## Related

- [Prowlarr Indexer Scoring](Prowlarr-Indexer-Scoring): what the AI adjusts
- [Configuration](Configuration): every `prowlarr.ollama` key
