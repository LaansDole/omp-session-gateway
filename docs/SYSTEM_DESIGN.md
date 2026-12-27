# System design

How a phone finds, opens, and steers an Oh My Pi (OMP) session that is running in a terminal on your computer, and why the system is built this way.

This is the overview. [Architecture](ARCHITECTURE.md), [Protocol contracts](PROTOCOL.md), and [Security design and threat model](SECURITY.md) hold the full contracts and win if anything here disagrees with them.

## 1. Problem

An OMP session lives in one terminal on one computer. OMP can already share a session through an encrypted link, but each link must be copied to the phone by hand, and whoever holds a **Control** link can steer the session.

The gateway removes the copying without making links easier to leak.

| Goal | How the design meets it |
|---|---|
| Every live interactive session appears on the phone | OMP publishes each session locally; the gateway lists them |
| No link is copied, stored, or logged | The gateway asks OMP for one link per tap and keeps nothing |
| Nothing is exposed to the public Internet or LAN | The gateway listens on loopback only, behind Tailscale Serve |
| The phone learns when OMP needs an answer | Web Push alerts that carry no session content or links |
| OMP works the same without the gateway | The gateway only reads what stock OMP already publishes |

Non-goals: rendering transcripts itself, replaying saved sessions, or protecting a computer from its own user account.

