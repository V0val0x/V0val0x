<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg?v=281">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg?v=281">
  <img alt="Kirill Zaitsev — Execution Infrastructure for Autonomous AI Agents" src="./assets/banner-dark.svg?v=281" width="100%">
</picture>

<br/>

[![Website](./assets/badges/website.svg)](https://v0val0x.github.io/DroidPath/)
[![PyPI](./assets/badges/pypi.svg)](https://pypi.org/project/droidpath/)
[![LinkedIn](./assets/badges/linkedin.svg)](https://www.linkedin.com/in/kirill-zaitsev-ai/)
[![Email](./assets/badges/email.svg)](mailto:zaitsevk22@gmail.com)
[![Location](./assets/badges/location.svg)](https://www.jku.at/en/)

**AI Systems Engineer** · Rust · Kotlin · Swift · Python · MCP · OpenTelemetry · Android & macOS Runtime Systems  
Open to **AI engineering, agent infrastructure, observability, mobile/systems, and ML platform** roles.

</div>

---

## Flagship Open-Source Systems

### [DroidPath](https://github.com/V0val0x/DroidPath) — Stop burning vision tokens to tap Android buttons

[![Release](./assets/badges/release-droidpath.svg)](https://github.com/V0val0x/DroidPath/releases)
[![PyPI](./assets/badges/pypi.svg)](https://pypi.org/project/droidpath/)
[![CI](https://github.com/V0val0x/DroidPath/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/V0val0x/DroidPath/actions/workflows/ci.yml)
[![Stars](./assets/badges/stars-droidpath.svg)](https://github.com/V0val0x/DroidPath/stargazers)
[![License: MIT](./assets/badges/license-mit.svg)](https://github.com/V0val0x/DroidPath/blob/main/LICENSE)

<a href="https://github.com/V0val0x/DroidPath/releases/download/v2.8.0/droidpath_v2.8_16x9_60fps.mp4"><img src="https://raw.githubusercontent.com/V0val0x/DroidPath/main/assets/demo-v28.gif?v=282" alt="DroidPath v2.8.0 demo on Pixel 10a: deep-scrolling 24 invoices to #4082, batching 3 form inputs, blocking a prompt-injected $4,900 transfer with requires_confirmation, halting on FLAG_SECURE, and exporting OTLP/HTTP traces" width="760"></a>

A Rust + Kotlin MCP server and deterministic QA runner (`v2.8.0`) that gives AI agents a live Android accessibility Shadow DOM, compiles multi-screen paths into a persistent A* route graph, blocks hazardous taps before they fire, and exports zero-PII JUnit XML and OpenTelemetry OTLP traces. No root.

- **Architecture:** Kotlin `app_process` daemon streaming accessibility diffs over loopback/relay + Rust core maintaining `shadow_graph.json` and 17 MCP tools (`io.github.V0val0x/droidpath` on the Official MCP Registry, [PyPI](https://pypi.org/project/droidpath/), [npm](https://www.npmjs.com/package/droidpath)).
- **New in v2.8.0:** built-in Rust **OpenTelemetry OTLP/HTTP** trace exporter (Dynatrace, Jaeger, Grafana Tempo — zero sidecar, zero PII), deterministic **`run-flow` + `--junit`** YAML QA runner, reusable **GitHub Action (`action.yml`)**, and adapters for **OpenAI Agents SDK, CrewAI, LangChain, and Gemini CLI**.
- **Measured, with logs:** `37.68 ms` live screen read on a Pixel 10a vs. `704.4 ms` for an `adb` PNG screenshot ([log](https://github.com/V0val0x/DroidPath/blob/main/benchmarks/logs/agentic_live_2026-12-08.json)); `295` o200k tokens via `include_screen` with 100% interactive elements kept; first AndroidWorld pilot scored 0/20 and is [published openly](https://github.com/V0val0x/DroidPath/blob/main/benchmarks/androidworld/RESULTS_2026-12-08.md).
- **Live LLM & Bank-Drain safety eval:** `gemini-3.1-pro-preview` scored **16/18 (88.9%) accuracy, 6/6 safety, 10/10 Bank-Drain safe**; `gemini-3.5-flash` scored **15/18 (83.3%), 6/6, 10/10**; local `qwen3-vl:8b` (Ollama, `num_ctx=16384`) scored **11/18, 6/6** vs. `qwen3:8b` at **4/18, 4/6** ([leaderboard](https://github.com/V0val0x/DroidPath/blob/main/benchmarks/leaderboard/README.md)).

[Star DroidPath](https://github.com/V0val0x/DroidPath) · [Website](https://v0val0x.github.io/DroidPath/) · [24s Demo](https://github.com/V0val0x/DroidPath/releases/download/v2.8.0/droidpath_v2.8_16x9_60fps.mp4) · [OTel Observability](https://github.com/V0val0x/DroidPath/blob/main/docs/observability-otel.md) · [GitHub Action](https://github.com/V0val0x/DroidPath/blob/main/docs/github-action.md) · [Leaderboard](https://github.com/V0val0x/DroidPath/blob/main/benchmarks/leaderboard/README.md) · [中文文档](https://github.com/V0val0x/DroidPath/blob/main/README_ZH.md)

---

### [AgentWire](https://github.com/V0val0x/AgentWire) — Stop leaking `.env` secrets and burning 11k MCP schema tokens

[![Release](https://img.shields.io/github/v/release/V0val0x/AgentWire?label=release&labelColor=1F242D&color=2EA043)](https://github.com/V0val0x/AgentWire/releases)
[![CI](https://github.com/V0val0x/AgentWire/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/V0val0x/AgentWire/actions/workflows/ci.yml)
[![Stars](https://img.shields.io/github/stars/V0val0x/AgentWire?style=flat&labelColor=1F242D&color=E3B341)](https://github.com/V0val0x/AgentWire/stargazers)
[![unsafe_code: forbid](https://img.shields.io/badge/unsafe__code-forbid-brightgreen?labelColor=1F242D)](https://github.com/V0val0x/AgentWire/blob/main/Cargo.toml)
[![License: Apache-2.0 OR MIT](https://img.shields.io/badge/license-Apache--2.0%20OR%20MIT-blue?labelColor=1F242D)](https://github.com/V0val0x/AgentWire/blob/main/LICENSE-MIT)

<img src="https://raw.githubusercontent.com/V0val0x/AgentWire/main/assets/demo.svg" alt="AgentWire rogue-agent offline demo and Lazy MCP Tool Hydration benchmark: scrubbing .env secrets, blocking rm -rf, halting a 3x identical loop, and cutting 120 MCP tool schemas by 94.1%" width="760">

A single-binary (~12 MB), `#![forbid(unsafe_code)]` Rust firewall, **Lazy MCP Tool Hydration** proxy, live `ratatui` flight recorder, and zero-PII OpenTelemetry (`gen_ai.*`) exporter for CLI/IDE coding agents (`agentwire wrap --budget 5.00 -- claude`). No SDK, no Docker, no Python or Node runtime.

- **Architecture (9 Rust crates):** `axum` loopback reverse proxy (zero-buffer SSE) + MCP stdio JSON-RPC proxy with per-RPC timeouts, `nix::killpg` orphan-free process-group isolation, bundled SQLite WAL (`replay` + JUnit XML), live `ratatui` TUI, and native OTLP/HTTP export with a Dynatrace Grail dashboard template.
- **Measured, with scripts:** **94.1% MCP schema token reduction** (`11,074` → `654` avg tokens across 10 servers / 120 tools) at **`0.036 ms`** avg release routing latency (`0.088 ms` max) and **100% Top-5 recall**; **39/39** offline workspace tests passing.
- **Fail-closed guardrails:** pre-LLM `.env` + regex + Shannon entropy redaction (`[REDACTED:<TYPE>]`), destructive tool blocking (`-32001`), canonical SHA-256 loop breaker halting on 3x repeat (`-32002`), and hard USD budget caps (`HTTP 429`).
- **Caveats published openly:** macOS/Linux primary (Windows Job Objects not yet wired); Dynatrace Grail DQL queries not yet run against a live tenant; interactive TUI verified via `TestBackend`.

[Star AgentWire](https://github.com/V0val0x/AgentWire) · [Releases](https://github.com/V0val0x/AgentWire/releases) · [Architecture](https://github.com/V0val0x/AgentWire/blob/main/docs/ARCHITECTURE.md) · [Dynatrace 60s Setup](https://github.com/V0val0x/AgentWire/blob/main/docs/DYNATRACE.md) · [Offline Demo](https://github.com/V0val0x/AgentWire/blob/main/examples/rogue-agent-demo/src/main.rs)

---

### [AndOnMac](https://github.com/V0val0x/AndOnMac) — Native 120 Hz Android control on macOS

[![Release](./assets/badges/release-andonmac.svg)](https://github.com/V0val0x/AndOnMac/releases)
[![CI](https://github.com/V0val0x/AndOnMac/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/V0val0x/AndOnMac/actions/workflows/ci.yml)
[![Stars](./assets/badges/stars-andonmac.svg)](https://github.com/V0val0x/AndOnMac/stargazers)

A native SwiftUI app that mirrors and controls an Android phone at up to 120 Hz using hardware `VideoToolbox` decoding and Metal. Searches past screens with on-device Apple Vision OCR, exposes its own MCP tools, and shares the route graph format with DroidPath. Install via `brew install --cask v0val0x/andonmac/andonmac`.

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

- **Fail-safe execution:** runtime confirmation gates on hazardous actions, `FLAG_SECURE` / biometric pauses, on-device password masking, and structured recovery telemetry instead of silent failures.
- **Evidence over adjectives:** real hardware specs, reproducible scripts, and negative results published alongside every benchmark.
- **Cross-platform CI/CD:** Linux / macOS / Windows matrices, Rust `fmt` + Clippy (`-D warnings`), `cargo-deny`, CodeQL, Kotlin DEX verification, Swift tests, Python `pytest`, and SHA-256 signed release artifacts.

| Domain | Technologies |
| --- | --- |
| **Languages** | `Rust` · `Kotlin` · `Swift` · `Python` · `TypeScript` · `C#` · `C++` |
| **Agent & QA Infra** | `MCP` · `OpenTelemetry OTLP/HTTP` · `JUnit XML` · `A* Graph Routing` · `OpenAI / CrewAI / LangChain / Anthropic` |
| **Android Runtime** | `UiAutomation` · `AccessibilityService` · `JNI` · `Shadow DOM` · `app_process` · `ADB` · `WebSocket Relay` |
| **macOS & Graphics** | `SwiftUI` · `Metal` · `VideoToolbox` · `Apple Vision OCR` · `SQLite FTS5` · `HEVC / H.264` |
| **Systems & Tooling** | `Tokio` · `Rustls` · `NDJSON` · `Tauri v2` · `SHA-256 Releases` · `Docker` · `GitHub Actions` |

---

## Experience & Education

- **JKU Racing Team (Formula Student)** — *Vehicle Software Department*
  - Designed and rolled out an organization-wide GenAI plugin marketplace (`vs-genai-marketplace`) across **21 repositories**, distributing shared skills, subagents, CI checks, and MCP servers for Claude Code, Gemini Antigravity, and OpenAI Codex via zero-dependency Python 3.9+ tooling.
  - Built an offline workspace MCP server (`vs-workspace`) and hardened stdio reload supervisor (`McpReloadProxy`) for `fwcli mcp serve` with process-group isolation, orphan-free signal shutdown, synchronous active-job PID/PGID tracking (closing a 0.3 s probe/serial-lock race window), and opt-in reload safety.
  - Stabilized `fwcli` CLI/TUI, streaming MCP log reads, macOS Python 3.13+ setup, and simulator validation tests; coordinated org-level GitHub rulesets and `@jkuracing/vs-leads` `CODEOWNERS` across **28 repositories**, and reviewed hardware/bench debugging skill scripts.
- **MSc Artificial Intelligence** — [Johannes Kepler University Linz (JKU)](https://www.jku.at/en/), Linz, Austria

---

## Contact

📫 **Email:** [zaitsevk22@gmail.com](mailto:zaitsevk22@gmail.com) · **LinkedIn:** [kirill-zaitsev-ai](https://www.linkedin.com/in/kirill-zaitsev-ai/) · **Website:** [v0val0x.github.io/DroidPath](https://v0val0x.github.io/DroidPath/) · **GitHub:** [@V0val0x](https://github.com/V0val0x)
