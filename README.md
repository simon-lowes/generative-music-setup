# Generative Music Setup

Documentation for AI-controlled generative music production — enabling Brian Eno-style autonomous composition where your DAW evolves music continuously while you listen and intervene with Claude + MCP when something interesting happens.

## The Goal

> "I want to create some rules and go in the other room whilst my DAW generates pieces. I'll either come back later or hear something I like and go to observe or bookmark the piece." — The Eno workflow

This repo documents how to combine **in-DAW generative rules** (or an external scheduler/script) with **Claude + MCP (Model Context Protocol)** servers for interactive DAW control — along with the security guardrails required when exposing local DAWs or macOS UI automation to an LLM.

---

## DAW Comparison for AI Control

| DAW | API Quality | MCP Server Available | Recommendation |
|-----|-------------|---------------------|----------------|
| **Ableton Live** | ⭐⭐⭐⭐ Good | ✅ [ableton-mcp](https://github.com/ahujasid/ableton-mcp), [ableton-copilot-mcp](https://github.com/xiaolaa2/ableton-copilot-mcp) | **Best current MCP option** — actively maintained MCP servers via Remote Scripts / Max for Live |
| **Bitwig Studio** | ⭐⭐⭐⭐⭐ Excellent | ⚠️ [WigAI](https://github.com/fabb/WigAI) *(archived / read-only)* | **Best native Java API & in-DAW modulators** — upstream WigAI is archived; audit a community fork or build a custom extension |
| **Logic Pro** | ⭐⭐ Poor | ⚠️ Generic UI only | No real external API — prefer built-in **Scripter**; [macos-ui-automation-mcp](https://github.com/mb-dev/macos-ui-automation-mcp) is a **high-privilege, supervised-only** fallback |

---

## Bitwig Studio

### Why Bitwig?

- **Open Controller Extension API** — Fully documented, Java-based
- **Built-in debugging console** — Makes script development fast
- **Official extensions are open source** — Can adapt existing code
- **Rich native generative tools** — Modulators, The Grid, and probability operators run continuously inside the DAW

### MCP Server: WigAI (Archived)

> [!WARNING]
> **`fabb/WigAI` is archived and read-only on GitHub.**
> As of October 2026, the upstream author abandoned the repository and no longer maintains it. Community forks exist (several are listed in the upstream README), but they are unvetted third-party projects — audit the source code and pin a specific release tag or commit SHA before building or installing any fork.

**Repository (archived):** https://github.com/fabb/WigAI

**Capabilities (upstream WigAI):**
- Transport control (play, stop, tempo)
- Track and device parameter manipulation
- Project information retrieval
- Clip and scene launching

*(Note: upstream `fabb/WigAI` does not expose arranger cue-marker creation; check your chosen fork's tool list before relying on bookmarking/marker commands.)*

**Build & Setup (from source):**
1. Prerequisites: **Bitwig Studio 5.2.7+** and **Java 21 LTS**
2. Clone the archived repo (or an audited, commit-pinned fork) and build the extension:
   ```bash
   ./gradlew build
   ```
3. Copy `build/extensions/WigAI.bwextension` to your Bitwig extensions folder (on macOS: `~/Documents/Bitwig Studio/Extensions/`)
4. Activate WigAI in Bitwig's controller/extension settings
5. Confirm the MCP HTTP endpoint is listening on loopback only (`http://127.0.0.1:61169/mcp`, never `0.0.0.0`)
6. Connect Claude Desktop via a `stdio` bridge such as `mcp-remote` (see [Localhost MCP Security Hardening & Claude Desktop Configuration](#localhost-mcp-security-hardening--claude-desktop-configuration))

### Additional Resources

- [Bitwig Controller Extensions (Official)](https://github.com/bitwig/bitwig-extensions) — Actively maintained official reference for Bitwig Studio 5.x+ Java Controller Extensions
- [Bitwig Extension Hub](https://github.com/kirkwoodwest/Bitwig-Extension-Hub) — Community resources and API tricks
- [Controller Scripting Tutorial](https://github.com/outterback/bitwig-controller-tutorial) — **Legacy (last updated 2017)**; kept as historical reference only — targets older Bitwig APIs rather than current Bitwig Studio 5.x+ Java Controller Extensions
- [Keith McMillen Scripting Series](https://www.keithmcmillen.com/blog/controller-scripting-in-bitwig-studio-part-1/) — Conceptual walkthrough

### OSC Support

Bitwig has strong OSC support via:
- [DrivenByMoss](https://www.mossgrabers.de/Software/Bitwig/Bitwig.html) — Actively maintained controller extension suite including comprehensive OSC support (works with any local OSC client/script bound to `127.0.0.1`)

---

## Ableton Live

### MCP Servers (Actively Maintained)

**ableton-mcp (by ahujasid)**
- Repository: https://github.com/ahujasid/ableton-mcp
- Two-way local TCP socket communication between the Ableton Remote Script and a `stdio` MCP server (`uvx ableton-mcp`)
- Track manipulation, instrument/effect selection, clip creation, session control

**ableton-copilot-mcp (by xiaolaa2)**
- Repository: https://github.com/xiaolaa2/ableton-copilot-mcp
- More comprehensive — includes Arrangement View, MIDI editing, audio recording
- Built on bundled `ableton-js` Remote Script extensions and runs as a `stdio` MCP server (`npx`)

### How It Works

Ableton exposes control via:
- Max for Live devices
- Remote Scripts (Python)
- Local `stdio` MCP servers that bridge Claude Desktop to the local Ableton socket/WebSocket (keep all socket listeners bound to `127.0.0.1` only)

---

## Logic Pro

### The Problem

Apple has historically refused to provide a proper external API for Logic Pro. The scripting options are:

- **Scripter** — JavaScript for MIDI processing, runs *inside* Logic (sandboxed, no external API)
- **AppleScript** — Very limited dictionary, mostly UI scripting workarounds
- **OSC** — Only predefined controls, can't add custom ones

### Workaround: macOS UI Automation MCP

> [!CAUTION]
> **Security Warning — System-Wide macOS Accessibility Risk**
>
> Granting macOS **Accessibility permissions** (`kTCCServiceAccessibility`) to `macos-ui-automation-mcp` **cannot be scoped to Logic Pro alone**. It grants the MCP server — and any LLM calling its tools — **full system-wide GUI reading, clicking, typing, and keystroke injection across every open macOS application**, including browsers, password managers, terminals, and email. Reading arbitrary Accessibility tree text back into Claude's context also creates an **indirect prompt-injection** vector from untrusted window content.
>
> If you choose to use `macos-ui-automation-mcp`, follow these guardrails:
> - **Never run unattended:** Do not leave UI-automation MCP running while away from the keyboard ("in the other room"). A system dialog, notification, or focus-stealing app can redirect synthesized clicks or keystrokes into destructive actions outside Logic Pro.
> - **Keep explicit per-tool approval enabled:** Leave Claude Desktop's per-tool confirmation prompts turned on — never auto-approve UI click, type, or key-command tools.
> - **Audit and pin the exact commit/version:** Review the repository source and pin a specific audited release tag or commit SHA in a local checkout before granting Accessibility privileges.
> - **Isolate DAW automation from sensitive apps:** Close browsers, password managers, terminals, and email during sessions — ideally run Logic Pro UI automation inside a **dedicated, isolated macOS studio user account** with no personal credentials or synced browser profiles.
> - **Prefer sandboxed in-DAW generation:** Whenever possible, use Logic's built-in **Scripter MIDI Plugin** instead of OS-wide UI automation.

**Repository:** https://github.com/mb-dev/macos-ui-automation-mcp

This MCP server uses macOS Accessibility APIs to control *any* native Mac app, including Logic Pro.

**How it works:**
- Queries the Accessibility Tree (same mechanism VoiceOver uses)
- Translates UI elements to JSON that Claude can parse
- Can click buttons, type text, and send key commands

**Capabilities with Logic:**
- Start/stop transport
- Trigger key commands (markers, record, etc.)
- Interact with any visible UI element
- Navigate menus

**Limitations:**
- Slower than native API integration
- Dependent on UI layout (may break with Logic updates)
- Less granular control than Bitwig/Ableton MCP servers
- Requires supervised operation due to OS-wide Accessibility privileges

### Logic's Built-in Generative Tools (Safer Alternative)

If you use Logic Pro, lean on its sandboxed internal tools for autonomous generation:

- **Scripter MIDI Plugin** — JavaScript-based MIDI generation/transformation
  - [Scripter API Overview](https://support.apple.com/guide/logicpro/scripter-api-overview-lgce3905a48c/mac)
  - Can implement probability-based note selection, Markov chains, and cellular automata without external OS privileges
- **Session Players** — AI-powered backing musicians
- **Live Loops** — For experimental/generative approaches

---

## Localhost MCP Security Hardening & Claude Desktop Configuration

Local DAW MCP servers and bridges (such as WigAI's HTTP endpoint on port `61169` or Ableton's local socket/WebSocket bridges) are typically **unauthenticated**. Treat them with the following precautions:

### 1. Bind Strictly to Loopback (`127.0.0.1`)

- Always configure local MCP HTTP servers and DAW bridges to bind explicitly to **`127.0.0.1`** — **never `0.0.0.0`** (which exposes unauthenticated DAW control to your entire local network).
- Verify the active bind address before starting a session (example for WigAI port `61169`):
  ```bash
  lsof -nP -iTCP:61169 -sTCP:LISTEN
  ```
  Confirm the output shows `127.0.0.1:61169` (or `[::1]:61169`), **not** `*:61169`.

### 2. Browser DNS-Rebinding & `Origin` Validation Risks

- Even when bound strictly to `127.0.0.1`, an unauthenticated localhost HTTP MCP endpoint (e.g., `http://127.0.0.1:61169/mcp`) that does **not** enforce strict `Origin` and `Host` header validation can be targeted by a malicious web page open in your browser (via cross-origin requests or DNS rebinding), or by any other local process running under your user account.
- Unauthorized DAW commands are not just a project-integrity issue — sudden gain spikes, feedback loops, or extreme synth parameters pose a **studio monitor and hearing safety risk**.
- **Mitigations:**
  - Verify whether your HTTP MCP server validates `Origin` and `Host` headers; if it does not, avoid browsing untrusted sites while the endpoint is listening.
  - Disable or stop the DAW MCP extension/bridge whenever you are not actively using it.
  - Place a **brickwall limiter** on your master bus before letting an AI or randomizer modify synth/effect parameters.

### 3. Runnable `claude_desktop_config.json` Examples

Claude Desktop's local `mcpServers` config (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS) launches **`stdio` commands** — it cannot take a bare `http://...` URL directly inside `mcpServers`. For local HTTP MCP endpoints such as WigAI (`http://127.0.0.1:61169/mcp`), bridge HTTP to stdio using [`mcp-remote`](https://github.com/punkpeye/mcp-remote).

Pick only the entry for the DAW you use (do not enable servers you are not actively running):

#### Ableton Live (`ableton-mcp` over `stdio`)

```json
{
  "mcpServers": {
    "ableton-mcp": {
      "command": "uvx",
      "args": [
        "ableton-mcp"
      ]
    }
  }
}
```

#### Ableton Live (`ableton-copilot-mcp` over `stdio`)

```json
{
  "mcpServers": {
    "ableton-copilot-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@xiaolaa2/ableton-copilot-mcp@<pinned-version>"
      ]
    }
  }
}
```

#### Bitwig Studio / Local HTTP MCP Endpoint (`mcp-remote` bridge to `127.0.0.1`)

```json
{
  "mcpServers": {
    "bitwig-wigai": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote@<pinned-version>",
        "http://127.0.0.1:61169/mcp"
      ]
    }
  }
}
```

#### Logic Pro Fallback (`macos-ui-automation-mcp` from a pinned local checkout, supervised only)

```json
{
  "mcpServers": {
    "macos-ui-automation": {
      "command": "uv",
      "args": [
        "--directory",
        "/absolute/path/to/pinned/macos-ui-automation-mcp",
        "run",
        "macos-ui-automation-mcp"
      ]
    }
  }
}
```

> [!TIP]
> **Pin versions before running:** Replace `<pinned-version>` with a specific reviewed package version (e.g., `ableton-mcp==<version>` for `uvx`, `@xiaolaa2/ableton-copilot-mcp@<version>` or `mcp-remote@<version>` for `npx`) and check out a specific reviewed commit SHA (`git checkout <commit-sha>`) for local source repos like `macos-ui-automation-mcp`. Keep Claude Desktop's explicit per-tool approval enabled.

---

## The Eno Workflow

### Important Architecture Note: Claude Desktop Is Turn-Based

> [!IMPORTANT]
> **Claude Desktop cannot autonomously wake up on a timer.**
> Claude Desktop is a **turn-based** conversational client: it executes MCP tool calls only when you send a prompt, and stops as soon as its turn completes. Prompting Claude Desktop with *"every 5 minutes, slightly adjust tempo"* or *"continuously watch track 3 volume and raise it if it drops"* will execute once and stop — and attempting to fake a polling loop inside a single turn quickly hits tool-call limits, timeouts, and unnecessary token spend.

To achieve true timed or continuous generative loops cleanly, split responsibilities across two layers:

1. **Continuous / Timed Evolution (Runs Autonomously):**
   - **Inside the DAW (simplest & safest):** Use Bitwig Modulators / The Grid, Ableton Max for Live / LFOs, or Logic's Scripter MIDI Plugin to drive ongoing probability, drift, and timed parameter changes without needing an LLM in the loop.
   - **External Scheduler / Daemon or Local Script (for timed external triggers):** Run a lightweight local script (e.g., Python or Node sending OSC via `DrivenByMoss` or virtual MIDI over `127.0.0.1`), or an OS scheduler (`launchd` / `cron`) / small daemon that triggers periodic parameter mutations or invokes an API-backed prompt on a fixed interval with explicit rate and budget limits.
2. **Interactive AI Direction (Turn-Based via Claude Desktop + MCP):**
   - Use Claude Desktop on demand to set up initial scenes/patches, apply creative mutations when you ask, inspect project state, or capture/adjust what you hear when you intervene.

### Architecture

```
┌─────────────────────────────┐     ┌─────────────────────────────┐     ┌───────────────┐
│  Continuous Rules           │────▶│  DAW (Ableton / Bitwig /    │────▶│  Audio Output │
│  (In-DAW Modulators OR      │     │  Logic) + Master Limiter    │     │   (to ears)   │
│   External Scheduler/OSC)   │     └─────────────────────────────┘     └───────────────┘
└─────────────────────────────┘                    ▲                            │
                                                   │                            ▼
                                         On-demand MCP calls               ┌─────────┐
                                                   │                       │   You   │
                                         ┌─────────┴─────────┐             │(listens)│
                                         │  Claude Desktop   │◀────────────┴─────────┘
                                         │   (turn-based)    │   "that's interesting —
                                         └───────────────────┘    mutate / save state"
```

### Workflow Steps

1. **Design your continuous generative system** inside the DAW (and add a **master-bus brickwall limiter**)
   - Probability-based MIDI generators
   - Modular patches with slow modulation and randomization
   - Polymetric/polyrhythmic loops
   - *(Optional)* Add an external local scheduler/daemon or OSC/MIDI script if you want timed macro changes (e.g., nudging tempo or switching scenes every 5 minutes)

2. **Connect Claude Desktop + MCP for interactive setup & mutations**
   - Use Claude to scaffold tracks, configure parameters, generate MIDI patterns, or explore variations before you step back

3. **Let the DAW (and optional scheduler/script) run**
   - Go make tea, work on something else, and listen passively
   - *(Do **not** leave `macos-ui-automation-mcp` running unattended)*

4. **Intervene when inspired**
   - Return to Claude Desktop to tweak parameters, trigger a new scene, or save/capture the moment *(note: whether Claude can drop an arranger cue marker depends on whether your chosen MCP server exposes a marker tool)*

### What Claude Can't Do (Yet)

- **Run autonomously on a timer in Claude Desktop** — Claude Desktop is turn-based and requires an external scheduler/daemon or in-DAW automation for periodic loops
- **Listen to audio** — Claude has no real-time audio input
- **Make aesthetic judgments** — That's your job
- **Detect "interesting" moments** — Would need a separate audio analysis component

### Future Enhancement: Audio Analysis Bridge

For fully autonomous "detect interesting moments," you'd need:
- A separate local process monitoring audio output
- Heuristics for "interesting" (harmonic tension, dynamic change, novel patterns)
- A local daemon/webhook triggering an API call (with strict rate limits) when a threshold is met

This is possible but out of scope for a basic setup.

---

## Installation Checklist

### For Ableton Live (Recommended — Actively Maintained MCP Servers)

- [ ] Install [ableton-mcp](https://github.com/ahujasid/ableton-mcp) or [ableton-copilot-mcp](https://github.com/xiaolaa2/ableton-copilot-mcp) (pin to a specific reviewed version)
- [ ] Install and enable the corresponding Ableton Remote Script
- [ ] Confirm the local socket/WebSocket bridge listens on `127.0.0.1` only
- [ ] Add the `stdio` server entry to `claude_desktop_config.json`
- [ ] Add a brickwall limiter on your master bus and test basic commands

### For Bitwig Studio (Excellent Java API; `fabb/WigAI` Archived)

- [ ] Install [Bitwig Studio](https://www.bitwig.com/) (5.2.7+) and Java 21 LTS
- [ ] Review archived [WigAI](https://github.com/fabb/WigAI) or audit & commit-pin a community fork (or use [DrivenByMoss](https://www.mossgrabers.de/Software/Bitwig/Bitwig.html) OSC + a local script)
- [ ] Build (`./gradlew build`) and copy `WigAI.bwextension` into your Bitwig Extensions folder
- [ ] Verify the HTTP MCP endpoint binds only to `127.0.0.1:61169` (`lsof -nP -iTCP:61169 -sTCP:LISTEN`)
- [ ] Configure `claude_desktop_config.json` with a version-pinned `mcp-remote` bridge to `http://127.0.0.1:61169/mcp`
- [ ] Add a brickwall limiter on your master bus and test basic commands (play, stop, get project info)

### For Logic Pro (High-Privilege Fallback — Supervised Only)

- [ ] Prefer Logic's built-in **Scripter MIDI Plugin** for unattended generative loops
- [ ] If using [macos-ui-automation-mcp](https://github.com/mb-dev/macos-ui-automation-mcp), audit the source and pin an exact commit SHA in a local checkout
- [ ] Use a dedicated, isolated macOS studio user account (keep browsers, password managers, terminals, and email closed)
- [ ] Grant macOS Accessibility permissions only inside that isolated environment
- [ ] Configure `claude_desktop_config.json` pointing to the pinned local checkout, keep per-tool approval enabled, and **never run unattended**

---

## References

### MCP Servers & Bridges
- [ableton-mcp](https://github.com/ahujasid/ableton-mcp) — Active Ableton Live MCP server
- [ableton-copilot-mcp](https://github.com/xiaolaa2/ableton-copilot-mcp) — Active Ableton Live MCP server (built on `ableton-js`)
- [WigAI (Bitwig)](https://github.com/fabb/WigAI) — *(Archived / read-only as of Oct 2026)*
- [macos-ui-automation-mcp](https://github.com/mb-dev/macos-ui-automation-mcp) — macOS Accessibility UI automation *(high-privilege, supervised use only)*
- [mcp-remote](https://github.com/punkpeye/mcp-remote) — Local `stdio` bridge for HTTP MCP endpoints

### DAW Documentation
- [Bitwig Controller Extensions](https://github.com/bitwig/bitwig-extensions) — Official Bitwig Java extensions
- [Bitwig Extension Hub](https://github.com/kirkwoodwest/Bitwig-Extension-Hub)
- [Bitwig Controller Scripting Tutorial (Legacy, 2017)](https://github.com/outterback/bitwig-controller-tutorial)
- [Logic Pro Scripter API](https://support.apple.com/guide/logicpro/scripter-api-overview-lgce3905a48c/mac)
- [Logic Pro OSC Message Paths](https://support.apple.com/guide/logicpro/osc-message-paths-ctlsf67f4bdc/mac)

### Generative Music Inspiration
- Brian Eno's generative music philosophy
- [Oblique Strategies](https://en.wikipedia.org/wiki/Oblique_Strategies)

---

## License

MIT — use this however you like.
