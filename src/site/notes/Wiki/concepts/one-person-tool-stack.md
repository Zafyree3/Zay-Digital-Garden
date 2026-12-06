---
{"dg-publish":true,"permalink":"/wiki/concepts/one-person-tool-stack/","title":"A one-person tool stack, chosen by two rules","tags":["concept","tooling","selfhosted","privacy"],"created":"2026-12-06T00:00:00.000+08:00","updated":"2026-12-06T00:00:00.000+08:00","dg-note-properties":{"title":"A one-person tool stack, chosen by two rules","created":"2026-12-06T00:00:00.000+08:00","updated":"2026-12-06T00:00:00.000+08:00","type":"concept","tags":["concept","tooling","selfhosted","privacy"],"sources":[],"confidence":"high"}}
---
# A one-person tool stack, chosen by two rules

A list of installed software is not a stack. A stack is a set of *capabilities* you
can name, each with one tool behind it. The test for any new arrival is not "is this
good?" — most tools are good — it is "which named capability is missing, and what does
this replace?"

## The layers

| Layer | The job | What it looks like when it's working |
| --- | --- | --- |
| **Assistant** | Long-running automation: schedules, filing, capture, research | You ask for an outcome, not a sequence of clicks |
| **Local models** | Private text work — anything you would not paste into a website | It answers with the network unplugged |
| **Notes** | Durable knowledge, one file per idea, linked | You can answer "what did I conclude about X" a year later |
| **Reading** | Getting books onto a device and keeping your place | Progress survives a device swap |
| **Automation** | Recurring jobs on a schedule, with a paper trail | A job that fails tells you, and does not fail silently |
| **Access** | Reaching the machine from elsewhere | No open port, per-device grant |

One tool per layer is the target. Two tools doing the same job means one of them is
quietly rotting, and you find out which when you need it.

## Rule one: private things stay local

Anything that would identify a person — bank data, health notes, training records,
family documents — runs on hardware you control, or it does not run. This is not
ideology, it is a data-retention question: a hosted service's copy outlives your
account, and "delete" means "we will eventually".

The practical version: a local model for private text, a self-hosted budget app for
money, and a hard rule that free-tier per-token AI gateways are for **benchmarking
only** — never for anything you would mind being retained. A free tier is not a
privacy tier; it is a subsidy with an unclear business model.

## Rule two: prefer the cheap boring option

Cheap and boring wins on maintenance, which is the only cost that compounds for a
one-person stack.

- A virtualenv beats a container for a single script. Containers earn their keep when
  something must *move between machines*, or when its dependencies conflict — so:
  containerise the services, keep the editor, browser and GUI tools native.
- Official sources beat fan translations for anything you will re-derive work from,
  because the version numbers actually correspond to something.
- Paper money beats real money. Automation runs against a paper account until its
  record is better than chance, measured honestly.
- The boring database beats the interesting one you will have to migrate off.

## Decay is the default

Every tool you stop using is an unpatched surface and a backup you are still paying
for. So there is a third, unstated rule: **things get removed.**

- Media fetched to watch or read is temporary unless it is being kept deliberately.
- A tool that has not been opened in a quarter gets deleted, not "kept just in case"
  — reinstalling is cheap, and the decision to reinstall is the same decision as
  deciding to use it.
- Two tools that overlap: pick one, write down why, delete the other. The note is what
  stops you re-adopting the loser in six months.

## Related
- [[Wiki/concepts/home-services-stack\|What I self-host]] — the same thinking applied to services
- [[Wiki/concepts/remote-access-without-open-ports\|Reaching a home service]] — the access layer
- [[Wiki/entities/ollama\|ollama]] · [[Wiki/entities/hermes-agent\|hermes-agent]] — the local layers
- [[Wiki/concepts/agentic-ai\|Agentic AI]] — why the assistant layer is worth having
- [[Wiki/concepts/personal-knowledge-management\|Personal Knowledge Management]] — the notes layer