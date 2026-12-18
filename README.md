# Nikolaj Postnikov

I build software with AI coding agents: Linux infrastructure and containers, back ends, native Apple apps, a Metal renderer, and security research. Based in Prague.

🔗 [GitHub](https://github.com/Awis13) · ✉️ [nikolaj@postnikov.eu](mailto:nikolaj@postnikov.eu)

This is the short list: the work worth opening first, one paragraph each. The rest is on my GitHub profile.

## 📌 At a glance

| | What it is |
|---|---|
| 🔐 [Security research](#-security-research) | One CVE in Docker BuildKit and three high-severity advisories in Incus, all fixed and published |
| 📚 [content-rag](#-content-rag) | Local-first RAG service with hybrid retrieval, cited answers and RAGAS evaluation |
| 🔑 [AI_access_app](#-ai_access_app) | Access requests in plain language turned into checked PostgreSQL changes by a local model |
| 🌱 [seed](#-seed) | Firmware server that lets an AI agent rewrite a device's firmware without bricking it |
| 🧭 [controlplane](#-controlplane) | Multi-tenant control plane in Go: Proxmox containers, WireGuard, passkeys, Stripe |
| 📻 [STUDIO 23](#-studio-23) | 24/7 internet radio streaming stack, one isolated stack per tenant |
| ⚓ [Pier](#-pier) | Docker-style pods of Linux containers on the iPad, no jailbreak and no hypervisor |
| 🗽 [Liberty Pro Max](#-liberty-pro-max) | GTA IV statically recompiled to run natively on Apple silicon, 400+ stars |

## 🔐 Security research

Vulnerabilities I found and reported privately to the maintainers. All four are fixed and published, with me credited as the reporter (Awis13).

| Advisory | Project | Severity | Issue | Fixed in |
|---|---|---|---|---|
| [CVE-2026-147363](https://github.com/moby/buildkit/security/advisories/GHSA-jhrp-65gh-wmqg) | Docker BuildKit | 🟡 Medium | A malformed frontend request can crash `buildkitd` | 0.35.2 |
| [GHSA-whqq-3g5w-5p5w](https://github.com/lxc/incus/security/advisories/GHSA-whqq-3g5w-5p5w) | Incus | 🟠 High (7.7) | Arbitrary file write during recursive `file pull` on case-insensitive file systems | 7.7.0 |
| [GHSA-37v2-35hc-m379](https://github.com/lxc/incus/security/advisories/GHSA-37v2-35hc-m379) | Incus | 🟠 High (7.5) | `incus webui` exposes its access token to other local users through the process list | 7.7.0 |
| [GHSA-wm96-rxh7-f5w2](https://github.com/lxc/incus/security/advisories/GHSA-wm96-rxh7-f5w2) | Incus | 🟠 High (7.9) | NBD commands expose volume and VM disks to every local user through an unauthenticated loopback listener | 7.7.0 |

The Incus advisories have no CVE IDs assigned.

## 🤖 AI and agents

### 📚 content-rag

[github.com/Awis13/content-rag](https://github.com/Awis13/content-rag) · Python, Flask, LangChain, Postgres, Ollama

A RAG service that runs entirely on local models. Retrieval is hybrid: pgvector and Postgres full-text search, merged with Reciprocal Rank Fusion. Answers carry citations, and the service refuses when nothing relevant is found. Quality is measured with RAGAS. It also ships an MCP server, so agents can query it as a tool. 235 tests, CI, Docker.

### 🔑 AI_access_app

[github.com/Awis13/AI_access_app](https://github.com/Awis13/AI_access_app) · Python, Flask, PostgreSQL, Ollama

Public demo of a tool I built as a system administrator. An access request written in plain language goes to a local model (Ollama, gemma3:4b) whose output is constrained to a Pydantic JSON schema, with a regex fallback. The tool then generates the SQL and bcrypt hashes and checks for duplicates against separate PROD, STAGING and DEV databases. Keycloak OIDC login, hashes masked in logs, CI and pytest. Inference stays on-premises.

### 🌱 seed

[github.com/Awis13/seed](https://github.com/Awis13/seed) · C, C++

A bootloader for the age of agents: a tiny HTTP firmware server through which an AI agent inspects a device, then writes, compiles and hot-swaps its firmware. A watchdog reverts a bad build automatically. It runs on Linux, on the ESP32 and on a PDP-11. The ESP32 side includes Reticulum, MeshCore and WireGuard.

### 🧩 Also

- [nanocode](https://github.com/Awis13/nanocode): an AI coding agent in C (Anthropic, OpenAI and Ollama back ends, MCP client, Landlock and macOS sandboxes), about 44k lines, written by a team of agents that I designed and directed.
- [rohlik-tracker](https://github.com/Awis13/rohlik-tracker): a macOS menu bar app with a hand-written MCP client and OAuth 2.1 with PKCE in Swift, no SDK.

## 🧱 Infrastructure and back end

### 🧭 controlplane

[github.com/Awis13/controlplane](https://github.com/Awis13/controlplane) · Go, PostgreSQL

A multi-tenant control plane. It provisions isolated Proxmox LXC tenants over a WireGuard mesh with an asynchronous provisioning state machine, routes them through Caddy, and handles passkey (WebAuthn) admin login, JWT sessions and Stripe billing. Postgres with raw SQL and 38 migrations, no ORM. About 13k lines of code and 19k lines of tests (roughly 650 tests), CI, digest-pinned images.

### 📻 STUDIO 23

[github.com/Awis13/freeRadio](https://github.com/Awis13/freeRadio) · [github.com/Awis13/freeradio-web](https://github.com/Awis13/freeradio-web) · Node.js, Liquidsoap, FFmpeg, Icecast, SvelteKit

A 24/7 internet radio streaming stack, deployed once per tenant: a Node.js dashboard (WebSocket and HLS), a Liquidsoap AutoDJ with BPM matching, Icecast, FFmpeg transcoding and nginx-rtmp ingest, all in Docker. Ed25519 single sign-on, AES-256-GCM for stream keys, S3 storage. 147 test files and CI. The web frontend is SvelteKit 2 with Svelte 5, Tailwind CSS v4, Stripe billing and Playwright tests.

<img src="https://raw.githubusercontent.com/Awis13/freeRadio/dev/docs/studio-dashboard.png" width="720" alt="The STUDIO 23 dashboard">

## 🍏 Systems and native

### ⚓ Pier

[github.com/Awis13/pier](https://github.com/Awis13/pier) · Swift, Rust

Docker-style pods of Linux containers on the iPad, with no jailbreak and no hypervisor: Apple's containerization framework running on the crate ARM64 JIT.

- 🐳 A subset of the Docker Engine API, so the `docker` CLI works, and a Compose parser (interpolation, health-check `depends_on`, anchors).
- 🌐 Per-service IP addresses with a bridge and NAT, and an iPad terminal (PTY over vsock).
- 🤖 An agent API with four access tiers and a token per service.
- ⚡ The iPad GPU for containers: ggml RPC on Metal reached over vsock.
- 🔧 My forks underneath: [crate](https://github.com/Awis13/crate) with a virtio-vsock device written to the VIRTIO 1.2 specification, disk hot-plug and JIT fixes, and [containerization](https://github.com/Awis13/containerization) with a crate VM backend in place of Virtualization.framework.

<img src="https://raw.githubusercontent.com/Awis13/pier/master/docs/screenshots/pod.jpg" width="720" alt="Pier on an iPad: a pod with two containers running">

### 🗽 Liberty Pro Max

[github.com/Awis13/liberty-pro-max](https://github.com/Awis13/liberty-pro-max) · C++, Metal, Swift

Grand Theft Auto IV (PC 1.0.8.0) statically recompiled to C++ and built for Apple silicon: no Wine, no emulation. It runs on the Mac and the iPad, and experimentally on the iPhone and the Apple TV. The repository contains no part of the game; a Builder app makes it from your own copy.

- ⭐ 400+ stars, and 23 merged pull requests from 14 outside contributors.
- 🎨 The Metal renderer is mine, in the [`liberty` branch of my x86recomp fork](https://github.com/Awis13/x86recomp/tree/liberty): my own `IDirect3DDevice9`, a Direct3D 9 shader translator (SM 1.1 to 3.0 bytecode to GLSL to SPIR-V to MSL), hardware ray tracing for shadows and reflections, a pipeline cache, and 5.1 and spatial audio.
- 🚀 On an M3 Pro at 3440×1440 the frame rate went from 20–52 FPS on the stock renderer to about 90.
- 🧰 Launchers for macOS, iOS and tvOS, about 100 game fixes, and a tool that turns hot x86 functions into plain C++.
- 📺 On YouTube: [Andrew Tsai](https://www.youtube.com/watch?v=PE2V3mGTub0), [taylorOSX](https://www.youtube.com/watch?v=RfOnV1BAJwY).

### 🧩 Also

- [gettingup-recomp](https://github.com/Awis13/gettingup-recomp): Marc Ecko's Getting Up recompiled for Mac, iPad, iPhone and Apple TV.
- [digger-hd-recomp](https://github.com/Awis13/digger-hd-recomp): Digger HD (PS3) recompiled for Mac, iPad and Apple TV.
- [kalor](https://github.com/Awis13/kalor): a control app and Home Assistant integration for a pellet stove, on a protocol I reverse-engineered.
- [qr](https://github.com/Awis13/qr): a QR code generator in Next.js that runs fully in the browser.

## 🧑‍💻 Background

- 🐧 Three years as a Linux system administrator in a DevOps team: Ansible for multi-environment deployments, PostgreSQL backups and replication monitoring, 10 physical Proxmox nodes with 40+ VMs, an 8 TB+ PostgreSQL migration, Zabbix, Grafana, Keycloak, Wazuh.
- 💼 Then a year of freelance full-stack work on a fintech platform: Django and Celery on the back end, Next.js, React and TypeScript on the front end, AWS.
- 🎓 Systems programming in C at 42 Prague.
- 🧠 Working with language models since 2022, before ChatGPT. I run local models on my own GPU server.

Most of the 2026 work here is built with AI coding agents. I design the work, direct the agents, and review and verify what they produce.
