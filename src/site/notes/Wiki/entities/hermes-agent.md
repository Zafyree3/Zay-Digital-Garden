---
{"dg-publish":true,"permalink":"/wiki/entities/hermes-agent/","title":"Hermes Agent","tags":["agent","automation","tool"],"created":"2026-08-10T00:00:00.000+08:00","updated":"2026-08-10T00:00:00.000+08:00","dg-note-properties":{"title":"Hermes Agent","created":"2026-08-10T00:00:00.000+08:00","updated":"2026-08-10T00:00:00.000+08:00","type":"entity","tags":["agent","automation","tool"],"sources":["raw/articles/pod-shirt-business-2026.md"],"confidence":"high"}}
---
# Hermes Agent

## What it is
The always-on AI assistant (by Nous Research), running 24/7 on a Linux laptop
as a Telegram gateway. It manages cron jobs (daily S&P briefing, idea garden
nudges), drives the Obsidian vault + published digital garden, and maintains
this wiki.

## What it does
- Research + builds: shirt-venture research, DRM deep-dive, PKM setup
- Automation: vault maintenance, digital garden publishing, packing-list
  tracking, daily briefings
- Integration: reads/writes the Obsidian vault, calls [[Wiki/entities/ollama\|ollama]] for local
  AI, publishes the website, files ideas into daily notes

## Why it matters
The orchestrator of the whole [[Wiki/concepts/agentic-ai\|agentic-ai]] stack — the "agent" in
"agentic". This wiki is its shared memory layer: it writes here so any
future session (or agent) can pick up context instantly.

## Related
**Source captures:** hermes-memory-providers-2026 · tailscale-hermes-2026
- [[Wiki/concepts/agentic-ai\|agentic-ai]] — the pattern it embodies
- [[Wiki/entities/ollama\|ollama]] — its local inference engine