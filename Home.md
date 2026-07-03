Welcome to the Inspectarr wiki. Inspectarr is a self-hosted torrent watchdog for the \*arr ecosystem. It polls qBittorrent, detects fake or malicious downloads that match configurable rules (for example an `.exe` masquerading as a TV episode), blocklists them in Sonarr, Radarr, or Lidarr so the release is never retried, deletes the torrent and its files, and notifies you via Pushover.

It also scores your Prowlarr torrent indexers by health — response time, failure rate, and malicious content served — automatically reorders them so your best indexers are searched first, and tracks per-indexer grab and malicious-hit statistics over time. When a local [Ollama](https://ollama.com) instance is configured, AI-powered scoring gives the LLM the final say on each indexer's health.

The [FAQ](FAQ) is a good place to start if you're new. For setup, see [Installation](Installation).

---

## Getting started

- [Installation](Installation) — Docker, systemd, and bare-Python setup; updating
- [Configuration](Configuration) — every config option explained
- [Rules](Rules) — how detection rules work and how to write them
- [FAQ](FAQ) — common questions about detection, blocklisting, and attribution

## Core features

- [Detection and Actions](Detection-and-Actions) — what Inspectarr looks for and what it does when it finds a match
- [Prowlarr Indexer Scoring](Prowlarr-Indexer-Scoring) — health scoring, auto-reorder, and the grab/malicious stats
- [Web UI](Web-UI) — a tour of the dashboard and every page
- [Notifications](Notifications) — Pushover setup and event types

## Reference

- [CLI Usage](CLI-Usage) — running one-off scans and flags
- [Authentication](Authentication) — enabling HTTP basic auth on the web UI
- [Troubleshooting](Troubleshooting) — diagnosing detection, attribution, and connection problems
