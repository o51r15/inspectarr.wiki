Inspectarr can tell you when it catches a bad release, when something goes wrong, and when it stops. Notifications are optional; set them up under **Settings → Notifications**.

---

## Places to send messages

Add one or more **places**. Each has its own list of events, so removals can go to your phone and the daily summary to email.

To add one, pick a service and fill in one or two fields. Inspectarr builds the address for you:

| Service | You fill in | Notes |
|---|---|---|
| **ntfy** (recommended) | nothing: a private topic is made for you | Free phone app, no sign-up. Scan the QR code with the ntfy app. Optional own server and access token. |
| **Pushover** | your user key, an app token | Pushover app (paid once). |
| **Telegram** | bot token, your chat ID | Create a bot with @BotFather; get your ID from @userinfobot. |
| **Discord** | webhook URL | Channel settings → Integrations → Webhooks. |
| **Gotify** | server, app token | Your own Gotify server. |
| **Email** | your address, an app password | Gmail, Outlook, Yahoo and most others. Use an app password, not your normal one. |
| **Other (Apprise URL)** | any [Apprise URL](https://github.com/caronc/apprise/wiki) | 100+ services. |

Press **Send test** before saving. Each place's card then shows when it last sent a message, or **why the last one failed** in plain words (for example "Discord turned the message down (HTTP 401): the token is probably wrong"). **Pause messages to this one** stops it without removing it.

Anyone who knows an ntfy topic can read its messages, which is why the topic Inspectarr makes is long and random.

---

## What to send

| Event | Sent when |
|---|---|
| A bad release was removed or blocked | A release is blocklisted and deleted |
| A release is waiting for my review | A release is held for review (also sent to places that only ticked removals, since a hold waits on you) |
| Something went wrong | A service is unreachable, a removal or retry failed |
| A release would have been removed | A match is found while watching only |
| Inspectarr started, stopped, or stopped unexpectedly | See below |
| The daily or weekly summary | The summary is due (set daily or weekly under **Summaries**) |

### Stopped, and stopped unexpectedly

Inspectarr says when it is stopped (`docker stop`, a restart). A crash, a power cut or the machine killing it for memory can't send anything at that moment, so the next start reports that it **restarted after an unexpected stop**, and when it was last running.

---

## Summaries and grouped alerts

- **Summaries**: how often (daily or weekly), and whether the AI writes it in plain English. Sent to the places that ticked the summary.
- **Group alerts** (Advanced): send everything from one check as a single message, optionally written by the AI. Each place gets only the events it asked for.

The AI options are greyed out until AI is enabled under [Settings → AI](AI-and-Model-Validation).

---

## As text

The Settings page writes this for you; it is shown for reference, as it appears under **Settings → System → All settings as text**. Tokens and passwords are masked there and never sent to the browser.

```yaml
notifications:
  apprise:
    targets:
      - id: 1
        service: ntfy
        fields: {topic: inspectarr-make-this-hard-to-guess, server: https://ntfy.sh}
        events: [action, quarantine, error, startup]
        enabled: true
      - id: 2
        service: apprise
        fields: {url: "pover://user@token"}
        events: [summary]
        enabled: true
  digest:
    enabled: false
    use_ollama: false
  summary:
    schedule: daily          # or weekly
    use_ollama: true
```

Event keys: `action`, `quarantine`, `error`, `dry_run`, `startup`, `summary`.

> **Upgrading from v2.0 or earlier?** The old `urls:` list and `notify_on:` are converted the first time the web app starts: each URL becomes an "Other (Apprise URL)" place with the events you had, plus the summary if it was on. Nothing needs doing by hand.

---

## Error deduplication

If a service stays down, the error message is sent once, not every cycle; it is sent again only after the problem clears and comes back.
