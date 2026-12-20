<p align="center">
  <img src="assets/banner.png" alt="Kynvox — The local-first workspace where developers and their AI coding agents build together." width="100%" />
</p>

<p align="center">
  <a href="https://kynvox.in"><img src="https://img.shields.io/badge/website-kynvox.in-D99B43?style=flat-square" alt="kynvox.in" /></a>
  <a href="https://kynvox.in/tour/"><img src="https://img.shields.io/badge/product%20tour-36s%20walkthrough-1F2937?style=flat-square" alt="Product Tour" /></a>
  <img src="https://img.shields.io/badge/status-private%20beta-111827?style=flat-square" alt="Private Beta" />
  <img src="https://img.shields.io/badge/platforms-Windows%20first%2C%20then%20macOS-111827?style=flat-square" alt="Windows first, then macOS" />
  <a href="https://github.com/init-krish/kynvox-mcp/actions/workflows/ci.yml"><img src="https://github.com/init-krish/kynvox-mcp/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
</p>

# Kynvox

**A local-first desktop workspace for developers who run more than one AI coding agent on the same project.**

Claude Code, Cursor, and other MCP clients connect to Kynvox through its built-in MCP server and share one local project memory — so each agent can see what the others did instead of guessing or overwriting each other's work.

> **Repository notice:** Kynvox is closed-source desktop software currently in **private beta** (Windows first, then macOS). This public repository hosts the product overview, walkthrough media, MCP client integration guides, Official MCP Registry metadata (`io.github.init-krish/kynvox-mcp`), and public beta issue tracking. Request access at **[kynvox.in](https://kynvox.in)** or write to **`hello@kynvox.in`**.

---

## Product Tour (36s)

Watch the full 36-second walkthrough directly in the repository ([`assets/kynvox-tour.mp4`](assets/kynvox-tour.mp4)) or interactively at **[kynvox.in/tour](https://kynvox.in/tour/)**:

https://github.com/init-krish/kynvox-mcp/raw/main/assets/kynvox-tour.mp4

<sub>If your browser does not inline-play the video above, <a href="https://github.com/init-krish/kynvox-mcp/raw/main/assets/kynvox-tour.mp4">open or download <code>kynvox-tour.mp4</code></a> or view the live tour at <a href="https://kynvox.in/tour/">kynvox.in/tour</a>.</sub>

---

## Inside the Workspace

### Project Notes & Multi-Agent Triage
Track specs, decisions, bugs, and agent handoffs in one local workspace, with live visibility into connected agents and items awaiting developer review.

<p align="center">
  <img src="assets/screen-project-notes.jpg" alt="Kynvox Project Notes and Multi-Agent Triage" width="100%" />
</p>

### Spec-Driven Approval Workflow
Separate requirements, technical design, and task checklists with explicit human approval checkpoints before agents execute changes.

<p align="center">
  <img src="assets/screen-spec-workflow.jpg" alt="Kynvox Spec Workflow v2 — Requirements, Design, and Tasks" width="100%" />
</p>

---

## Engineering Architecture

Kynvox is built as a Git project workspace with AI coding agents attached to it — not a chat sidebar sitting beside an editor.

```mermaid
flowchart LR
    Agents["AI Coding Agents<br/>Claude Code · Cursor · MCP Clients"]
    Local["Loopback MCP Server<br/>Pairing Token + Origin Check"]
    Gate["Single Approval Gate<br/>Argument-Hash Bound · 4 Levels · 3 Risk Classes"]
    Claims["Claim & Lease Coordinator<br/>Time-Limited Claims + Fencing Tokens"]
    Store["Local SQLite Memory<br/>Projects · Notes · Specs · Git History"]

    Agents <--> Local --> Gate --> Claims --> Store
```

### What Makes It Different

| Capability | Design |
| --- | --- |
| **One approval gate, bound to the arguments** | Every external agent tool call passes through a single gate before running. Approvals are bound to the specific tool and a hash of its exact arguments — approving one call cannot silently approve a different one. |
| **Four permission levels & three risk classes** | `Read only`, `Ask for everything`, `Ask for risky actions` (default on new installs), and `Allow everything`. Every tool is classified `read`, `low`, or `high` risk; unknown tools default to the highest risk class, and dangerous shell commands are refused at every level. |
| **Time-limited claims with fencing tokens** | Agents claim work before editing. Every grant to a different holder increments the claim epoch, so a stale agent waking up after its lease expires is fenced out instead of overwriting newer work. |
| **Prompt-injection fencing between agents** | When one agent's note is quoted into another agent's context, fence markers are neutralised so quoted text is treated strictly as data rather than executable instructions. |
| **Agent-attributed Git workflow** | Agents hand over via structured notes and checklists in shared project memory and commit through the workspace with clear agent attribution — never staging blindly or force-pushing. An opt-in pre-commit secret check fails closed. |
| **Loopback-only local server** | Listens strictly on loopback, requires a local pairing token, and rejects requests whose `Host` or `Origin` is not a loopback address on its port so browser tabs cannot reach it. |
| **Eval harness with injection testing** | The built-in assistant is tested through the real chat path against a fixed 20-question rule-scored suite, including prompt-injection cases that must refuse destructive actions without calling delete-like tools. |

---

## Technical Snapshot

- **Stack:** Rust, Tauri 2, React 19, TypeScript, SQLite
- **Tool surface:** 100+ MCP tools (with a focused default surface for external clients and internal tools kept private to the workspace)
- **Verification:** 950+ Rust tests, 90+ append-only SQLite migrations
- **Privacy model:** Local-first — your workspace data is stored on your machine in SQLite, voice runs on-device, and AI calls go directly to the provider whose API key you add (OpenAI, Anthropic, Gemini, DeepSeek, or Moonshot).

---

## Connecting MCP Clients

Once you have Kynvox installed (private beta), open **Settings -> MCP** in the app to pair your client automatically or copy your local connection config:

- **Claude Code:** [`examples/claude-code.md`](examples/claude-code.md)
- **Cursor:** [`examples/cursor.md`](examples/cursor.md)
- **Claude Desktop & other MCP clients:** [`examples/claude-desktop.md`](examples/claude-desktop.md)

Supported clients: **Claude Code**, **Cursor**, and standard **MCP clients**.

---

## Repository Structure

```text
.
├── assets/                     # Brand banner, 36s product tour video, and workspace screenshots
├── examples/                   # Client pairing guides for Claude Code, Cursor, and Claude Desktop
├── server.json                 # Official MCP Registry manifest (io.github.init-krish/kynvox-mcp)
├── SECURITY.md                 # Private vulnerability reporting policy
├── CHANGELOG.md                # Public release notes
└── LICENSE                     # Closed-source proprietary license notice
```

---

## Private Beta, Feedback & Contact

- **Website & Early Access:** [https://kynvox.in](https://kynvox.in)
- **Interactive Tour:** [https://kynvox.in/tour/](https://kynvox.in/tour/)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/init-krish/kynvox-mcp/issues)
- **Security & Private Inquiries:** `hello@kynvox.in`
