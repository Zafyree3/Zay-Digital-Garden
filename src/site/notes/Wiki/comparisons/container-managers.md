---
{"dg-publish":true,"permalink":"/wiki/comparisons/container-managers/","title":"Container managers — Portainer, Arcane, Dockge (and whether to run one)","tags":["comparison","tool","docker","selfhosted","research"],"created":"2026-11-25T00:00:00.000+08:00","updated":"2026-11-25T00:00:00.000+08:00","dg-note-properties":{"title":"Container managers — Portainer, Arcane, Dockge (and whether to run one)","created":"2026-11-25T00:00:00.000+08:00","updated":"2026-11-25T00:00:00.000+08:00","type":"comparison","tags":["comparison","tool","docker","selfhosted","research"],"sources":["https://github.com/portainer/portainer","https://www.portainer.io/blog/portainer-3-is-kubernetes-first-not-kubernetes-only","https://github.com/getarcaneapp/arcane","https://getarcane.app"],"confidence":"high"}}
---
# Container managers — Portainer, Arcane, Dockge

## What the category is

A **container manager** is a web UI plus a REST API in front of the Docker daemon.
It runs nothing itself: it talks to `/var/run/docker.sock` (or to a small **agent**
installed on another machine) and gives you a control surface over what Docker is
already doing.

What they all give you:

- **Containers** — start, stop, restart, inspect, exec a shell inside
- **Compose stacks** — create, edit and deploy `compose.yaml` from a browser
- **Images / volumes / networks** — pull, prune, see what is attached to what
- **Live logs and resource graphs** — CPU, memory, network per container
- **Remote hosts** — one agent per machine, so laptop + mini PC appear in one pane
- **Users and permissions** — several logins, different rights (usually a paid tier)
- **Image vulnerability scans** — CVE list per image before deploying
- **API access** — anything the UI does is scriptable (OpenAPI)

**What they are not:** not an orchestrator, not config management, and not GitOps.
A UI click is an imperative change to a running daemon and does **not** write back to
the compose file. That is the trap: a manager that keeps stacks in its own database
quietly becomes the real source of truth, and the git-tracked compose files become
decoration — which is exactly what the mini-PC portability plan depends on.

## Portainer — the incumbent

`portainer/portainer`, ★38.9k, zlib licence, since 2016. The default for years:
containers, stacks, registries, Swarm *and* Kubernetes, agent-based multi-host, app
templates, RBAC in the Business tier.

**Status as of Nov 2026 (from Portainer's own blog, verified):** Portainer 3 is
Kubernetes-first and **has no Community Edition**. **CE 2.45 is the last CE release**,
and it stops receiving fixes when 2.45 LTS reaches end of support. The free
Docker-focused branch is frozen — it works today but is a dead end for a new
self-hoster. This is why the hobbyist conversation moved to Arcane and Dockge.

## Arcane — the current favourite

`getarcaneapp/arcane`, ★10.4k, **BSD-3-Clause**, Go + SvelteKit, created Apr 2025,
v3 shipped Nov 2026. Install is one container: port **3552**, the Docker socket, one
data volume, `ARCANE_ENCRYPTION_KEY` in the environment.

Same ground as Portainer CE (containers, compose projects, images, volumes, networks,
live logs, CPU/mem/net graphs, agents for remote hosts, vulnerability scans, REST API
+ OpenAPI), plus the reasons people switch:

- **Git-backed stacks** — point it at a directory or repo of compose files, so git
  stays authoritative instead of the UI's internal database
- **Auto-update** when a new image tag appears
- **Prune button**, and a mobile app (beta)
- BSD-3 and no CE/BE split to get burned by ("always free, forever" is the pitch)

Self-reported telemetry on getarcane.app: ~15.7k instances, 57% managers / 40% agents.

## The rest of the field

| Tool | Shape |
| --- | --- |
| **Dockge** | Minimal, compose-file-native — it **reads the files on disk**, no database, no stack abstraction. Closest to a git-tracked workflow. |
| **Komodo** | Compose + builds + deployments, more CI/CD-flavoured |
| **Coolify / Dokploy** | PaaS-style: deploy from a git push, handle reverse proxy and TLS |
| **CasaOS / Runtipi / Yacht** | App-store style, curated catalogues, more opinionated |

## Verdict (2026-11-25): not adopting one now

Reasons, in order:

1. **Six services, one host.** `docker compose ps/logs` plus systemd already covers it;
   the UI earns its keep at two or more hosts, or when someone else needs to restart
   Jellyfin.
2. **Drift risk is worse than the convenience.** Compose-in-git is the source of truth;
   a database-backed UI would make that a lie.
3. **Not on Portainer CE** regardless — that branch is frozen.

**Revisit when:** the mini PC arrives and there are genuinely two hosts (laptop becomes
the on-demand GPU node). Then **Dockge** if a UI that edits the real files is wanted, or
**Arcane with git-backed stacks** if the fuller dashboard and agents are worth it.

**Cheapest test:** run Arcane for an afternoon on the laptop — one compose file and a
port. Delete it if it earns nothing. Do not make it load-bearing before the second host
exists.

## Security note

Mounting `docker.sock` is **root-equivalent on the host** — whoever reaches that UI owns
the machine. Bind it to `127.0.0.1` or the tailnet only, never publish it, set a real
`ARCANE_ENCRYPTION_KEY` instead of the placeholder, and optionally put a read-only
socket proxy in front so the UI can see but not act.

## Related
- [[Wiki/comparisons/reading-servers-kavita-komga\|reading-servers-kavita-komga]] — the same "who owns the source of truth" question, for a media server
- [[Wiki/concepts/self-hosted-reading-server\|self-hosted-reading-server]] — the pattern when you do run one