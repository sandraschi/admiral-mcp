# Apple Developer onboarding (Admiral Pager)

**Date:** 2026-12-06  
**Audience:** Sandra -- first-time or lapsed Apple Developer, Mac(s) available, Goliath runs `admiral-mcp`.  
**Goal:** Renew membership, install Xcode, create APNs credentials, scaffold `admiral-pager` with **Xcode 27 Coding Intelligence / agents** (not the archived Cursor mega-prompt).

Fleet context: [IOS_APP_PLANS.md](https://github.com/sandraschi/mcp-central-docs/blob/main/projects/IOS_APP_PLANS.md) in `mcp-central-docs`.

---

## What you are building

| Piece | Where | Status in fleet |
|-------|--------|-----------------|
| MCP server + APNs relay | `admiral-mcp` on Goliath (this repo) | Built |
| iOS client | `sandraschi/admiral-pager` on a Mac | Not started (blocked on Apple Dev + app repo) |

The phone app is a **SwiftUI peripheral**: APNs, actionable Approve/Deny, Live Activities, HTTP relay callbacks to Goliath over **Tailscale**.

---

## ASAP checklist (do in this order)

### 1. Apple Developer Program membership (blocks everything)

1. Open [Apple Developer Account](https://developer.apple.com/account).
2. Sign in with the Apple ID you will use for signing (use one ID consistently).
3. **Membership** → renew or enroll in the **Apple Developer Program** ($99/year).
   - Renewal: often active within minutes to a few hours.
   - New enrollment: can take 24-48 hours; start immediately.
4. Confirm **Team ID** is visible under Membership details (10-character string). You need it for APNs and `.env` on Windows.

Until membership is active you cannot create distribution signing assets or APNs auth keys tied to the team.

### 2. Mac baseline

On the Mac you will use for iOS work:

1. **macOS:** latest stable macOS your hardware supports (Sequoia or newer recommended).
2. **Disk:** 60+ GB free for Xcode + simulators.
3. **Tailscale:** [macOS install](https://tailscale.com/download/mac) -- same tailnet as Goliath and your iPhone.
4. **Git:** Xcode Command Line Tools (`xcode-select --install` if `git` is missing).

Pick a stable machine name in fleet docs (suggested counterpart to Goliath: **David** -- ratify when you like).

### 3. Install Xcode 27 (stable, not beta-first)

1. Install **Xcode 27** from the Mac **App Store**, or [Apple Developer downloads](https://developer.apple.com/download/) if you prefer a .xip.
2. Open Xcode once; accept the license; let **additional components** install.
3. Verify in Terminal:

```bash
xcodebuild -version
xcrun simctl list devices available
```

Optional: [xcodes](https://github.com/XcodesOrg/Xcodes) if you manage multiple Xcode versions. Prefer **stable** Xcode 27 for day-one work; betas only if you hit a specific SDK gap.

### 4. Turn on Coding Intelligence (Xcode agents)

Apple's current workflow (WWDC 2025-2026): build and iterate **inside Xcode** with agents, plans, and simulator tools.

1. **Xcode → Settings → Intelligence** (or Coding Intelligence): enable the coding assistant.
2. Connect a model:
   - Built-in ChatGPT (no account needed for limited use), or
   - API key for another provider, or
   - Local model on Apple Silicon if configured.
3. Learn the safety rails:
   - Use **plan-first** flow: ask for a plan, review the Markdown artifact, **approve** before wide edits.
   - Use modification history to revert agent changes.
   - Enable **filesystem guardrails** for agents if offered (recommended).

References (external):

- [What's new in Xcode 26 (WWDC25)](https://developer.apple.com/videos/play/wwdc2025/247/)
- [Xcode, agents, and you (WWDC26)](https://developer.apple.com/videos/play/wwdc2026/259/)
- [Xcode 27 Release Notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)

**Deprecated for this project:** pasting the 700-line Cursor prompt from [docs/archive/zero-to-app-cursor-2026-07.md](archive/zero-to-app-cursor-2026-07.md). Keep it for reference only.

### 5. Developer portal: App ID + APNs auth key

In [Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources):

1. **Identifiers → App IDs → +**
   - Description: `Admiral Pager`
   - Bundle ID (explicit): `ai.fleet.admiral-pager`
   - Capabilities: **Push Notifications** (enable Live Activities via Xcode targets when you add Widget extension).
2. **Keys → +**
   - Name: e.g. `Admiral APNs`
   - Enable **Apple Push Notifications service (APNs)**
   - Download the `.p8` file **once**; store outside git (e.g. Mac Keychain vault folder + backup on Goliath secrets path).
   - Note **Key ID** (10 chars).

Copy to Goliath `admiral-mcp/.env` (see `.env.example`):

- `ADMIRAL_APNS_KEY_PATH` -- path to `.p8` on Windows
- `ADMIRAL_APNS_KEY_ID`
- `ADMIRAL_APNS_TEAM_ID` -- your Team ID
- `ADMIRAL_APNS_TOPIC=ai.fleet.admiral-pager`
- `ADMIRAL_APNS_SANDBOX=1` until production hardening

### 6. Create the iOS repo on the Mac

```bash
mkdir -p ~/Dev/admiral-pager
cd ~/Dev/admiral-pager
git init
```

If `sandraschi/admiral-pager` does not exist on GitHub yet, create the empty repo and push after the first Xcode project lands.

### 7. Scaffold with Xcode agent (recommended path)

1. **File → New → Project → iOS → App**
   - Product Name: `Admiral Pager`
   - Organization Identifier: `ai.fleet`
   - Bundle ID: `ai.fleet.admiral-pager`
   - Interface: SwiftUI, Language: Swift
   - Team: your paid team (not Personal Team only, for real APNs on device)
2. Open **Coding Assistant** (editor area). Attach project context.
3. Paste the full contents of [ADMIRAL_PAGER_XCODE_AGENT_BRIEF.md](ADMIRAL_PAGER_XCODE_AGENT_BRIEF.md).
4. Ask for a **plan** first (`/plan` or equivalent UI). Review targets:
   - Main app (APNs registration, notification categories, relay client)
   - Notification Service extension (mutable content if needed)
   - Widget extension for Live Activities
5. After plan approval, let the agent implement. Use **simulator tools** to build, run, and screenshot UI.
6. Technical contracts (payloads, relay paths, entitlements): [IOS_ADMIRAL_PAGER.md](IOS_ADMIRAL_PAGER.md).

Cursor on Mac remains optional for editing Swift files; **Xcode is the source of truth** for signing, capabilities, archives, and agent loops.

### 8. Wire Goliath and Tailscale

On Goliath:

```powershell
cd D:\Dev\repos\admiral-mcp
Copy-Item .env.example .env
# Edit .env: relay token, APNs vars, later device token
.\start.ps1
```

1. Set `ADMIRAL_HOST` to Goliath's **Tailscale IP** when the phone must reach relay (not only `127.0.0.1`).
2. Set `ADMIRAL_RELAY_TOKEN` to a strong random string; mirror in the iOS app via **Keychain** / xcconfig (never ship `admin` in release builds).
3. Run app on a **physical iPhone** for real APNs; copy console device token to `ADMIRAL_APNS_DEVICE_TOKEN`.

### 9. First end-to-end proof

1. Goliath: `just serve` or `.\start.ps1`
2. Mac/iPhone: Tailscale connected
3. MCP client calls `request_approval` (or use dashboard diagnostics)
4. Phone shows notification → Approve → agent unblocks

Simulator: relay can be tested with `curl` to `/relay/approve`; real pushes need a device or `simctl push` fixtures (see IOS doc).

### 10. Distribution (when MVP works)

EU alt ship: `mcp-central-docs/projects/apple/ALT_DISTRIBUTION_EU.md` (notarization + Connect + PAL). Admiral `source.json` example: [IOS_ADMIRAL_PAGER.md](IOS_ADMIRAL_PAGER.md). Prefer **TestFlight internal** or device install for first E2E before PAL.

---

## If membership is expired right now

| Symptom | Action |
|---------|--------|
| "Unable to find a team" in Xcode | Renew at developer.apple.com → Membership |
| Cannot create APNs key | Same; Personal Team cannot do production APNs |
| "No profiles for ai.fleet.admiral-pager" | Create App ID in portal, then Xcode → Signing → Team |

Do **steps 1 and 5** in parallel with Xcode install so you lose no wall-clock time.

---

## Related docs (this repo)

| Doc | Purpose |
|-----|---------|
| [IOS_ADMIRAL_PAGER.md](IOS_ADMIRAL_PAGER.md) | Relay contract, APNs payloads, AltStore, troubleshooting |
| [ADMIRAL_PAGER_XCODE_AGENT_BRIEF.md](ADMIRAL_PAGER_XCODE_AGENT_BRIEF.md) | Paste into Xcode agent after creating empty project |
| [archive/zero-to-app-cursor-2026-07.md](archive/zero-to-app-cursor-2026-07.md) | Archived Cursor-only workflow |