---
{"dg-publish":true,"permalink":"/wiki/concepts/reading-server-runbook/","title":"The reading-server runbook: catalogue, progress, and a reader that trusts both","tags":["concept","selfhosted","e-reader","docker","runbook"],"created":"2026-12-06T00:00:00.000+08:00","updated":"2026-12-06T00:00:00.000+08:00","dg-note-properties":{"title":"The reading-server runbook: catalogue, progress, and a reader that trusts both","created":"2026-12-06T00:00:00.000+08:00","updated":"2026-12-06T00:00:00.000+08:00","type":"concept","tags":["concept","selfhosted","e-reader","docker","runbook"],"sources":["https://wiki.kavitareader.com/","https://komga.org/docs/guides/koreader/"],"confidence":"high"}}
---
# The reading-server runbook: catalogue, progress, and a reader that trusts both

The *reason* this is built the way it is — why progress must not live in the catalogue,
and why two libraries share one set of filenames — is in
[[Wiki/concepts/self-hosted-reading-server\|the concept note]]. This page is the other
half: the shape of the thing, in an order you can rebuild from.

Everything below is deliberately generic. Addresses, ports and paths are placeholders;
a runbook that publishes its own target list is a runbook you should not publish.

## What you need

- One always-on machine, Docker with Compose, and a directory you have decided is the
  **state directory** (see below).
- A library folder with **one folder per series**, files named so that the volume number
  is unambiguous.
- A reader that speaks **OPDS** for browsing, and a sync protocol for position
  (KOReader-style kosync is the common pair).
- A DHCP reservation on the server, before anything else. Every URL you are about to
  write down depends on that address not moving.

## The two services, and what each owns

| Service | Owns | Explicitly does *not* own |
| --- | --- | --- |
| **Catalogue** (Kavita or Komga) | The library index, covers, series metadata, OPDS | Reading position |
| **Sync service** (kosync) | Reading position, keyed by filename | The library, the index, the files |

The catalogue also keeps its own progress records. Treat those as decoration. The
moment two services both claim authority over position, the device and the server drift
and nobody can say which one is right.

## Compose, kept boring

One container, one state directory, two read-only library mounts:

```yaml
name: reading-server
services:
  catalogue:
    image: jvmilazz0/kavita:latest   # or gotson/komga for a comics-first library
    restart: unless-stopped
    environment:
      - TZ=<your-timezone>
      - DOTNET_SYSTEM_NET_DISABLEIPV6=true   # only if the host has no IPv6 route
    ports:
      - "<port>:5000"
    volumes:
      - <state-dir>/config:/kavita/config          # writable: database, covers
      - <library>/masters:/library:ro              # full-quality files
      - <library>/device-optimised:/library-eink:ro # same filenames, e-ink sized
```

**Use absolute paths for the state directory.** Docker silently resolves a relative
`./config` against its own rules, and on a machine with an encrypted home directory
that can land your database on the plaintext shadow of a mount — the kind of detail you
only discover during a restore.

**State lives outside the checkout.** Compose file, build scripts and notes go in git;
the database, covers and library live in the state directory, with symlinks from the
checkout if you want them visible. The payoff is that a backup is *one directory*, not a
set of rules someone has to remember.

## Two libraries, one set of filenames

Build a second tree of device-optimised copies (grayscale, panel-sized images, fonts and
CSS stripped) and mount it as a **separate catalogue library**. Keep the filenames
byte-identical to the masters.

That single constraint is what lets a filename-keyed sync service match progress across
files that are not the same bytes. Get creative with the optimised filenames and progress
silently stops carrying — no error, just a device that forgets where you were.

## The account the device uses

- **Non-admin**, granted exactly one library. The device's catalogue then shows one clean
  library instead of every series twice.
- **The Download role is mandatory.** Without it, browsing works, covers render, and
  every download fails — which reads as a broken server rather than a permissions problem.
- Catalogue access for the device goes over **OPDS with the key in the URL**, because an
  e-reader has no browser session to log in with: `http://<reserved-ip>:<port>/api/opds/<key>`.

## Verification, in this order

Do these before you trust it, and again after any restore:

1. Browse the OPDS URL from a normal browser — series list renders, no login prompt.
2. Download one book from the device's own account and open it.
3. Read ten pages, close, reopen — position held **locally**.
4. Sync, then check the sync service's record for that filename: the position moved.
5. Read ten pages on a *second* device with the same filename: it resumes at the same place.
6. `docker compose down`, then `up -d` — library still there, no registration page, no
   "fresh install" wizard.
7. Restore the backup into a scratch directory and repeat steps 1–3 against it.

Step 6 is the one that catches stale bind mounts, and step 7 is the only one that proves
the backup exists as a working thing rather than a directory of files.

## When it breaks, the three worth knowing

- **Empty library, or a fresh-install wizard on a server that had data.** Symptom of a
  bind mount pointing at a dead inode — the mounted directory was deleted or recreated
  while the container was running. Compare inodes inside and outside, then
  `compose down && up -d`.
- **Metadata and cover errors that are really network errors.** If DNS answers with an
  IPv6 address first and the container has no IPv6 route, lookups fail with
  `Resource temporarily unavailable`. That surfaces as "exception parsing metadata",
  not as a networking message.
- **OPDS worked until the lease renewed.** A URL pinned to a DHCP address dies when the
  address moves. The permanent fix is the reservation; the temporary one is reading the
  current address from the routing table rather than a hostname lookup.

## Related
- [[Wiki/concepts/self-hosted-reading-server\|A self-hosted reading server that does not own your progress]] — the design argument
- [[Wiki/concepts/home-services-stack\|What I self-host]] — the rest of the machine
- [[Wiki/entities/xteink-x4-pro\|XTEINK X4 Pro]] — the reader this feeds
- [[Wiki/comparisons/reading-servers-kavita-komga\|Kavita vs Komga]] — which catalogue, and the sync-mode detail