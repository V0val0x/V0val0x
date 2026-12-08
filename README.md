<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Kirill Zaitsev — Execution Infrastructure for Autonomous AI Agents" src="./assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![Website](https://img.shields.io/badge/DroidPath_Website-v0val0x.github.io-B6F36A?style=flat-square&labelColor=0B0D0F)](https://v0val0x.github.io/DroidPath/)
[![PyPI](https://img.shields.io/pypi/v/droidpath?style=flat-square&label=PyPI%20droidpath&color=56D9E8&labelColor=0B0D0F)](https://pypi.org/project/droidpath/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-kirill--zaitsev--ai-0A66C2?style=flat-square&logo=linkedin&labelColor=0B0D0F)](https://www.linkedin.com/in/kirill-zaitsev-ai/)
[![Email](https://img.shields.io/badge/Email-zaitsevk22%40gmail.com-12161A?style=flat-square&labelColor=0B0D0F)](mailto:zaitsevk22@gmail.com)
[![Location](https://img.shields.io/badge/Linz%2C_Austria-JKU_MSc_AI-12161A?style=flat-square&labelColor=0B0D0F)](https://www.jku.at/en/)

**AI Engineer** · Rust · Kotlin · Swift · Python · MCP · Android & macOS Runtime Systems  
Open to **AI engineering, agent infrastructure, mobile/systems, and ML platform** roles.

</div>

---

## Flagship Systems

### [DroidPath](https://github.com/V0val0x/DroidPath) — Sub-Millisecond Android Execution Layer for AI Agents

[![Release](https://img.shields.io/github/v/release/V0val0x/DroidPath?style=flat-square&color=brightgreen)](https://github.com/V0val0x/DroidPath/releases)
[![PyPI](https://img.shields.io/pypi/v/droidpath?style=flat-square&color=brightgreen&label=PyPI)](https://pypi.org/project/droidpath/)
[![CI](https://img.shields.io/github/actions/workflow/status/V0val0x/DroidPath/ci.yml?style=flat-square&label=CI)](https://github.com/V0val0x/DroidPath/actions/workflows/ci.yml)
[![CodeQL](https://img.shields.io/github/actions/workflow/status/V0val0x/DroidPath/codeql.yml?style=flat-square&label=CodeQL)](https://github.com/V0val0x/DroidPath/actions/workflows/codeql.yml)
[![Glama](https://glama.ai/mcp/servers/V0val0x/DroidPath/badges/score.svg)](https://glama.ai/mcp/servers/V0val0x/DroidPath)
[![Stars](https://img.shields.io/github/stars/V0val0x/DroidPath?style=flat-square)](https://github.com/V0val0x/DroidPath/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](https://github.com/V0val0x/DroidPath/blob/main/LICENSE)

**Stack:** `Rust` · `Tokio` · `Kotlin` · `JNI` · `UiAutomation` · `Python SDK` · `MCP` · `WebSocket Relay` · `Tauri v2`

- **Full-stack v2.5.0 execution layer:** pairs a headless Kotlin `UiAutomation` Shadow DOM daemon (`android-daemon.jar`), a native Rust core (`AStarPathfinder`, `SpatialGraphEngine`), a **Standalone Android Companion APK** (`127.0.0.1:27289` `AccessibilityService` + **on-device Rust A\* over JNI** in `crates/droidpath-android`), **9 MCP tools**, an official **Python SDK** (`pip install droidpath` with parameterized macros, SQLite `AgentMemory`, and CDP `BrowserSession`), an **Anthropic Computer-Use Adapter**, and a **self-hostable WebSocket Cloud Relay** (`droidpath-relay`) for devices behind NAT.
- **Measured hardware performance (Google Pixel 10a, Android Settings, 54 nodes):** **`0.32 ms`** steady-state UI tree reads vs **`2,423.9 ms`** for `adb uiautomator dump` (**7,575× faster**), executing multi-screen flows in **1 LLM call instead of 4–10** (`$0.12 vs $23.02` per 1,000 tasks in the documented replay model).
- **Reproducible 5-task Computer-Use benchmark (`compare_computer_use.py`):** **`28,254 → 11,037`** tokens (**`2.56×` fewer**), **`$0.10204 → $0.03911`** cost (**`2.61×` lower**), and **`0.045 ms`** added loopback relay latency at **`5/5 vs 5/5`** parity.
- **Safety by construction:** on-device password masking (`***`), Luhn-validated `<CARD>` & `<OTP>` scrubbing, `FLAG_SECURE` / biometric pause, mandatory `requires_confirmation` gates, strict loopback listeners (`127.0.0.1`), RFC 6454 origin checks, and fail-closed SHA-256 verified installers.

[Website](https://v0val0x.github.io/DroidPath/) · [60s Launch Video](https://github.com/V0val0x/DroidPath/releases/download/v2.5.0/droidpath_stage1_master_60s.mp4) · [PyPI](https://pypi.org/project/droidpath/) · [Benchmarks](https://github.com/V0val0x/DroidPath/blob/main/docs/benchmarks.md) · [Cloud Relay](https://github.com/V0val0x/DroidPath/blob/main/docs/relay.md) · [Security](https://github.com/V0val0x/DroidPath/blob/main/SECURITY.md)

---

### [AndOnMac](https://github.com/V0val0x/AndOnMac) — Native macOS 120 Hz Agent Console & Android Mirroring

[![Release](https://img.shields.io/github/v/release/V0val0x/AndOnMac?style=flat-square&color=brightgreen)](https://github.com/V0val0x/AndOnMac/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/V0val0x/AndOnMac/ci.yml?style=flat-square&label=CI)](https://github.com/V0val0x/AndOnMac/actions/workflows/ci.yml)
[![Stars](https://img.shields.io/github/stars/V0val0x/AndOnMac?style=flat-square)](https://github.com/V0val0x/AndOnMac/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](https://github.com/V0val0x/AndOnMac/blob/main/LICENSE)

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
