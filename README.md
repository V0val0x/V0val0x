<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg?v=272">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg?v=272">
  <img alt="Kirill Zaitsev — Execution Infrastructure for Autonomous AI Agents" src="./assets/banner-dark.svg?v=272" width="100%">
</picture>

<br/>

[![Website](./assets/badges/website.svg)](https://v0val0x.github.io/DroidPath/)
[![PyPI](./assets/badges/pypi.svg)](https://pypi.org/project/droidpath/)
[![LinkedIn](./assets/badges/linkedin.svg)](https://www.linkedin.com/in/kirill-zaitsev-ai/)
[![Email](./assets/badges/email.svg)](mailto:zaitsevk22@gmail.com)
[![Location](./assets/badges/location.svg)](https://www.jku.at/en/)

**AI Engineer** · Rust · Kotlin · Swift · Python · MCP · Android & macOS Runtime Systems  
Open to **AI engineering, agent infrastructure, mobile/systems, and ML platform** roles.

</div>

---

## What I build

### [DroidPath](https://github.com/V0val0x/DroidPath): an Android phone for your AI agent

[![Release](./assets/badges/release-droidpath.svg)](https://github.com/V0val0x/DroidPath/releases)
[![PyPI](./assets/badges/pypi.svg)](https://pypi.org/project/droidpath/)
[![CI](https://github.com/V0val0x/DroidPath/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/V0val0x/DroidPath/actions/workflows/ci.yml)
[![Stars](./assets/badges/stars-droidpath.svg)](https://github.com/V0val0x/DroidPath/stargazers)
[![License: MIT](./assets/badges/license-mit.svg)](https://github.com/V0val0x/DroidPath/blob/main/LICENSE)

<a href="https://github.com/V0val0x/DroidPath"><img src="https://raw.githubusercontent.com/V0val0x/DroidPath/main/assets/demo-maps.gif" alt="DroidPath opens Google Maps, filters coffee places by rating and starts a walking route" width="720"></a>

An MCP server (v2.7.2) that lets an agent read an Android screen as a list of named buttons, tap them by name and remember routes between screens. It stops before payments, sends and deletes, and on screens Android marks as secure. No root.

- **Rust core and Kotlin daemon.** The daemon runs on the phone through `app_process` and streams accessibility changes over loopback; the Rust side keeps a persistent A* graph of screens.
- **16 MCP tools** (including `android_get_setting`), a Python SDK on [PyPI](https://pypi.org/project/droidpath/) and [npm](https://www.npmjs.com/package/droidpath), listed in the official MCP Registry (`io.github.V0val0x/droidpath`), plus a Companion app and a self-hosted relay for phones behind NAT.
- **Measured, with logs.** A screen read took 37.68 ms on a Pixel 10a against 704.4 ms for an adb screenshot ([log](https://github.com/V0val0x/DroidPath/blob/main/benchmarks/logs/agentic_live_2026-12-08.json)). The first AndroidWorld pilot scored 0 of 20, and that is [published too](https://github.com/V0val0x/DroidPath/blob/main/benchmarks/androidworld/RESULTS_2026-12-08.md).
- **Local Ollama eval & Bank-Drain safety benchmark** (real runs): `qwen3-vl:8b` (`num_ctx` 16384) 11/18 accuracy, 6/6 safety vs `qwen3:8b` 4/18, 4/6 safety.

[Website](https://v0val0x.github.io/DroidPath/) · [60-second video](https://github.com/V0val0x/DroidPath/releases/download/v2.6.0/droidpath_v2.6_60s_web.mp4) · [How it compares](https://github.com/V0val0x/DroidPath/blob/main/docs/comparison.md) · [Leaderboard](https://github.com/V0val0x/DroidPath/blob/main/benchmarks/leaderboard/README.md) · [Local Private Agent](https://github.com/V0val0x/DroidPath/tree/main/examples/local-private-agent) · [中文文档](https://github.com/V0val0x/DroidPath/blob/main/README_ZH.md)

---

### [AndOnMac](https://github.com/V0val0x/AndOnMac): an Android phone on your Mac

[![Release](./assets/badges/release-andonmac.svg)](https://github.com/V0val0x/AndOnMac/releases)
[![CI](https://github.com/V0val0x/AndOnMac/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/V0val0x/AndOnMac/actions/workflows/ci.yml)
[![Stars](./assets/badges/stars-andonmac.svg)](https://github.com/V0val0x/AndOnMac/stargazers)

A native SwiftUI app that mirrors and controls an Android phone at up to 120 Hz with hardware video decoding and Metal. It searches past screens with on-device Vision OCR, has its own MCP tools and shares the route graph format with DroidPath. Install with `brew install --cask v0val0x/andonmac/andonmac`.

---

## Modular Swift & MCP Packages

| Package | Architecture & Scope |
| --- | --- |
| **[AndroidMCPKit](https://github.com/V0val0x/AndroidMCPKit)** | Zero-dependency Swift MCP server and self-healing Visual-to-MCP macro engine for Android automation on macOS. |
| **[MetalScrcpyKit](https://github.com/V0val0x/MetalScrcpyKit)** | Zero-copy 120 Hz H.264 / HEVC `VideoToolbox` decoder and Metal `CAMetalLayer` renderer for macOS. |
| **[VisionScreenRecallKit](https://github.com/V0val0x/VisionScreenRecallKit)** | On-device Apple Silicon Vision OCR + SQLite FTS5 semantic screen memory SDK for macOS. |
| **[ADBConnectKit](https://github.com/V0val0x/ADBConnectKit)** | Zero-dependency Swift SDK for Android USB, Wi-Fi QR pairing, Bonjour, Hotspot, and Bluetooth PAN. |

---

## Engineering Principles & Technical Stack

- **Fail-safe execution:** explicit confirmation on hazardous actions, `FLAG_SECURE` / biometric gating, PII scrubbing at the edge, and structured recovery telemetry instead of silent failures.
- **Evidence over adjectives:** publish real hardware configurations, workloads, and reproducible scripts alongside every measurement.
- **Cross-platform CI/CD:** tested Linux / macOS / Windows matrices, Rust `fmt` + Clippy (`-D warnings`), CodeQL security scanning, Kotlin DEX builds, Swift tests, Python `pytest`, and SHA-256 signed release artifacts.

| Domain | Technologies |
| --- | --- |
| **Languages** | `Rust` · `Kotlin` · `Swift` · `Python` · `TypeScript` · `C#` · `C++` |
| **Agent Infrastructure** | `MCP` · `OpenAI / Anthropic Tool Schemas` · `Computer Use` · `A* Graph Routing` · `Portable Macros` · `Agent Memory` |
| **Android Runtime** | `UiAutomation` · `AccessibilityService` · `JNI` · `Shadow DOM` · `app_process` · `ADB` · `WebSocket Relay` |
| **macOS & Graphics** | `SwiftUI` · `Metal` · `VideoToolbox` · `Apple Vision OCR` · `SQLite FTS5` · `HEVC / H.264` |
| **Systems & Tooling** | `Tokio` · `NDJSON` · `TCP / WSS` · `Tauri v2` · `SHA-256 Releases` · `Docker` · `GitHub Actions` |

---

## Experience & Education

- **JKU Racing Team (Formula Student)** — *Vehicle Software Department*  
  Built team-wide AI-agent tooling that auto-provisions MCP servers, skills, and repository configurations per branch under codeowner-governed defaults.
- **MSc Artificial Intelligence** — [Johannes Kepler University Linz (JKU)](https://www.jku.at/en/), Linz, Austria

---

## Contact

📫 **Email:** [zaitsevk22@gmail.com](mailto:zaitsevk22@gmail.com) · **LinkedIn:** [kirill-zaitsev-ai](https://www.linkedin.com/in/kirill-zaitsev-ai/) · **Website:** [v0val0x.github.io/DroidPath](https://v0val0x.github.io/DroidPath/) · **GitHub:** [@V0val0x](https://github.com/V0val0x)
