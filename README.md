# admiral-mcp

Agent-harness-to-iPhone pager bridge. Lets AI agent harnesses (OpenCode, Claude Code, Cursor) page your iPhone for approval and stream job progress via Live Activities.

## What it does

When an AI agent needs human approval (e.g., "deploy to production?"), it calls `request_approval`. The server pushes an actionable notification to your iPhone with Approve/Deny buttons. The agent blocks until you respond. Job progress is streamed via Live Activity updates.

## Two-Repo Architecture

This project has two codebases on two machines:

| Machine | Repo | Role |
|---------|------|------|
| **Windows (Goliath)** | `sandraschi/admiral-mcp` | FastMCP server, APNs relay, dashboard (this repo) |
| **Mac** | `sandraschi/admiral-pager` | SwiftUI iOS app, APNs receiver, AltStore PAL dist |

The server runs on Windows. The iOS app is built on Mac. They talk over Tailscale.

## Quick Start (Windows — this repo)

```powershell
# Install
uv sync

# Start full stack (backend + dashboard)
.\start.ps1
```

Server on `http://127.0.0.1:11089`, dashboard on `http://127.0.0.1:11090`:
- MCP transport: `/mcp`
- Relay REST: `/relay/*`
- Health API: `/api/v1/health`

## Tools

| Tool | Description |
|------|-------------|
| `register_run` | Announce a new agent job |
| `update_progress` | Advance phase, push Live Activity update |
| `request_approval` | Request human approval (blocks until response) |
| `resolve_approval` | Resolve pending approval (phone callback) |
| `get_diff` | Serve diff content to iOS app |

## Relay Endpoints

All require `Authorization: Bearer <token>` header.

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/relay/approve` | Approve a pending request |
| POST | `/relay/deny` | Deny a pending request |
| GET | `/relay/diff/{ref}` | Fetch diff content |

## Configuration

Copy `.env.example` to `.env` and fill in values. See `llms-full.txt` for the complete reference.

APNs is optional — the server works without it (no pushes sent, tools still function).

## Security

- Binds to localhost only by default. Use Tailscale IP for phone access.
- Bearer token auth on all relay endpoints
- .p8 APNs key lives outside the repo (env var path)
- Approval IDs are single-use (replay protected)

## Fleet Info

- Port: 11089/11090 (10700-11500 fleet band)
- FastMCP 3.4+ with Starlette relay
- SQLite persistence
- React + Vite + TailwindCSS dashboard
- uv + ruff + justfile
- MCPB packaging ready

---

## iOS client (Admiral Pager -- Mac, separate repo)

Goliath side is **done enough to integrate**; the iOS app is **not started** until Apple Developer membership and `admiral-pager` exist on a Mac.

| Doc | Use when |
|-----|----------|
| [docs/APPLE_DEV_GETTING_STARTED.md](docs/APPLE_DEV_GETTING_STARTED.md) | **Start here** -- renew/enroll Apple Developer, install Xcode 27, APNs `.p8`, Tailscale, first E2E |
| [docs/ADMIRAL_PAGER_XCODE_AGENT_BRIEF.md](docs/ADMIRAL_PAGER_XCODE_AGENT_BRIEF.md) | Paste into **Xcode 27 Coding Assistant** after creating the empty app project |
| [docs/IOS_ADMIRAL_PAGER.md](docs/IOS_ADMIRAL_PAGER.md) | Relay contract, payloads, AltStore PAL, troubleshooting |
| [docs/archive/zero-to-app-cursor-2026-07.md](docs/archive/zero-to-app-cursor-2026-07.md) | **Archived** -- old "paste into Cursor on Mac" mega-prompt (do not use by default) |

### Build path (current)

1. **Xcode 27** (stable) for signing, capabilities, archives, and **coding agents** (plan → review → apply).
2. **Optional:** Cursor/Zed on Mac for manual edits; not the canonical scaffold path.
3. **SwiftUI** app + WidgetKit Live Activity + push notification categories -- spec in the agent brief.

Fleet index status: *Server built -- iOS side pending.* Fleet Apple gate: `mcp-central-docs/standards/DEVELOP_ON_APPLE.md`. Companion apps plan: `mcp-central-docs/projects/IOS_APP_PLANS.md`.