# iOS client: Admiral Pager (technical reference)

Separate repo: **`sandraschi/admiral-pager`** on a Mac. Server: **`admiral-mcp`** on Goliath (this repo).

**Start here if you have not enrolled in Apple Developer yet:** [APPLE_DEV_GETTING_STARTED.md](APPLE_DEV_GETTING_STARTED.md).

---

## Architecture

```
┌─────────────┐     APNs      ┌──────────────┐
│   iPhone    │◄──────────────│   Apple      │
│ Admiral     │               │   Push       │
│ Pager       │               └──────────────┘
└──────┬──────┘
       │ HTTP /relay/*  (Tailscale)
       ▼
┌─────────────┐     MCP       ┌──────────────┐
│  Goliath    │◄──────────────│ Cursor /     │
│ admiral-mcp │               │ Claude Code  │
└─────────────┘               └──────────────┘
```

---

## Build workflow (2026-12)

| Step | Tool |
|------|------|
| Create project, signing, capabilities | Xcode 27 |
| Implement SwiftUI + extensions | Xcode **Coding Intelligence / agents** ([ADMIRAL_PAGER_XCODE_AGENT_BRIEF.md](ADMIRAL_PAGER_XCODE_AGENT_BRIEF.md)) |
| Optional file edits | Cursor, Zed, etc. |
| Archive / IPA | Xcode only |

Archived alternative (Cursor mega-prompt): [archive/zero-to-app-cursor-2026-07.md](archive/zero-to-app-cursor-2026-07.md).

---

## Project structure (target)

```
admiral-pager/
├── Admiral Pager.xcodeproj/
├── Admiral Pager/           # SwiftUI app
├── AdmiralPagerWidget/      # Live Activity
└── NotificationService/     # Optional rich notifications
```

---

## Entitlements

```xml
<key>aps-environment</key>
<string>development</string>
```

Use `production` only with `ADMIRAL_APNS_SANDBOX=0` on Goliath and production APNs key usage.

---

## Relay testing without push

From Mac (replace Tailscale IP and token):

```bash
curl -s "http://100.x.x.x:11089/api/v1/diagnostics" | python3 -m json.tool

curl -X POST "http://100.x.x.x:11089/relay/approve" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"approval_id":"<id-from-diagnostics>"}'
```

---

## Simulator push fixture

```bash
xcrun simctl push booted ai.fleet.admiral-pager test-push.apns
```

Example `test-push.apns`:

```json
{
  "aps": {
    "alert": {"title": "Test", "body": "Approval needed"},
    "category": "FLEET_APPROVAL"
  },
  "approval_id": "test-001",
  "run_id": "test-run",
  "diff_ref": "test-run"
}
```

Simulator limits: no real APNs; Live Activities may not mirror lock-screen behavior on device.

---

## AltStore PAL (EU distribution)

Canonical fleet steps (notarization, App Store Connect alt-distribution, Oct 2026 CTC, geography):  
`mcp-central-docs/projects/apple/ALT_DISTRIBUTION_EU.md` (verified 2026-12-06).

Admiral-specific hosting summary:

1. Xcode **Product → Archive** → export **notarized** build per current EU / Xcode labels
2. Complete Connect alternative-distribution + AltStore PAL marketplace token (see fleet doc)
3. Host `.ipa` + `icon.png` (1024x1024)
4. Publish `source.json`:

```json
{
  "name": "Admiral Pager",
  "identifier": "ai.fleet.admiral-pager",
  "apps": [
    {
      "bundleIdentifier": "ai.fleet.admiral-pager",
      "name": "Admiral Pager",
      "version": "0.1.0",
      "versionDate": "2026-12-06",
      "downloadURL": "https://your-server.com/admiral-pager.ipa",
      "size": 5242880,
      "iconURL": "https://your-server.com/icon.png",
      "screenshotURLs": []
    }
  ]
}
```

Non-EU: AltStore Classic + AltServer (re-sign cadence depends on account type).

---

## Production checklist

- [ ] Replace default relay token on Goliath and in app Keychain
- [ ] `ADMIRAL_APNS_SANDBOX=0` and `aps-environment` production
- [ ] `.p8` key on Goliath only (never in git)
- [ ] `ADMIRAL_HOST` = Tailscale IP
- [ ] Offline / unreachable Goliath messaging in app
- [ ] End-to-end: `request_approval` → push → tap → agent unblocks

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| No provisioning profile | No paid dev account | Renew/enroll at developer.apple.com |
| Signing requires a team | Team not selected | Xcode → Target → Signing → Team |
| APNs not arriving | Sandbox/prod mismatch | Match `aps-environment` to `ADMIRAL_APNS_SANDBOX` |
| Connection refused | Wrong host / no Tailscale | Use Goliath Tailscale IP; verify tailnet on phone |
| Live Activity stale | Push type / schema drift | Align `content-state` with widget attributes |
| AltStore install fails | Bad source URL | Verify JSON + HTTPS hosting |

---

## Fleet follow-ons

`mcp-central-docs/projects/IOS_APP_PLANS.md` plans **FleetKit** extraction from admiral-pager once the first app builds. Do not block v0.1 on FleetKit.