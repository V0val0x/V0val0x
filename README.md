# Kirill Zaitsev

AI engineer — execution infrastructure for autonomous agents on Android.

📍 Linz, Austria · MSc Artificial Intelligence @ JKU · open to AI engineering opportunities

### Highlights

- **[DroidPath](https://github.com/V0val0x/DroidPath)** — cross-platform MCP server + Rust core that lets LLM agents control Android devices through a live accessibility stream (0.32 ms per UI tree, ~7,500× faster than `uiautomator dump`) and a persistent A\* screen graph, cutting agent task cost from ~$23 to ~$0.12 per 1,000 tasks versus screenshot-only loops. Zero-PII by design: Luhn card masking, OTP redaction, `FLAG_SECURE` gates, human-in-the-loop confirmation for hazardous actions.
- **[AndOnMac](https://github.com/V0val0x/AndOnMac)** — native macOS companion app: Metal 120Hz agentic HUD, H.264 WebCodecs mirroring, bit-exact spatial graph interop with DroidPath.

### Stack

`Rust` · `Kotlin (Android Framework / UiAutomation)` · `Swift / Metal` · `TypeScript` · `Tauri v2` · `MCP` · `Tokio`

### Engineering principles

Fail-closed security (SHA-256 verified installers, loopback-only transports, RFC 6454 origin checks) · reproducible benchmarks on real hardware · 100% test coverage in CI across Windows, Linux and macOS.

<p>
  <a href="https://github.com/V0val0x/DroidPath/stargazers">
    <img src="https://img.shields.io/github/stars/V0val0x/DroidPath?style=for-the-badge&label=DroidPath&logo=github" alt="DroidPath stars" />
  </a>
  <a href="https://github.com/V0val0x/AndOnMac/stargazers">
    <img src="https://img.shields.io/github/stars/V0val0x/AndOnMac?style=for-the-badge&label=AndOnMac&logo=github" alt="AndOnMac stars" />
  </a>
  <a href="https://github.com/V0val0x?tab=followers">
    <img src="https://img.shields.io/github/followers/V0val0x?style=for-the-badge&logo=github" alt="followers" />
  </a>
</p>
