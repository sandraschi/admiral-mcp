# Admiral Pager -- Xcode agent brief

Paste this entire document into **Xcode 27 Coding Assistant** after you create an empty iOS App project (`ai.fleet.admiral-pager`). Request a **plan** first; approve it before multi-file edits.

Server contract lives in `admiral-mcp` on Windows (Goliath): MCP tools + relay REST + APNs. The phone never implements MCP; it only speaks HTTP + APNs.

---

## Product

**Admiral Pager** -- fleet companion app that:

1. Registers for APNs and prints/logs the device token for the operator to copy into Goliath `.env`.
2. Receives push notifications for pending agent approvals (actionable **Approve** / **Deny** / **Show Diff**).
3. On action, calls Goliath relay REST with bearer auth (Approve/Deny).
4. Fetches diff text from `GET /relay/diff/{ref}` when user asks to see changes.
5. Shows **Live Activities** (WidgetKit) for long-running agent job phases pushed from the server.

Transport to Goliath: **Tailscale HTTP** only (base URL configurable in app settings, stored in Keychain with token).

---

## Xcode project requirements

| Setting | Value |
|---------|--------|
| Product Name | Admiral Pager |
| Organization Identifier | ai.fleet |
| Bundle Identifier | ai.fleet.admiral-pager |
| Interface | SwiftUI |
| Language | Swift 6 |
| Deployment target | Current SDK default from Xcode 27 (do not guess an old iOS floor; use what the SDK recommends) |

### Targets to add

1. **Main app** -- SwiftUI lifecycle, `UIApplicationDelegateAdaptor` for push registration.
2. **Notification Service extension** -- only if needed for mutable notification content; keep minimal.
3. **Widget Extension** -- Live Activity + Dynamic Island layout for run progress.

### Capabilities (Signing & Capabilities)

Main app:

- Push Notifications
- Background Modes: Remote notifications

Widget extension:

- Supports Live Activities (Info.plist)

Entitlements `aps-environment`: `development` until production checklist; match Goliath `ADMIRAL_APNS_SANDBOX`.

---

## Relay API (Goliath)

Base URL: user-configurable (default placeholder like `http://100.x.x.x:11089` -- Tailscale IP of Windows host).

All relay calls:

```
Authorization: Bearer <relay_token>
```

| Method | Path | Body | Purpose |
|--------|------|------|---------|
| POST | `/relay/approve` | `{"approval_id":"..."}` | Approve pending request |
| POST | `/relay/deny` | `{"approval_id":"..."}` | Deny pending request |
| GET | `/relay/diff/{diff_ref}` | -- | Plain-text diff |

Implement `RelayClient` as an actor or async service; store **token in Keychain**, not Swift source literals. Never commit production tokens.

Optional diagnostics (no auth on some fleet builds -- confirm against server): `GET /api/v1/diagnostics` for pending approval IDs during dev.

---

## Notification category

Register category identifier: **`FLEET_APPROVAL`**

Actions:

- `APPROVE_ACTION` -- foreground, authentication required
- `DENY_ACTION` -- foreground, authentication required
- `SHOW_DIFF_ACTION` -- foreground

Push `userInfo` keys from server:

- `approval_id` (string)
- `run_id` (string)
- `diff_ref` (string, optional)

On action, call relay and show errors in UI if Tailscale/host unreachable.

---

## APNs payload shapes (server → app)

**Actionable alert** (`request_approval`):

```json
{
  "aps": {
    "alert": {
      "title": "Approval Needed",
      "subtitle": "Run: deploy-v2",
      "body": "Deploy to production?"
    },
    "category": "FLEET_APPROVAL",
    "mutable-content": 1,
    "badge": 1
  },
  "approval_id": "uuid",
  "run_id": "deploy-v2",
  "diff_ref": "deploy-v2"
}
```

**Live Activity update** (`update_progress`):

```json
{
  "aps": {
    "timestamp": 1750780000,
    "event": "update",
    "content-state": {
      "run_id": "deploy-v2",
      "phase": 2,
      "phase_name": "build",
      "status": "running",
      "cost": "$0.14",
      "total_phases": 4
    }
  }
}
```

Live Activity attributes must align with `content-state` keys so server pushes render without custom server changes.

---

## Suggested module layout

```
Admiral Pager/
  App/AdmiralPagerApp.swift
  Models/Run.swift, Approval.swift
  Services/RelayClient.swift, PushRegistration.swift, NotificationRouting.swift
  Views/DashboardView.swift, DiffView.swift, SettingsView.swift (Tailscale host + token)
AdmiralPagerWidget/
  RunProgressLiveActivity.swift
```

Use modern Swift concurrency (`async`/`await`). No fake success UI -- show explicit offline/error states when relay fails.

---

## Agent execution instructions (for Xcode)

1. Produce a **written plan** listing targets, files, capabilities, and test steps.
2. Wait for human approval of the plan.
3. Implement complete code (no permanent stubs). Use `#warning` or TODO only for non-blocking polish, not core relay/APNs.
4. Build for **iOS Simulator** first; use Coding Assistant simulator tools to run and capture screenshots.
5. Document in-app Settings: fields for Relay Base URL and bearer token (Keychain).
6. Log APNs device token to console in hex on registration success.

---

## Out of scope for v0.1

- AltStore PAL hosting pipeline (human handles archive/export separately)
- Certificate pinning (planned hardening)
- Multiple devices per server (single `ADMIRAL_APNS_DEVICE_TOKEN` on server for now)

---

## References

- Goliath server repo: `sandraschi/admiral-mcp`
- Human onboarding: `docs/APPLE_DEV_GETTING_STARTED.md`
- Payloads, AltStore, troubleshooting: `docs/IOS_ADMIRAL_PAGER.md`