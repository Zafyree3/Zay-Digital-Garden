---
{"dg-publish":true,"permalink":"/wiki/entities/ollama/","title":"Ollama","tags":["agent","model","local-ai","tool"],"created":"2026-08-10T00:00:00.000+08:00","updated":"2026-08-10T00:00:00.000+08:00","dg-note-properties":{"title":"Ollama","created":"2026-08-10T00:00:00.000+08:00","updated":"2026-08-10T00:00:00.000+08:00","type":"entity","tags":["agent","model","local-ai","tool"],"sources":["raw/articles/pod-shirt-business-2026.md"],"confidence":"high"}}
---
# Ollama

## What it is
Local LLM server on this laptop (RTX 3070, 8GB) — runs models privately at
`http://localhost:11434`, no cloud.

## Models in use
- **phi4-mini-stable** — chat (tuned, ~7.7GB/85% GPU, ~8s/turn)
- **qwen2.5vl:3b-8k** — vision (8k-ctx variant; reads clean crops well;
  gemma3:4b tested slower + less accurate)
- **nomic-embed-text** — embeddings (768-dim) for vault Q&A
- Others: qwen3:4b, gemma3:4b (multimodal)

## Why it matters
The private inference backbone for [[Wiki/concepts/agentic-ai\|agentic-ai]]: Smart Connections
(Obsidian), Copilot vault Q&A, and Hermes auxiliary tasks all route through
Ollama so nothing leaves the machine.

## Related
- [[Wiki/concepts/agentic-ai\|agentic-ai]] — the system it powers
- [[Wiki/entities/hermes-agent\|hermes-agent]] — the orchestrator that calls it
- [[Wiki/entities/jev\|jev]] — a calibrated **decision** model (System One layer); see the note