<p align="center">
  <img src="logo/inwire-layers-256.png" width="64" alt="Inwire logo: five stacked layers">
</p>

# Inwire

A packet analyzer for Windows. The goal: modernize Wireshark's GUI and core mechanics.

See which program is behind a connection, and filter on it. Your Wireshark field names and pcap files work here too.

[![CI](https://github.com/Doofess/inwire/actions/workflows/ci.yml/badge.svg)](https://github.com/Doofess/inwire/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/github/license/Doofess/inwire)](LICENSE)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078D6)

![Inwire in the Light theme: the adapter side bar with capture options, a colour-coded packet list of DNS, TCP and TLS frames, and the selected frame's detail tree beside its hex bytes](docs/img/capture-light.png)

Try it on a pcap you already have: [three commands](#develop), no driver needed.

## Why use it

- **Names the Program** – `inwire.process.name == "powershell.exe"` shows only that program's packets. It works on traffic captured on your PC. A very short connection may get no name.
- **Catches Up From Disk** – I replayed 2,928,104 frames into the app, faster than the view could follow. Every one arrived. Without catch-up, 935,926 of 3,121,854 were skipped ([ADR 0053](docs/decisions/0053-the-live-path-falls-behind-on-disk.md)).
- **Keeps Up at 85,000 Frames a Second** – a later build, the same traffic, on my PC. It was 65,000 until profiling showed each thread building detail trees nobody opened ([ADR 0072](docs/decisions/0072-shards-dissect-without-the-hot-path-tree.md)).
- **Checked Against Wireshark's tshark** – Source, Destination, Time, Length and the JA3 and JA4 fingerprints match 100%. Protocol matches at least 99.5%, Info at least 99.4%. Measured on two private captures, 27,640 frames.
- **The Parser Has No Administrator Rights** – a small Rust service captures. The app that parses untrusted traffic runs as a normal user. Only installing needs an administrator.
- **Local by Default** – no account, no telemetry. Nothing goes online until you switch it on or click.

## What it does

- **Live Capture** – several adapters at once, with BPF filters, ring files and autostop.
- **Protocol Coverage** – 142 dissected layers, from Ethernet and TCP to QUIC, HTTP/3, SMB2 and Kerberos.
- **Wireshark Filters** – type `ip.dst == 224.0.0.0/4`. The filter runs over the whole capture on disk.
- **Decryption** – reads TLS 1.2, TLS 1.3 and QUIC from a browser's `SSLKEYLOGFILE`.
- **Follow a Stream** – shows a TCP, UDP or QUIC conversation as a ladder diagram, with TCP connection states beside the arrows.
- **Monitoring** – collects NetFlow v5, v9 and IPFIX from one router, firewall or `softflowd`. The history stays on disk.
- **Export** – pcapng, pcap, CSV, JSON, Excel or a PDF report. Anonymise a capture before you share it.

How to use it: [docs/using-inwire.md](docs/using-inwire.md).

## See where your traffic goes

![The map in the Light theme: a globe with arcs from Israel across Europe, and a side bar listing the locations, the protocols and the busiest routes](docs/img/geoip-light.png)

- **Every pin is a place.** Geo-IP finds it from the address. Reverse DNS (rDNS) names the host.
- **Every arc is a route.** Its colour is the protocol the route carries most (by default). The map draws the 60 busiest.

Note: both lookups are off by default. The map covers the packets in memory, not the whole capture.

## Four Themes

Light, Dark, Dim and High Contrast, or follow Windows.

![Inwire in the Dark theme: the adapter side bar, a packet list of TCP, TLS and MDNS frames with one row selected, and that frame's detail tree beside its hex bytes](docs/img/capture-dark.png)

## How it works

```
Npcap → Rust capture service → named pipe → Electron main → sandboxed Workers → React UI
```

- **The Rust service dissects nothing.** It runs as LocalSystem, holds the capture handle, writes pcapng and streams the bytes. It also reports which program owns each socket.
- **The pipe's ACL is the authentication.** The capture service opens no port and uses no shared secret.
- **The capture file is the source of truth.** When the live view falls behind, the gap is read back from disk. A frame that cannot be read back is counted as skipped, never hidden.
- **Dissection runs on several cores.** TCP and QUIC connections are split across Workers and merged back in order. A test holds the result equal to one Worker's, frame for frame.

Built with:

- Desktop App – Electron 44, React 19, TypeScript 5.8, Vite 8, Tailwind CSS 4.
- Capture Service – Rust 2021 on Npcap.

Design: [docs/architecture.md](docs/architecture.md) and the 74 [decision records](docs/decisions/README.md).

## Tests

- 365 assertion scripts and 193 Rust tests. CI runs both on Windows, and the scripts on Ubuntu too. A script that needs a build or a private capture skips there.
- The tshark comparison runs on my PC, not in CI, because the captures are private. Each column has a floor that may only rise.
- The replay starts at the pipe. It tests the app, not Npcap or the service.

More: [docs/testing.md](docs/testing.md).

## Develop

No release yet. Three commands open the app from source, on Windows with Node.js 24 or newer:

```powershell
git clone https://github.com/Doofess/inwire; cd inwire
npm ci
npm run start:app   # build and open the app
```

Now open a pcap or pcapng file and filter it with `tcp.port == 443`.

Live capture needs [Npcap](https://npcap.com/#download) and the capture service. Build the installer with the service inside:

```powershell
npm run build:agent        # the Rust capture service
npm run build:launcher     # the inwire command-line launcher
npm run pack               # the app, unpacked
iscc installer/setup.iss   # installer: app plus service
```

The build needs [rustup](https://rustup.rs) with `stable-x86_64-pc-windows-gnu` and Inno Setup 6.3 or newer.

The rest: [CONTRIBUTING.md](CONTRIBUTING.md).

## Moving to Rust

Only the capture service and the small `inwire` launcher are Rust today. I plan to move most of the core, on Tauri 2. In my tests, Rust parsed packets at a much faster rate.

Note: the move has not started. The dissectors are TypeScript.

## Status

- Version 0.5.0, in development. Windows only. [SCOPE.md](SCOPE.md) says what is in scope and what is not.
- No public download. The installer's signing certificate is trusted only on my PC.
- Decryption covers AEAD cipher suites only. No CBC suites and no RSA private keys.
- The packet list shows at most 1,500,000 rows, the newest ones. A filter still searches the older packets.

## License

MIT. See [LICENSE](LICENSE).
