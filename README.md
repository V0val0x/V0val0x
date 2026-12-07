# Kirill Zaitcev

**AI Engineer — reliable execution infrastructure for autonomous agents.**

Rust · Kotlin · Swift · TypeScript · MCP · Android · macOS · LLM systems

📍 Linz, Austria · MSc Artificial Intelligence @ JKU  
🎯 Open to AI engineering, agent infrastructure, mobile/systems, and ML platform roles

## What I build

- **Agent runtimes and tool infrastructure:** low-latency perception, persistent planning, MCP / OpenAI / Anthropic tool schemas, structured recovery telemetry, and human-in-the-loop safety.
- **Android automation:** no-root Kotlin `UiAutomation`, accessibility / Shadow DOM streaming, ADB, symbolic routing, PII-safe persistent graphs, and reliable multi-step execution.
- **Native macOS:** SwiftUI, Metal, VideoToolbox, Apple Vision, SQLite FTS5, HEVC / H.264, 120 Hz rendering, and local agent tools.
- **Systems engineering:** Rust / Tokio, async transports, cross-platform releases, SHA-256 verified artifacts, fail-closed network checks, and regression testing.

## Selected work

### [DroidPath](https://github.com/V0val0x/DroidPath) — execution layer for LLM-controlled Android

**Stack:** Rust · Tokio · Kotlin · Android Framework / `UiAutomation` · Tauri v2 · MCP · OpenAI / Anthropic schemas  
**Platforms:** Windows · Linux · macOS · Android

