<p align="center">
  <img src="logo/inwire-layers-256.png" width="64" alt="Inwire logo: five stacked layers">
</p>

# Inwire

A packet analyzer for Windows. The goal: modernize Wireshark's GUI and core mechanics.

[![CI](https://github.com/Doofess/inwire/actions/workflows/ci.yml/badge.svg)](https://github.com/Doofess/inwire/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/github/license/Doofess/inwire)](LICENSE)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078D6)

The capture view in the Light theme:

![Inwire in the Light theme: the adapter side bar with capture options, a colour-coded packet list of DNS, TCP and TLS frames, and the selected frame's detail tree beside its hex bytes](docs/img/capture-light.png)

The same view in the Dark theme. Inwire also has Dim and High Contrast:

![Inwire in the Dark theme: the adapter side bar, a packet list of TCP, TLS and MDNS frames with one row selected, and that frame's detail tree beside its hex bytes](docs/img/capture-dark.png)

## What it does

- **Live Capture** – captures through Npcap from several adapters at once, with BPF filters, ring files and autostop. Shows the process behind each connection.
- **100+ Dissectors** – 142 dissected layers, from Ethernet and TCP to QUIC, HTTP/3, SMB2 and Kerberos.
- **Wireshark Filters** – display filters use Wireshark's field names: `ip.dst == 224.0.0.0/4`. A filter runs over the whole capture on disk, including frames that have left memory.
- **Heavy Traffic** – in a replay on my PC the live view kept up with about 85,000 frames a second ([ADR 0072](docs/decisions/0072-shards-dissect-without-the-hot-path-tree.md)). A 22-second burst at 94,000 a second ended with all 2,928,104 frames in the list and none skipped ([ADR 0053](docs/decisions/0053-the-live-path-falls-behind-on-disk.md)).
- **Decryption** – reads TLS 1.2, TLS 1.3 and QUIC from a browser's `SSLKEYLOGFILE`.
- **Follow a Stream** – shows a TCP, UDP or QUIC conversation as a ladder diagram, with TCP connection states beside the arrows.
- **Monitoring** – collects NetFlow v5, v9 and IPFIX from one router, firewall or `softflowd`. The history stays on disk.
- **Export** – pcapng, pcap, CSV, JSON, Excel or a PDF report. Anonymise a capture before you share it.

Each one in use, with its limits: [docs/using-inwire.md](docs/using-inwire.md).

## The Map

The map of a capture, with its locations, protocols and busiest routes:

![The map in the Light theme: a globe with arcs from Israel across Europe, and a side bar listing the locations, the protocols and the busiest routes](docs/img/geoip-light.png)

- **Geo-IP places each endpoint.** A public address that resolves to a place becomes a pin.
- **Reverse DNS (rDNS) names it.** The pin's popup shows the hostname behind the address.
- **An arc is a route.** It joins the two ends, in the colour of the protocol the route carries most (by default). The map draws the 60 busiest.

Note: both lookups are off until you switch them on. The map covers the packets in memory, not the whole capture.

## How it works

```
Npcap → Rust capture service → named pipe → Electron main → sandboxed Workers → React UI
```

- **The Rust service only captures.** It runs as LocalSystem, reads frames from Npcap, writes pcapng and streams the bytes. It holds the capture handle, so the app runs without administrator rights. It dissects nothing.
- **The pipe's ACL is the authentication.** No listening port and no shared secret.
- **The capture file is the source of truth.** The live view may fall behind. The gap is read back from disk, and a frame that cannot be read back is counted as skipped.
- **Everything is local.** No account, no telemetry. Each of the seven outbound hosts is used only after you switch it on or click. [SECURITY.md](SECURITY.md) lists them.

Built with:

- Desktop App – Electron 44, React 19, TypeScript 5.8, Vite 8, Tailwind CSS 4.
- Capture Service – Rust 2021 on Npcap.
- Installer – Inno Setup 6.3.

The full design: [docs/architecture.md](docs/architecture.md) and the 74 [decision records](docs/decisions/README.md).

## Moving to Rust

Inwire runs on Electron today. Only the capture service is Rust.

I plan to move most of the core to Rust, on Tauri 2. In my tests, Rust parsed packets at a much faster rate.

Note: the move has not started. The dissectors are TypeScript.

## Develop

No release yet. Build it from source on Windows, with Node.js 24 or newer.

Run the app:

```powershell
npm ci
npm run start:app   # build and open the app
npm run dev         # UI work
npm run check       # type-check and assertion scripts
```

The app opens pcap and pcapng files without Npcap or the service.

Build the service and the installer, for live capture:

```powershell
npm run build:agent        # the Rust capture service
npm run build:launcher     # the inwire command-line launcher
npm run pack               # the app, unpacked
iscc installer/setup.iss   # installer: app plus service
```

The build needs [rustup](https://rustup.rs) with `stable-x86_64-pc-windows-gnu` and Inno Setup 6.3 or newer. Live capture needs [Npcap](https://npcap.com/#download).

Note: Inwire never installs Npcap silently. Settings > Updates downloads Npcap's official installer and opens its wizard.

The rest: [CONTRIBUTING.md](CONTRIBUTING.md).

## Tests

- 365 assertion scripts and 193 Rust tests. CI runs the scripts on Windows and Ubuntu, and the Rust tests on Windows.
- Dissection is compared with tshark on two private captures. The floor for the Protocol column is 99.8%, and a floor may only rise.

More: [docs/testing.md](docs/testing.md).

## Status

- Version 0.5.0, in development. Windows only. [SCOPE.md](SCOPE.md) says what is in scope and what is not.
- No public download. The installer's signing certificate is trusted only on my PC.
- Decryption covers AEAD cipher suites only. No CBC suites and no RSA private keys.
- The packet list addresses at most 1,500,000 rows.

## License

MIT. See [LICENSE](LICENSE).
