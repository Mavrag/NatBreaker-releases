# NATBreaker

**Put a home server behind CGNAT online — through a cheap VPS, without port forwarding, and protected.**

NATBreaker connects your home server to a VPS over WireGuard and forwards the ports you choose, so players, apps and
phones reach your server at the VPS's address. A firewall on the VPS (the *shield*) drops floods and scans before they
ever reach your home connection. Everything is set up and run from one Windows app, over SSH.

<p align="center">
  <a href="https://github.com/Mavrag/NATBreaker-releases/releases/latest"><b>Download the latest release</b></a>
</p>

![Overview: the path from the internet through the shield, gateway and tunnel to your home server](screenshots/overview.png)

---

## What it does

### Get online
- **Setup wizard**: connects your home server to a VPS over WireGuard. It checks the VPS first (containers, IPv6-only,
  blocked UDP, 1:1 NAT clouds like AWS, Oracle, GCP and Azure) and tells you in plain words what won't work.
- **Apps & ports**: forward only the ports you choose. Templates for Minecraft, Valheim, CS2, Rust, Palworld, Terraria,
  Factorio, Satisfactory, DayZ, 7 Days to Die, ARK SA, Enshrouded, Project Zomboid, TeamSpeak, Mumble, Plex,
  Jellyfin, Home Assistant and web servers.
- **Test reachability** for each app: checks the home server, the VPS and the internet and says where it breaks.
- **Starts at boot** on both machines, and repairs itself if the tunnel isn't running.

### See what's happening
- **The path on the Overview**: your connection hop by hop, with live packet rates. Green gets through, red is what the
  shield blocks. A failure points at the exact hop.
- **Live numbers** streamed from each server, with a Live dot; the app falls back to normal reads if the stream stops.
- **Monitoring**: flows, new connections and unique addresses per port, CPU, memory and throughput, kept for 30 days.
- **Discord alerts**, including "tunnel down" (sent from outside the tunnel, so they still arrive).

### Stay protected (Pro)
- **The shield**: presets for games and phone systems, flood limits per port, automatic bans of single addresses
  (never whole networks, so players on the same provider still get in), an allowlist, and an attack radar.
- **Updates without a gap**: shield rules are swapped make-before-break, so a reload never drops a connection.
- **CrowdSec** and the **DigitalOcean edge firewall** as optional extra layers.
- **A backup before every change**: NATBreaker saves a server's networking state before it touches it, and you can
  restore any backup from Settings.

### Phone systems (3CX)
- **A Phone system profile**: a shield preset for SIP that keeps your SIP provider off every block list.
- **Calls**: calls today, this week and this month, answered, missed and dropped, a one-way-audio check and a weekly
  report.

### Several admins, one server
- Saves made from an outdated view are refused, so nobody silently undoes someone else's change.
- Every server keeps a change history of who did what.
- Server identities are pinned on first connect, and updates are verified with a signature before they install.

---

## Screenshots

### Apps & ports
![Apps & ports](screenshots/apps.png)

### Protection
![Protection: the shield, bans and the attack radar](screenshots/protection.png)

### Monitoring
![Monitoring](screenshots/monitoring.png)

### Phone system
![A phone system behind NATBreaker: calls and the SIP provider](screenshots/phone.png)

<sub>Screenshots use example data and documentation addresses.</sub>

---

## Requirements

- Windows 10 or 11 (64-bit) for the app
- A VPS running Ubuntu 22.04+ (DigitalOcean, Vultr, Hetzner, etc.) with SSH access
- A home server or VM (Proxmox, Unraid, Windows, etc.)

---

## Installation

1. Download the latest `NATBreaker` installer from [Releases](../../releases/latest)
2. Run it and follow the prompts
3. Launch NATBreaker and complete the setup wizard

Every install starts with a **14-day Pro trial** (up to 5 forwards). When it ends, your forwards keep working and you
can still edit or remove them; adding forwards and changing the shield need a licence.

---

## Updating

NATBreaker checks this repository for new releases and shows a notification when one is available. Updates are
verified (exact file, size and signature) before they install. You can also download the latest installer from
[Releases](../../releases/latest) and run it over the existing installation.

Releases marked **Pre-release** are test builds; the app only offers stable releases.

---

## Support

- Issues: [github.com/Mavrag/NATBreaker-releases/issues](https://github.com/Mavrag/NATBreaker-releases/issues)
- Email: support@natbreaker.io

---

## License

See [LICENSE](LICENSE). NATBreaker is proprietary software; the source code is not included in this repository.
