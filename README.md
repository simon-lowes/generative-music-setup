# Generative Music Setup

Documentation for AI-controlled generative music production — enabling Brian Eno-style autonomous composition where you set up rules, walk away, and return when something interesting happens.

## The Goal

> "I want to create some rules and go in the other room whilst Logic generates pieces. I'll either come back later or hear something I like and go to observe or bookmark the piece." — The Eno workflow

This repo documents how to achieve this using Claude + MCP (Model Context Protocol) servers to control DAWs programmatically.

---

## DAW Comparison for AI Control

| DAW | API Quality | MCP Server Available | Recommendation |
|-----|-------------|---------------------|----------------|
| **Bitwig Studio** | ⭐⭐⭐⭐⭐ Excellent | ✅ [WigAI](https://github.com/fabb/WigAI) | **Best choice** — fully documented Java API, active community |
| **Ableton Live** | ⭐⭐⭐⭐ Good | ✅ [ableton-mcp](https://github.com/ahujasid/ableton-mcp), [ableton-copilot-mcp](https://github.com/xiaolaa2/ableton-copilot-mcp) | Solid support via Max for Live |
| **Logic Pro** | ⭐⭐ Poor | ⚠️ Generic only | No real API — use [macos-ui-automation-mcp](https://github.com/mb-dev/macos-ui-automation-mcp) as fallback |

---

## Bitwig Studio (Recommended)

### Why Bitwig?

- **Open Controller Extension API** — Fully documented, Java-based
- **Built-in debugging console** — Makes script development fast
- **Official extensions are open source** — Can adapt existing code
- **Active community** — Lots of resources and examples

### MCP Server: WigAI

**Repository:** https://github.com/fabb/WigAI

**Capabilities:**
- Transport control (play, stop, record, tempo)
- Track management (volume, pan, mute, solo)
- Device parameter manipulation
- Project information retrieval
- Clip triggering

**Setup:**
1. Install the WigAI controller extension in Bitwig
2. Activate it in Bitwig's controller settings
3. MCP server runs at `http://localhost:61169/mcp`
4. Configure Claude Desktop to connect to this endpoint

### Additional Resources

- [Bitwig Controller Extensions (Official)](https://github.com/bitwig/bitwig-extensions)
- [Bitwig Extension Hub](https://github.com/kirkwoodwest/Bitwig-Extension-Hub) — Community resources, API tricks
- [Controller Scripting Tutorial](https://github.com/outterback/bitwig-controller-tutorial) — Getting started with Java API
- [Keith McMillen Scripting Series](https://www.keithmcmillen.com/blog/controller-scripting-in-bitwig-studio-part-1/) — Excellent walkthrough

### OSC Support

Bitwig has good OSC support via:
- [DrivenByMoss](https://www.mossgrabers.de/Software/Bitwig/Bitwig.html) — Comprehensive controller scripts including OSC
- [Open Stage Control for Bitwig](https://github.com/pitrackster/osc-bitwig-host-client)

---

## Ableton Live

### MCP Servers

**ableton-mcp (by ahujasid)**
- Repository: https://github.com/ahujasid/ableton-mcp
- Two-way socket-based communication
- Track manipulation, instrument/effect selection, clip creation, session control

**ableton-copilot-mcp (by xiaolaa2)**
- Repository: https://github.com/xiaolaa2/ableton-copilot-mcp
- More comprehensive — includes Arrangement View, MIDI editing, audio recording
- Built on ableton-js

### How It Works

Ableton exposes control via:
- Max for Live devices
- Remote Scripts (Python)
- The MCP servers bridge these to Claude

---

## Logic Pro

### The Problem

Apple has historically refused to provide a proper external API for Logic Pro. The scripting options are:

- **Scripter** — JavaScript for MIDI processing, but runs *inside* Logic, not external control
- **AppleScript** — Very limited dictionary, mostly UI scripting workarounds
- **OSC** — Only predefined controls, can't add custom ones

### Workaround: macOS UI Automation MCP

**Repository:** https://github.com/mb-dev/macos-ui-automation-mcp

This MCP server uses macOS Accessibility APIs to control *any* native Mac app, including Logic Pro.

**How it works:**
- Queries the Accessibility Tree (same thing VoiceOver uses)
- Translates UI elements to JSON that Claude can parse
- Can click buttons, type text, send key commands

**Capabilities with Logic:**
- Start/stop transport
- Trigger key commands (markers, record, etc.)
- Interact with any visible UI element
- Navigate menus

**Limitations:**
- Slower than native API integration
- Dependent on UI layout (may break with Logic updates)
- Less granular control than Bitwig/Ableton MCP servers

### Logic's Built-in Generative Tools

If you must use Logic, leverage its internal tools:

- **Scripter MIDI Plugin** — JavaScript-based MIDI generation/transformation
  - [Scripter API Overview](https://support.apple.com/guide/logicpro/scripter-api-overview-lgce3905a48c/mac)
  - Can implement probability-based note selection, Markov chains, cellular automata
- **Session Players** — AI-powered backing musicians (newer feature)
- **Live Loops** — For experimental/generative approaches

---

## The Eno Workflow

### Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Claude + MCP   │────▶│   DAW (Bitwig)  │────▶│  Audio Output   │
│   (controls)    │     │  (generates)    │     │   (to ears)     │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
                                                        ▼
                                                   ┌─────────┐
                                                   │   You   │
                                                   │(listens)│
                                                   └─────────┘
                                                        │
                                              "that's interesting"
                                                        │
                                                        ▼
                                               ┌───────────────┐
                                               │ Tell Claude   │
                                               │ to bookmark   │
                                               └───────────────┘
```

### Workflow Steps

1. **Design your generative system** in Bitwig
   - Probability-based MIDI generators
   - Modular patches with randomization
   - Polymetric/polyrhythmic loops

2. **Set up Claude with WigAI MCP**
   - Claude can start/stop, adjust parameters
   - Define rules: "every 5 minutes, slightly adjust tempo" or "if track 3 volume drops below X, raise it"

3. **Let it run**
   - Go make tea, work on something else
   - Listen passively

4. **Intervene when inspired**
   - Tell Claude to drop a marker
   - Adjust parameters
   - Capture the moment

### What Claude Can't Do (Yet)

- **Listen to audio** — Claude has no real-time audio input
- **Make aesthetic judgments** — That's your job
- **Detect "interesting" moments** — Would need a separate audio analysis component

### Future Enhancement: Audio Analysis Bridge

For fully autonomous "detect interesting moments," you'd need:
- A separate process monitoring audio output
- Heuristics for "interesting" (harmonic tension, dynamic change, novel patterns)
- Signal to Claude when triggered

This is possible but out of scope for basic setup.

---

## Installation Checklist

### For Bitwig (Recommended)

- [ ] Install [Bitwig Studio](https://www.bitwig.com/)
- [ ] Clone [WigAI](https://github.com/fabb/WigAI)
- [ ] Install the controller extension in Bitwig
- [ ] Configure Claude Desktop with MCP endpoint `http://localhost:61169/mcp`
- [ ] Test basic commands (play, stop, get project info)

### For Logic Pro (Fallback)

- [ ] Install [macos-ui-automation-mcp](https://github.com/mb-dev/macos-ui-automation-mcp)
- [ ] Grant Accessibility permissions
- [ ] Configure Claude Desktop with the MCP server
- [ ] Test UI automation with Logic open

### For Ableton

- [ ] Install [ableton-mcp](https://github.com/ahujasid/ableton-mcp) or [ableton-copilot-mcp](https://github.com/xiaolaa2/ableton-copilot-mcp)
- [ ] Follow repo-specific setup instructions
- [ ] Configure Claude Desktop

---

## References

### MCP Servers
- [WigAI (Bitwig)](https://github.com/fabb/WigAI)
- [ableton-mcp](https://github.com/ahujasid/ableton-mcp)
- [ableton-copilot-mcp](https://github.com/xiaolaa2/ableton-copilot-mcp)
- [macos-ui-automation-mcp](https://github.com/mb-dev/macos-ui-automation-mcp)

### DAW Documentation
- [Bitwig Controller Extensions](https://github.com/bitwig/bitwig-extensions)
- [Bitwig Extension Hub](https://github.com/kirkwoodwest/Bitwig-Extension-Hub)
- [Logic Pro Scripter API](https://support.apple.com/guide/logicpro/scripter-api-overview-lgce3905a48c/mac)
- [Logic Pro OSC Message Paths](https://support.apple.com/guide/logicpro/osc-message-paths-ctlsf67f4bdc/mac)

### Generative Music Inspiration
- Brian Eno's generative music philosophy
- [Oblique Strategies](https://en.wikipedia.org/wiki/Oblique_Strategies)

---

## License

MIT — use this however you like.
