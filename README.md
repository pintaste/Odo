# Odo

English | [简体中文](README.zh-CN.md)

Odo is a native macOS 14+ menu bar app and companion CLI (`odo-cli`) for tracking AI coding agent quotas, local token spend, and cross-agent session handoffs. It runs in pure Swift (`AppKit` and `SwiftUI`) with no Electron wrapper and no external `agyx` or `ccx` binaries.

![Odo Quotas Ticker Board](docs/screenshots/quotas-light.png)

## Install

Download the latest `Odo-v*-macOS-arm64.zip` from [GitHub Releases](https://github.com/pintaste/Odo/releases/latest), unzip it, and drag `Odo.app` into `/Applications` or `~/Applications`.

```bash
open ~/Applications/Odo.app
```

Release builds are ad-hoc signed for Apple Silicon Macs on macOS 14 or newer. If Gatekeeper blocks the first launch, clear the quarantine flag and open the app again:

```bash
xattr -dr com.apple.quarantine ~/Applications/Odo.app
open ~/Applications/Odo.app
```

Starting with `v1.2.0`, Odo includes a built-in pure-Swift updater (`Settings › About` and right-click `Check for Updates…`) verified by Ed25519 signatures and SHA-256 checksums, using atomic APFS bundle swapping (`renameatx_np`) without interrupting active `odo-cli mcp` sessions, with optional HTTPS GitHub mirror support. Update checks fetch the signed release descriptor via `odo.pinw.ca` (falling back directly to GitHub on any error), sending only the Odo version and macOS version for daily-rotating-salt anonymous active counts — no account, usage, or persistent device ID is ever sent, and disabling automatic checks keeps Odo completely offline.

## Menu Bar, Popover, and Appearance Studio

Click the menu bar item to open a `316pt` popover (tabbed or stacked), copy an unclipped 2× Retina share card straight to the clipboard (with accounts masked), or pin it as a borderless draggable floating panel across Spaces. In Settings or the right-click Display menu, compose your menu bar across three slots (**Brand**: None / Icon / Badge, **Indicator**: None / Dual Bars / Vertical / Ring / Fuel, **Text**: None / Percent / Two-Line) with Capsule Pill and Tightest-Only modifiers, Color or System Mono mode, Remaining % or Used %, 4 menu bar text sizes (`Compact`, `Standard`, `Large`, and native-matched `System`), 6 quick presets, and drag-and-drop pinned provider reordering (up to 6 items).

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/popover-light.png" width="320" alt="Odo Menu Bar Popover (Liquid Glass Light)" /></td>
    <td align="center"><img src="docs/screenshots/popover-dark.png" width="320" alt="Odo Menu Bar Popover (Liquid Glass Dark)" /></td>
  </tr>
</table>

Odo ships with **11 themes** (5 Light, 6 Dark — including macOS 26/27 **Liquid Glass** / Frosted Glass with Clear, Balanced, and Tinted clarity levels, independent Light/Dark Auto-mode slots, Solarized, Nord, Catppuccin, True Black, and Monochrome Cards), **12 accent modes**, **6 built-in font presets** (`SF Pro`, `SF Rounded`, `New York`, `Avenir Next`, bundled `JetBrains Mono`, and bundled `Odo WenKai`), and **3 interface text sizes** (`Compact`, `Standard`, `Comfortable`). A non-modal 3-step **Appearance Studio** lets you preview themes, fonts, sizing, and menu bar layouts live before applying. Switching between English and Simplified Chinese takes effect immediately.

![Odo Appearance Studio](docs/screenshots/onboarding-dark.png)

## Subscription Quotas and 29 Provider Presets

Odo monitors live 5-hour and 7-day rolling windows (matching `windowDurationMins` before slot order for Codex), reset countdowns, and burn-rate pace indicators for **Claude**, **ChatGPT / Codex**, and **Antigravity**, displayed in a column-aligned **Quota Ticker Board** with inline expandable drawers and stacked top-right alert toasts.

For Antigravity, Odo manages multiple Google accounts directly through browser PKCE login and macOS Keychain slot switching. A background guard watches `login.keychain-db` with POSIX `stat()` rather than polling subprocesses, and secrets are written through `/usr/bin/security -i` stdin so tokens never appear in process argument lists.

Beyond the three native agents and passive local `~/.config/magpie/quotas.json` sync, Odo ships with **29 provider presets**:

- **Browser OAuth or device flow (5)**: ChatGPT / Codex, Claude, GitHub Copilot (including GitHub Enterprise), Grok (xAI Device Flow OAuth + local `~/.grok` CLI detection), and OpenRouter.
- **Plans with rolling windows (13)**: Kimi Code, Zhipu GLM, Z.ai, MiniMax, Volcengine Ark (HMAC-SHA256), Tencent Cloud Token Plan (TC3-HMAC-SHA256), Alibaba Bailian (ACS3-HMAC-SHA256), Xiaomi MiMo, Mistral Vibe, Ollama Cloud, OpenCode Go, ClinePass, and Command Code.
- **Vendor API balances, relays, and custom HTTP (11)**: DeepSeek, Kimi (Moonshot), StepFun, SiliconFlow, Vercel AI Gateway, ModelScope (Magicubes), AiHubMix, New-API / One-API, Sub2API, OpenAI Billing, and custom HTTP endpoints with `balancePath` expressions.

You can hide providers you are not actively tracking and expand the hidden tray at the bottom of the Quotas view to restore them later. API keys and OAuth bundles are stored in macOS Keychain (`com.odo.app.providerKey`) via an Apple-signed `/usr/bin/security` backend with automatic one-time legacy ACL migration, eliminating repeated Keychain prompts across ad-hoc app updates.

![Odo Add Provider Catalog](docs/screenshots/providers-dark.png)

## Local Token Ledger

Odo scans local JSONL logs on disk with no cloud sync and no telemetry:

- Claude Code logs under `~/.claude/projects` (deduplicated by `message.id`, ignoring `ccxImported: true` entries)
- Codex rollouts under `~/.codex/sessions` (`.jsonl` and `.jsonl.zst` with size-scaled decompression timeouts from 20s to 240s, computing monotonic deltas across `total_token_usage`)
- Antigravity transcripts under `~/.gemini/antigravity/brain` (deduplicated by `step_index`, keeping `input_tokens` separate from `cache_read_tokens`, with read-only SQLite lookup for workspace paths)

Parsed session metadata is cached in a compact binary v5 index protected by a 64-bit FNV-1a checksum. The Usage view breaks down spend across Today, 7D, 30D, and All Time with a 53-week activity heatmap, daily token/cost breakdown, expandable **Thinking-Level / Reasoning-Effort** breakdowns per model, version-preserving pricing (Claude 3.x–6.x, GPT-5.x/6.x, Gemini 2.5–4, Grok), top projects, Cloud-Only vs All (+Local) filtering, and USD or CNY display.

![Odo Usage Dashboard and 53-Week Skyline](docs/screenshots/usage-dark.png)

## Cross-Agent Session Relay

When one subscription nears its limit, hand off an active conversation across Claude Code, Codex, and Antigravity from the Relay tab or a stacked top-right alert card.

![Odo Cross-Agent Session Relay](docs/screenshots/relay-light.png)

Odo writes link metadata to `~/.ccx/pairs.json` under a POSIX `flock` lock (`sync.lock`), maintaining transitive links across agents and pruning borrowed edges when you unlink a pair. Before moving a long conversation, it compares full-import token cost against starting a condensed linked session.

The app bundle includes a native CLI at `Odo.app/Contents/MacOS/odo-cli`:

```bash
odo-cli hook [--antigravity]                       # Pull unsynced partner progress in agent hooks
odo-cli mcp --host <claude|codex|antigravity>      # Run stdio JSON-RPC 2.0 MCP server (5 relay tools)
odo-cli agy <ls|usage|use|add|import|alias|rm>     # Manage Antigravity accounts from the terminal
odo-cli plugins status                             # Inspect active Claude, Codex, and Antigravity hooks
odo-cli update <check|download|install|status>     # Check, verify, or apply signed Odo.app updates
```

## Feedback & Issues

This repository hosts official Odo releases, documentation, and issue tracking. Found a bug or have a feature request? Please open an [issue](https://github.com/pintaste/Odo/issues).

## Acknowledgments

Odo is written from scratch in Swift, with design inspiration, bundled fonts, and file-format compatibility drawn from these projects:

- [agyx](https://github.com/missuo/agyx) for the Antigravity multi-account Keychain slot and `~/.config/agyx/accounts.json` layout
- [ccx](https://github.com/AaronWong1999/ccx) for cross-agent session relay design and `~/.ccx/pairs.json` / `sync.lock` compatibility
- [magpie](https://github.com/yetone/magpie) for `~/.config/magpie/quotas.json` sync, `balancePath` expressions, and provider quota endpoints
- [Clocker](https://github.com/n0shake/clocker) and [Stocker](https://github.com/pintaste/Stocker) for the menu bar and compact ticker layout
- [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) and [LXGW WenKai](https://github.com/lxgw/LxgwWenKai) / [Klee](https://github.com/fontworks-fonts/Klee) (subsetted and renamed to `Odo WenKai` under SIL OFL 1.1; see [`OFL-Licenses.txt`](OFL-Licenses.txt))
