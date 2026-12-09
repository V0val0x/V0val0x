<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Kirill Zaitsev — Execution Infrastructure for Autonomous AI Agents" src="./assets/banner-dark.svg" width="100%">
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

## Flagship Systems

### [DroidPath](https://github.com/V0val0x/DroidPath) — MCP server for Android with Shadow DOM accessibility reads

[![Release](./assets/badges/release-droidpath.svg)](https://github.com/V0val0x/DroidPath/releases)
[![PyPI](./assets/badges/pypi.svg)](https://pypi.org/project/droidpath/)
[![CI](https://github.com/V0val0x/DroidPath/actions/workflows/ci.yml/badge.svg)](https://github.com/V0val0x/DroidPath/actions/workflows/ci.yml)
[![CodeQL](https://github.com/V0val0x/DroidPath/actions/workflows/codeql.yml/badge.svg)](https://github.com/V0val0x/DroidPath/actions/workflows/codeql.yml)
[![Glama](https://glama.ai/mcp/servers/V0val0x/DroidPath/badges/score.svg)](https://glama.ai/mcp/servers/V0val0x/DroidPath)
[![Stars](./assets/badges/stars-droidpath.svg)](https://github.com/V0val0x/DroidPath/stargazers)
[![License: MIT](./assets/badges/license-mit.svg)](https://github.com/V0val0x/DroidPath/blob/main/LICENSE)

**Stack:** `Rust` · `Tokio` · `Kotlin` · `JNI` · `UiAutomation` · `Python SDK` · `MCP` · `WebSocket Relay` · `Tauri v2`

- **Components:** a headless Kotlin `UiAutomation` Shadow DOM daemon (`android-daemon.jar`), a native Rust core (`AStarPathfinder`, `SpatialGraphEngine`), a standalone Android Companion APK (`127.0.0.1:27289` `AccessibilityService` and on-device Rust A\* over JNI in `crates/droidpath-android`), the MCP server, a Python SDK (`pip install droidpath`) with parameterized macros, SQLite `AgentMemory` and CDP `BrowserSession`, an Anthropic Computer-Use adapter, and a self-hostable WebSocket relay (`droidpath-relay`) for devices behind NAT.
- **Fewer LLM turns:** a route the graph already knows runs as one tool call instead of one LLM turn per tap; the documented replay model puts that at 1 LLM call instead of 4–10 (modeled, not measured with a live LLM; method and logs in [docs/benchmarks.md](https://github.com/V0val0x/DroidPath/blob/main/docs/benchmarks.md)).
- **Safety:** on-device password masking (`***`), Luhn-validated `<CARD>` & `<OTP>` scrubbing, `FLAG_SECURE` / biometric pause, mandatory `requires_confirmation` gates, strict loopback listeners (`127.0.0.1`), RFC 6454 origin checks, and fail-closed SHA-256 verified installers.

[Website](https://v0val0x.github.io/DroidPath/) · [60s Launch Video](https://github.com/V0val0x/DroidPath/releases/download/v2.5.0/droidpath_stage1_master_60s.mp4) · [PyPI](https://pypi.org/project/droidpath/) · [Benchmarks](https://github.com/V0val0x/DroidPath/blob/main/docs/benchmarks.md) · [Cloud Relay](https://github.com/V0val0x/DroidPath/blob/main/docs/relay.md) · [Security](https://github.com/V0val0x/DroidPath/blob/main/SECURITY.md)

---

### [AndOnMac](https://github.com/V0val0x/AndOnMac) — Native macOS 120 Hz Agent Console & Android Mirroring

[![Release](./assets/badges/release-andonmac.svg)](https://github.com/V0val0x/AndOnMac/releases)
[![CI](https://github.com/V0val0x/AndOnMac/actions/workflows/ci.yml/badge.svg)](https://github.com/V0val0x/AndOnMac/actions/workflows/ci.yml)
[![Stars](./assets/badges/stars-andonmac.svg)](https://github.com/V0val0x/AndOnMac/stargazers)
[![License: MIT](./assets/badges/license-mit.svg)](https://github.com/V0val0x/AndOnMac/blob/main/LICENSE)

**Stack:** `SwiftUI` · `Metal` · `VideoToolbox` · `HEVC / H.264` · `Apple Vision` · `SQLite FTS5` · `MCP` · `Homebrew`

- Native macOS 14+ **120 Hz ProMotion** Android console with zero-copy hardware video decoding, Metal rendering, multi-touch gestures, clipboard/file sync, continuity features, and an adaptive streaming pipeline.
- Built-in MCP tools and a three-state **Agentic HUD**, on-device Apple Silicon Vision **OCR + SQLite FTS5 Semantic Screen Recall**, and bit-exact `shadow_graph.json` interoperability with DroidPath.
- Network resilience across USB, Wi-Fi QR pairing, Bonjour, Hotspot, and Bluetooth PAN with automatic USB-to-Wi-Fi handoff (`brew install --cask v0val0x/andonmac/andonmac`).

[Feature Guide](https://github.com/V0val0x/AndOnMac/blob/main/docs/FEATURES.md) · [Install](https://github.com/V0val0x/AndOnMac#installation) · [Releases](https://github.com/V0val0x/AndOnMac/releases) · [Security](https://github.com/V0val0x/AndOnMac/blob/main/SECURITY.md)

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
- **Measurements:** published with the hardware configuration, the workload and a reproducible script.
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
