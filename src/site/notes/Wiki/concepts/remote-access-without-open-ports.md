---
{"dg-publish":true,"permalink":"/wiki/concepts/remote-access-without-open-ports/","title":"Reaching a home service without an open port — or root","tags":["concept","selfhosted","networking","tailscale","privacy"],"created":"2026-12-06T00:00:00.000+08:00","updated":"2026-12-06T00:00:00.000+08:00","dg-note-properties":{"title":"Reaching a home service without an open port — or root","created":"2026-12-06T00:00:00.000+08:00","updated":"2026-12-06T00:00:00.000+08:00","type":"concept","tags":["concept","selfhosted","networking","tailscale","privacy"],"sources":["https://tailscale.com/kb/1112/userspace-networking"],"confidence":"high"}}
---
# Reaching a home service without an open port — or root

The problem: a service runs on a machine at home and you want its web UI from
somewhere else. The usual answers are a port forward with a login page, or a
hosted tunnel. Both put something on the public internet and ask you to keep a
password in front of it.

The shape here is different, and it has three layers:

1. **A private overlay network** — an encrypted peer-to-peer mesh (WireGuard under
   the hood) where each device joins individually and gets a stable private address.
   No inbound port is opened on the home router, because the mesh builds outbound
   connections and keeps them.
2. **The service bound to the overlay address only** — not `0.0.0.0`. That single
   choice is what keeps the UI off the home LAN as well as off the internet.
3. **The service's own authentication** — still required. The mesh proves *who the
   device is*, not *who the person is*.

## Doing it without root

The stock install wants to create a TUN device and route traffic, which needs root
on most systems. If all you need is "reach this one service", userspace networking
avoids that completely: the daemon intercepts TCP from the processes you point at it,
so there is no virtual interface and no privilege.

- Extract the static binary into your **own** directory, not a system path.
- Run the daemon with userspace networking, and keep **state and socket inside that
  same directory**:

  ```
  ~/ts/tailscaled --tun=userspace-networking \
    --state=$HOME/ts/tailscaled.state \
    --socket=$HOME/ts/tailscaled.sock
  ```

- Wrap it in a **systemd user service** with `Restart=always`. A user service stops
  at logout unless you enable lingering for the account (`loginctl enable-linger`).
  Skip that and the tunnel quietly dies the next time the session ends — which looks
  exactly like "the network broke".
- Bring it up once: `tailscale --socket=$HOME/ts/tailscaled.sock up`. It prints a
  login URL; authenticate in a browser; that creates the tailnet.
- Read the device's overlay address with `ip` (same `--socket` flag).
- Point the app at that address: `app --host <overlay-ip> --port <port>`.

## Traps, in the order you meet them

- **Every client command needs the socket flag.** Without it, the CLI looks for a
  root daemon, finds nothing, and reports that Tailscale isn't running — while it is.
- **Userspace mode is not a router.** No subnet routes, no exit node, no ICMP from
  arbitrary processes. For "one service, a few devices" that is a fine trade; it is
  the wrong tool if you want the mesh to cover a whole LAN.
- **Bind to the overlay address, not `0.0.0.0`, and re-check after every restart.**
  Losing a DHCP lease or reinstalling the daemon can hand you a new address, and an
  app still bound to the old one is unreachable with no error to point at.
- **Most admin UIs refuse non-loopback binds without an auth provider configured.**
  That refusal is a feature. Set the app's credentials first, then bind.
- **The mesh is transport, not authorisation.** Device membership plus per-app auth
  are separate layers, and treating the tunnel as the security boundary collapses
  them into one.

## What it does not fix

- A compromised *device* on the mesh still reaches everything it is allowed to reach.
  Grant per device, and keep the sensitive service's own account scoped.
- It does not hide a public IP if you also forward ports for something else. If one
  service still answers from the open internet, that is the one to look at.
- Userspace mode costs a little throughput. Irrelevant for a dashboard, noticeable for
  streaming a large file.

## Related
- [[Wiki/concepts/home-services-stack\|What I self-host]] — the services and the rules around them
- [[Wiki/entities/hermes-agent\|hermes-agent]] — the always-on assistant, reachable this way
- [[Wiki/concepts/homelab-to-cloud\|Homelab → cloud]] — when the job is cheaper rented than self-hosted