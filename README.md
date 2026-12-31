# Ping — Lightweight Desktop Voice, Chat & Screen-Sharing App (v0.6.1)

> **Project Showcase & Documentation Repository**  
> Source code and Windows installers are intentionally kept **private** to protect the self-hosted Cloudflare backend (Workers, D1, R2) and free-tier quotas from public abuse. This repository documents the architecture, UI walkthrough, security checks, and troubleshooting work behind Ping.

---

## Overview

**Ping** is an AI-assisted Windows desktop communication app built for low-overhead voice calls, text messaging, direct messages, and screen sharing during gaming sessions. It was built, debugged, packaged, and tested directly with friends using a lightweight peer-to-peer networking stack paired with a serverless backend.

- **Platform:** Windows Desktop (`x86_64`)
- **Current Verified Build:** `v0.6.1` (verified live upgrade from `v0.6.0` → `v0.6.1`)
- **Core Stack:** Rust · C (`RNNoise`) · `Opus` (`audiopus_sys`) · `iroh` / `iroh-relay` · Cloudflare (Workers, D1 SQLite, R2) · OpenSSL (`Ed25519`) · `Wrangler` CLI
- **Development Approach:** AI-assisted development, with hands-on architecture planning, build/linker debugging, deployment, security verification, and live testing.

---

## UI Walkthrough & Feature Guide

**[Open `Ping v0.6.1 UI Walkthrough & Feature Guide.pdf`](./Ping%20v0.6.1%20UI%20Walkthrough%20%26%20Feature%20Guide.pdf)** — annotated guide covering the sign-in screen, main workspace, navigation rails, toolbar controls, overflow menu, and voice/hotkey settings.

---

## Architecture Flow

```text
Windows Desktop Client (Rust / Opus / RNNoise / Windows Audio APIs)
   ├── Accounts, Text Chat, DMs & Update Manifests
   │      └── Cloudflare Workers API  ──►  D1 (SQLite) & R2 (Release Storage)
   └── Live Voice, Webcam & Screen Sharing
          └── iroh P2P (QUIC + TLS 1.3 / Ed25519)  ──►  Encrypted Relay Fallback
```

- **Peer-to-peer voice:** Routes calls directly between peers over `iroh` when NAT traversal succeeds, falling back to an encrypted relay when restricted networks block direct UDP.
- **No public backend exposure:** API endpoints, signing keys, and release bucket URLs are excluded from this repository.

---

## Key Features Implemented

- **Servers, Channels & DMs:** Collapsible server rail, text channels (`# general`), voice channels with occupancy indicators, direct messages, member status lists (`Online` / `Offline`), and message search.
- **Voice & Audio Controls:** Opus audio encoding, embedded C-based **RNNoise** noise suppression, Windows loopback audio capture, microphone gain & audio device selection, Push-to-Talk, voice detection toggle, individual voice volume controls, and global hotkeys (`Mute: Ctrl+Alt+M`, `Deafen: Ctrl+Alt+D`, `Floating panel: Ctrl+Alt+O`).
- **Media & Display:** Screen sharing, webcam support, `60 FPS` and `Priority: Auto` toggles, floating voice panel, and resizable video window.
- **Connection Transparency:** `Automatic` connection mode with a pre-login privacy notice explaining that direct P2P connections can reveal your IP to friends.

---

## Security & Release Verification

- **Signed Auto-Updates:** Update checks verify version metadata, `SHA-256` hashes, and `Ed25519` cryptographic signatures before replacing the local binary, keeping a `.bak` backup for rollback.
- **Protected Remembered Sessions:** `Stay signed in` stores session data protected by Windows **DPAPI** rather than plain text, alongside hashed server-side tokens and explicit `Sign out`.
- **Testing & Deployment:** Verified with **18 Rust unit tests** and **7 Node.js Worker tests**, additive D1 schema migrations, and a live `v0.6.0` → `v0.6.1` auto-update test.

---

## Troubleshooting & Lessons Learned

- **High Relayed-Call Latency (`565 ms`) & Screen-Share Blocks:** Diagnosed why sessions fell back to `Encrypted relay` (which intentionally blocks screen sharing in `v0.6.1`) by testing connection modes, VPN/Cloudflare WARP routing, Windows Firewall allowances, and NAT behavior.
- **Windows Toolchain Linker Fix:** Resolved MinGW (`x86_64-pc-windows-gnu`) linking issues in `build.rs` (Windows `uuid` library) to produce clean optimized release builds.

---

## Note on Private Distribution

If you are a recruiter or hiring manager who would like a live walkthrough or short screen recording of Ping running, feel free to reach out via the contact details on my resume.

**Author:** Armaan Khan · [GitHub Profile](https://github.com/Arrmankhann) · [PulsePC Project](https://github.com/Arrmankhann/PulsePC)