[![CI](https://github.com/V0val0x/DroidPath/actions/workflows/ci.yml/badge.svg)](https://github.com/V0val0x/DroidPath/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/V0val0x/DroidPath)](https://github.com/V0val0x/DroidPath/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/V0val0x/DroidPath/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/V0val0x/DroidPath)](https://github.com/V0val0x/DroidPath/stargazers)

- Streams live accessibility / Shadow DOM diffs and combines them with a persistent **A\* spatial graph**, bounded discovery, self-correction, and structured PII-redacted telemetry.
- Reuses learned multi-screen routes to reduce **4–10 LLM calls per task to one**, with reproducible cold/warm benchmarks.
- **Measured on a Google Pixel 10a, Android Settings, 54 nodes:** `0.32 ms` steady-state UI reads vs `2,423.9 ms` for `adb uiautomator dump` (**7,575× faster**). In the documented replay cost model, **$0.12 vs $23.02 per 1,000 tasks** versus pure-VLM loops.
- Safety controls include on-device password masking, Luhn-validated card scrubbing, OTP redaction, `FLAG_SECURE` / biometric pause, hazardous-action confirmation, loopback-only transports, RFC 6454 origin checks, host validation, and SHA-256 verified installers.

[Benchmarks & methodology](https://github.com/V0val0x/DroidPath/blob/main/docs/benchmarks.md) · [Architecture](https://github.com/V0val0x/DroidPath#architecture) · [Security](https://github.com/V0val0x/DroidPath/blob/main/SECURITY.md) · [Releases](https://github.com/V0val0x/DroidPath/releases) · [Launch story](https://github.com/V0val0x/DroidPath/blob/main/docs/habr_article.md)

### [AndOnMac](https://github.com/V0val0x/AndOnMac) — native macOS agent console + Android mirroring

**Stack:** SwiftUI · Metal · VideoToolbox · HEVC / H.264 · Apple Vision · SQLite FTS5 · MCP · DroidPath  
**Platforms:** macOS 14+ · Android

[![CI](https://github.com/V0val0x/AndOnMac/actions/workflows/ci.yml/badge.svg)](https://github.com/V0val0x/AndOnMac/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/V0val0x/AndOnMac)](https://github.com/V0val0x/AndOnMac/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/V0val0x/AndOnMac/blob/main/LICENSE)

- Native **120 Hz ProMotion** mirroring with hardware decoding, Metal rendering, gestures, device frames, clipboard/file transfer, app windows, and adaptive streaming.
- Built-in agent tools and a three-state agentic HUD; human confirmation, `FLAG_SECURE`, biometric handoff, PII-safe transport, and hazardous-action protections.
- On-device **OCR** and searchable screen recall; persistent **A\*** routing; bit-exact `shadow_graph.json` interoperability with DroidPath.
- Connectivity includes USB, Android Wireless Debugging / QR, Bonjour, hotspot, Bluetooth PAN, and automatic USB-to-Wi-Fi handoff.

[Feature guide & architecture](https://github.com/V0val0x/AndOnMac/blob/main/docs/FEATURES.md) · [Install](https://github.com/V0val0x/AndOnMac#installation) · [Releases](https://github.com/V0val0x/AndOnMac/releases) · [Security](https://github.com/V0val0x/AndOnMac/blob/main/SECURITY.md)

## Reusable open-source packages

- **[AndroidMCPKit](https://github.com/V0val0x/AndroidMCPKit)** — zero-dependency Swift MCP server + self-healing Visual-to-MCP macros for Android on macOS.
- **[MetalScrcpyKit](https://github.com/V0val0x/MetalScrcpyKit)** — zero-copy 120 Hz H.264 / HEVC VideoToolbox decoding + Metal `CAMetalLayer` rendering for macOS.
- **[VisionScreenRecallKit](https://github.com/V0val0x/VisionScreenRecallKit)** — on-device Apple Silicon OCR + SQLite FTS5 semantic screen memory for macOS.
- **[ADBConnectKit](https://github.com/V0val0x/ADBConnectKit)** — zero-dependency Swift SDK for Android USB, Wi-Fi QR pairing, Bonjour, hotspot, and Bluetooth PAN on macOS.

## Engineering principles

- **Fail safe:** safe defaults, explicit human control, irreversible-action confirmation, `FLAG_SECURE`, PII minimization, and structured recovery instead of silent failure.
- **Evidence over hype:** reproducible benchmarks on real hardware; publish hardware, workload, assumptions, warm/cold conditions, and methodology; regression-test behavior.
- **Security by construction:** minimize transported data, loopback-only local listeners, validate origins/hosts, verify release artifacts, and keep secrets out of logs and persistence.
- **Cross-platform quality:** test supported targets; CI for Windows / Linux / macOS; Rust `fmt` + Clippy; Kotlin, Swift, Node, Python, desktop, release, and security checks where applicable.

## Skills

| Area | Technologies |
| --- | --- |
| **Languages** | Rust · Kotlin · Swift · TypeScript · Python · C# · C++ |
| **Agent systems** | MCP · LLM tool orchestration · OpenAI / Anthropic schemas · GUI agents · persistent graphs · A\* · failure recovery |
| **Android** | `UiAutomation` · accessibility · Shadow DOM · ADB · `app_process` · no-root on-device daemons · Android Framework |
| **macOS** | SwiftUI · Metal · VideoToolbox · Apple Vision · SQLite FTS5 · screen mirroring · HEVC / H.264 |
| **Backend / systems** | Tokio · async Rust · NDJSON · TCP · HTTP / SSE · SHA-256 · fail-closed validation · CI/CD |

## Experience

**JKU Racing Team (Formula Student)** · Vehicle Software Department  
Built team-wide AI-agent tooling that auto-provisions MCP servers, skills and settings per branch, with codeowner-controlled repository defaults.

## Education

**MSc Artificial Intelligence — [Johannes Kepler University Linz (JKU)](https://www.jku.at/en/), Linz, Austria**

## Contact

Open to AI engineering roles, research collaborations, and agent-infrastructure work.

📫 **Email:** [zaitsevk22@gmail.com](mailto:zaitsevk22@gmail.com) · **LinkedIn:** [kirill-zaitsev-ai](https://www.linkedin.com/in/kirill-zaitsev-ai/) · **GitHub:** [@V0val0x](https://github.com/V0val0x)