Two optional features are left out of this overview: listing [several hosts](OPERATIONS.md#7-multiple-hosts) in one app, and starting new sessions from the phone through Tern ([Session creation](PROTOCOL.md#session-creation)).

## 2. The main idea: two separate paths

Finding a session and using a session travel over different networks.

- **Directory path:** phone to gateway, over Tailscale. It carries the session list and one link per tap.
- **Session path:** phone to OMP, through OMP's relay. It carries the encrypted conversation. The gateway is not on this path.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/overview-dark.svg">
  <img src="diagrams/overview-light.svg" alt="Two lanes join the phone and the computer. On the left, the session list and one link per tap go through your tailnet and Tailscale Serve to omp-gatewayd, which reads local discovery every 10 seconds. On the right, the encrypted conversation goes through the OMP relay straight to omp, which publishes itself to local discovery. Alerts go from omp-gatewayd through a browser push service to the phone.">
</picture>

Green is the directory path, blue is the session path, and orange is alerts.

The split has two consequences worth remembering:

1. The gateway can restart without ending an open session.
2. Turning off Tailscale hides the list but does **not** end a session that is already open. See [Stopping access](#7-stopping-access).

## 3. Components

| Component | Runs on | Responsibility | Keeps on disk |
|---|---|---|---|
| `omp` | Computer | Runs the agent and all tools; hosts the encrypted room; publishes itself locally | Session files, discovery entry |
| `omp-gatewayd` | Computer | Lists sessions, checks identity, brokers one link per tap, sends alerts | Config, readiness token, alert subscriptions, installed versions |
| Tailscale Serve | Computer | Terminates tailnet HTTPS and states who is calling | Its own mapping |
| **OMP Sessions** | Phone | Shows the list and embeds OMP's own collaboration client | App shell and device-local triage; never links |
| OMP relay | Hosted by OMP | Forwards sealed frames between host and guests | Nothing beyond live connections |
| Browser push service | Browser vendor | Delivers encrypted alerts | Outside this project |

The session list itself is held in memory only. After a restart the gateway starts empty and its first poll fills it again.

## 4. Key flows

### 4.1 A session appears

1. You run `omp`. With `collab.autoStart` set to `control` or `view`, it opens an encrypted room on the relay.
2. OMP writes a discovery file and opens a socket that only your OS user can use.
3. The gateway's next poll reads metadata from that socket and adds a card.
4. Open pages receive the change over Server-Sent Events.

Only interactive sessions share themselves. Headless runs such as `omp -p` do not appear. A session that was already open when the setting changed can be shared once with `/collab`.

### 4.2 You open a session

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/open-session-dark.svg">
  <img src="diagrams/open-session-light.svg" alt="You tap Control. OMP Sessions sends the session and generation to omp-gatewayd, which checks login, origin, rate and generation, asks omp for one link, and returns it without storing it. OMP Sessions and omp then exchange encrypted traffic through the OMP relay. Tools run on your computer.">
</picture>

`generation` is OMP's counter for a session being replaced. A card that is out of date fails with `409 generation_mismatch` instead of opening a different session.

**View** and **Control** differ by one secret. Both links carry the 32-byte room key; only a **Control** link adds the 16-byte write token that OMP checks before it accepts input.

### 4.3 OMP needs an answer

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/alert-dark.svg">
  <img src="diagrams/alert-light.svg" alt="omp waits for an approval or an answer. omp-gatewayd learns this from its next poll and sends an alert without text or link through the browser push service. You tap the notification, OMP Sessions checks that the request is still waiting and gets one new link, and your encrypted answer goes to omp. The gateway then clears the alert.">
</picture>

Other dialogs, such as pickers, stay in the list without an alert. On iPhone and iPad, alerts need **OMP Sessions** to be opened from the Home Screen.

### 4.4 Life of a card

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/card-life-dark.svg">
  <img src="diagrams/card-life-light.svg" alt="A session found by a poll is listed. It moves to Needs you when omp needs input and back when answered. If a poll times out, the card is kept with its last known details until a poll succeeds, or removed after 35 seconds with no answer. A session that exits is removed.">
</picture>

## 5. Security model

A request must pass every layer. No single layer is trusted alone.

| Layer | Question it answers | If it fails |
|---|---|---|
| Tailnet and its policy | May this device reach the computer? | No connection |
| Loopback listener | Did the request come through this computer? | No LAN or public listener exists |
| Tailscale Serve identity | Which login is calling? | `403` |
| `auth.allowedLogins` | Is that exact login allowed? | `403` |
| Origin and Fetch Metadata checks | Did **OMP Sessions** send this, not another website? | `403` |
| Generation and mode | Is this the session and access level the user saw? | `409` |
| Room key and write token | May this guest read or steer? | OMP rejects it |

Limits to accept before using it:

- **An unlocked phone is full access.** Anyone holding it can open sessions in **Control**.
- **Control can run commands.** OMP's default approval mode, `yolo`, runs tools without asking. Start a session with `omp --approval-mode always-ask` to approve edits and commands from the phone. Setting that mode globally also affects headless `omp -p` runs, which refuse any call that would need an approval.
- **The relay sees traffic shape.** It learns room IDs, connection counts, timing, and sizes, but not content or keys.
- **Same-user software is trusted.** A process under your OS account can read what OMP publishes.
- **Never add another forwarder.** A reverse proxy, SSH forward, or userspace-mode `tailscaled` in front of port `4317` would let callers forge the identity header.

## 6. Deployment

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/startup-dark.svg">
  <img src="diagrams/startup-light.svg" alt="Logging in starts omp-gatewayd. Starting Tailscale, at login or by hand, reactivates the saved Serve mapping. Running omp makes the session share itself. With all three, the session is on your phone.">
</picture>

One-time setup:

1. Set `collab.autoStart` to `control` or `view`.
2. Run `omp-gateway install` with the host's Tailscale address and your login.
3. Run the `tailscale serve` command that `omp-gateway serve-guidance` prints.
4. Check the result with `omp-gateway doctor`.

[Pull request 750](https://github.com/carrythroughsystems/omp-session-gateway/pull/750) proposes reading the address and login from Tailscale, so that step 2 needs no options.

Sharing the computer with other services:

| Situation | Design choice |
|---|---|
| Another web server owns port 443 | Give the gateway its own HTTPS port, for example `8443`, in both `--origin` and `tailscale serve` |
| Another app also uses Tailscale Serve | One HTTPS port per app. `tailscale serve reset` removes every app's mapping |
| The phone uses another VPN | iOS and Android run one VPN at a time, so that VPN is off while the list is in use |
| The computer sleeps | Sessions become unreachable until it wakes. The gateway does not keep it awake |

One observation, not a guarantee: on an Apple silicon Mac running v0.15.0, the gateway used 48 MB of memory and 1 second of CPU time over 22 minutes.

## 7. Stopping access

Because the two paths are independent, each has its own switch.

| To stop | Do this | Still open afterwards |
|---|---|---|
| One session | `/collab stop` in it, or quit it | Other sessions |
| New sessions from sharing | `omp config set collab.autoStart off` | Sessions already shared |
| The list, for one device | Remove the device in Tailscale | Sessions that device already opened |
| The list, for everyone | `omp-gateway uninstall`, or remove the Serve mapping | Sessions already opened |

For a lost phone, do both: stop the open sessions **and** remove the device. The full procedure is in [Lost phone and revocation](OPERATIONS.md#11-lost-phone-and-revocation).

## 8. Failure behavior

| Failure | What the phone shows | Recovery |
|---|---|---|
| Gateway stops | List unavailable; an open session continues | The next poll after restart rebuilds the list |
| Relay unreachable | List works; the open session reports `Relay unavailable` | The client reconnects |
| Tailscale off on the phone | List unavailable; no public fallback | Turn it on |
| Computer asleep | Last known rows, marked stale | Automatic after it wakes |
| `omp` exits or crashes | Card disappears | Start or resume the session |
| Session replaced by `/new` or `/resume` | The old card is refused | Tap the refreshed card |
| Alert delayed or lost | The list still shows **Needs you** | None needed; alerts are best effort |

If only the gateway path is broken, `/collab` in the terminal still prints a QR code that opens that one session directly through the relay.

## 9. Decisions and tradeoffs

| Decision | Alternative | Why |
|---|---|---|
| Keep the gateway out of the session path | Proxy the conversation | It never holds transcripts, and a restart does not cut sessions |
| Fetch a link on each tap | Cache links with the list | A leaked list is harmless; the cost is one local query per tap |
| Poll OMP every 10 seconds | Have OMP push to the gateway | OMP needs no knowledge of the gateway; the cost is a short delay |
| Require Tailscale | Public URL with a login page | No public attack surface; the cost is one more app on the phone |
| Reuse OMP's web client | Build a separate chat screen | The phone stays compatible with OMP's protocol |
| Send alerts without content | Include the question text | Lock screens and push services see less; the user must tap to read it |

The reasoning behind each accepted decision is recorded in [Architectural decisions](DECISIONS.md).

## 10. Key numbers

| Setting | Default |
|---|---|
| Discovery poll | 10 seconds |
| Card kept without an answer | 35 seconds |
| Sessions listed per host | 100 |
| Launches per login | 20 per minute |
| Alert lifetime at the push service | 5 minutes |
| Loopback port | `4317` |
| Minimum stock OMP | `18.1.20` |

## 11. Editing the diagrams

The diagrams are written in [reladraw](https://github.com/reladraw/reladraw) 0.40.0. GitHub does not draw that format, so each source in `docs/diagrams`, such as [`overview.reladraw`](diagrams/overview.reladraw), sits beside the SVGs rendered from it. After changing a source, render it again from that folder:

```sh
for f in *.reladraw; do
  for theme in dark light; do
    npx reladraw@0.40.0 render "$f" --theme "$theme" -o "${f%.reladraw}-$theme.svg"
  done
done
```
