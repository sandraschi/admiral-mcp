# Archived: Zero-to-App Cursor prompt (2026-07)

**Status:** archived 2026-12-06. Superseded by `docs/APPLE_DEV_GETTING_STARTED.md`, `docs/IOS_ADMIRAL_PAGER.md`, and `docs/ADMIRAL_PAGER_XCODE_AGENT_BRIEF.md` (Xcode 27 Coding Intelligence / agents).

Do not treat this file as the default build path.

---
 ```text
You are building an iOS app called "Admiral Pager". Follow these
instructions exactly. Generate every file with complete code. No stubs.

## Product
An iOS app that receives APNs push notifications from an MCP server
running on a Windows machine. It shows actionable alerts (Approve/Deny),
serves a Live Activity for job progress, and fetches diff content.

## Prerequisites (must already be done)
- macOS Sequoia 15.6+ with Xcode 27 beta installed
- Apple Developer account ($99/year, enrolled)
- Tailscale installed and connected to the same tailnet as the Windows
  server (the server runs at a Tailscale IP like 100.x.x.x:11089)
- Xcode 27 beta selected: `sudo xcode-select --switch /Applications/Xcode-27.0b.app`

## Xcode Project Setup
Create a new Xcode project with these exact settings:
- Template: iOS → App
- Product Name: Admiral Pager
- Team: (your Apple Developer team)
- Organization Identifier: ai.fleet
- Bundle Identifier: ai.fleet.admiral-pager
- Interface: SwiftUI
- Language: Swift
- Minimum Deployment: iOS 19.0
- Include Tests: none

After creating the base project, add two additional targets:
1. Widget Extension (for Live Activity):
   File → New → Target → Widget Extension
   Product Name: AdmiralPagerWidget
   Check "Include Live Activity" if available

2. Notification Service Extension (for rich push notifications):
   File → New → Target → Notification Service Extension
   Product Name: NotificationService

## Project File Structure
Create these directories and files under the Admiral Pager/ group:

```
Admiral Pager/
├── AdmiralPagerApp.swift           (replace the generated App file)
├── ContentView.swift                (replace the generated ContentView)
├── Info.plist                       (already exists, don't modify)
├── Admiral Pager.entitlements       (create this file)
├── Models/
│   ├── Run.swift
│   └── Approval.swift
├── Services/
│   ├── RelayClient.swift
│   └── NotificationManager.swift
├── Views/
│   ├── DashboardView.swift
│   ├── DiffView.swift
│   └── ApprovalRow.swift
└── Assets.xcassets/                 (already exists, leave as-is)
```

## Complete File Contents

### Admiral Pager.entitlements
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>aps-environment</key>
    <string>development</string>
</dict>
</plist>
```

### Models/Run.swift
```swift
import Foundation

struct Run: Identifiable, Codable {
    let runId: String
    let repo: String
    let status: String
    let phase: Int
    let phases: [String]

    var id: String { runId }

    var statusDisplay: String {
        status.replacingOccurrences(of: "_", with: " ").capitalized
    }

    var phaseDisplay: String {
        guard phase < phases.count else { return "\(phase)/\(phases.count)" }
        return "\(phase)/\(phases.count): \(phases[phase])"
    }
}
```

### Models/Approval.swift
```swift
import Foundation

struct Approval: Identifiable, Codable {
    let approvalId: String
    let runId: String
    let summary: String

    var id: String { approvalId }
}
```

### Services/RelayClient.swift
```swift
import Foundation

actor RelayClient {
    // CHANGE THIS to your Windows machine's Tailscale IP
    static let baseURL = "http://100.118.171.110:11089"
    // Must match ADMIRAL_RELAY_TOKEN in .env on Windows
    static let token = "admin"

    static func approve(approvalId: String) async throws {
        let url = URL(string: "\(baseURL)/relay/approve")!
        var req = URLRequest(url: url)
        req.httpMethod = "POST"
        req.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
        req.setValue("application/json", forHTTPHeaderField: "Content-Type")
        req.httpBody = try JSONEncoder().encode(["approval_id": approvalId])
        let _ = try await URLSession.shared.data(for: req)
    }

    static func deny(approvalId: String) async throws {
        let url = URL(string: "\(baseURL)/relay/deny")!
        var req = URLRequest(url: url)
        req.httpMethod = "POST"
        req.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
        req.setValue("application/json", forHTTPHeaderField: "Content-Type")
        req.httpBody = try JSONEncoder().encode(["approval_id": approvalId])
        let _ = try await URLSession.shared.data(for: req)
    }

    static func getDiff(ref: String) async throws -> String {
        let url = URL(string: "\(baseURL)/relay/diff/\(ref)")!
        var req = URLRequest(url: url)
        req.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
        let (data, _) = try await URLSession.shared.data(for: req)
        return String(decoding: data, as: UTF8.self)
    }

    static func fetchDiagnostics() async throws -> DiagnosticsResponse {
        let url = URL(string: "\(baseURL)/api/v1/diagnostics")!
        let (data, _) = try await URLSession.shared.data(for: URLRequest(url: url))
        return try JSONDecoder().decode(DiagnosticsResponse.self, from: data)
    }
}

struct DiagnosticsResponse: Codable {
    let status: String
    let runsCount: Int
    let pendingApprovals: Int
    let recentRuns: [DiagnosticsRun]
    let pendingApprovalItems: [DiagnosticsApproval]

    enum CodingKeys: String, CodingKey {
        case status
        case runsCount = "runs_count"
        case pendingApprovals = "pending_approvals"
        case recentRuns = "recent_runs"
        case pendingApprovalItems = "pending_approval_items"
    }
}

struct DiagnosticsRun: Codable {
    let runId: String
    let repo: String
    let status: String
    let phase: Int
    let phases: [String]

    enum CodingKeys: String, CodingKey {
        case runId = "run_id"
        case repo, status, phase, phases
    }
}

struct DiagnosticsApproval: Codable {
    let approvalId: String
    let runId: String
    let summary: String

    enum CodingKeys: String, CodingKey {
        case approvalId = "approval_id"
        case runId = "run_id"
        case summary
    }
}
```

### Services/NotificationManager.swift
```swift
import UserNotifications
import UIKit

final class NotificationManager: NSObject, ObservableObject {
    static let shared = NotificationManager()

    @Published var deviceToken: String?
    @Published var isAuthorized = false

    private override init() {
        super.init()
    }

    func requestAuthorization() {
        let center = UNUserNotificationCenter.current()
        center.delegate = self
        center.requestAuthorization(options: [.alert, .sound, .badge]) { granted, _ in
            DispatchQueue.main.async {
                self.isAuthorized = granted
                if granted {
                    UIApplication.shared.registerForRemoteNotifications()
                }
            }
        }

        let approve = UNNotificationAction(
            identifier: "APPROVE_ACTION",
            title: "Approve",
            options: [.authenticationRequired, .foreground]
        )
        let deny = UNNotificationAction(
            identifier: "DENY_ACTION",
            title: "Deny",
            options: [.authenticationRequired, .foreground]
        )
        let showDiff = UNNotificationAction(
            identifier: "SHOW_DIFF_ACTION",
            title: "Show Diff",
            options: [.foreground]
        )

        let category = UNNotificationCategory(
            identifier: "FLEET_APPROVAL",
            actions: [approve, deny, showDiff],
            intentIdentifiers: [],
            options: [.customDismissAction]
        )
        center.setNotificationCategories([category])
    }

    func didRegister(token: Data) {
        let tokenString = token.map { String(format: "%02x", $0) }.joined()
        DispatchQueue.main.async {
            self.deviceToken = tokenString
        }
        print("APNs device token: \(tokenString)")
    }
}

// MARK: - UNUserNotificationCenterDelegate
extension NotificationManager: UNUserNotificationCenterDelegate {
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        willPresent notification: UNNotification,
        withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void
    ) {
        completionHandler([.banner, .sound, .badge])
    }

    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse,
        withCompletionHandler completionHandler: @escaping () -> Void
    ) {
        let userInfo = response.notification.request.content.userInfo
        let approvalId = userInfo["approval_id"] as? String ?? ""

        switch response.actionIdentifier {
        case "APPROVE_ACTION":
            Task { try? await RelayClient.approve(approvalId: approvalId) }
        case "DENY_ACTION":
            Task { try? await RelayClient.deny(approvalId: approvalId) }
        case "SHOW_DIFF_ACTION":
            let diffRef = userInfo["diff_ref"] as? String ?? ""
            // Post notification to navigate to diff view
            NotificationCenter.default.post(
                name: .showDiff,
                object: nil,
                userInfo: ["diffRef": diffRef]
            )
        default:
            NotificationCenter.default.post(
                name: .approvalTapped,
                object: nil,
                userInfo: ["approvalId": approvalId]
            )
        }
        completionHandler()
    }
}

extension Notification.Name {
    static let showDiff = Notification.Name("showDiff")
    static let approvalTapped = Notification.Name("approvalTapped")
}
```

### AdmiralPagerApp.swift
```swift
import SwiftUI
import UIKit

@main
struct AdmiralPagerApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate
    @StateObject private var nav = NavigationState()

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(nav)
                .onOpenURL { _ in }
        }
    }
}

class AppDelegate: NSObject, UIApplicationDelegate {
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        NotificationManager.shared.requestAuthorization()
        return true
    }

    func application(
        _ application: UIApplication,
        didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data
    ) {
        NotificationManager.shared.didRegister(token: deviceToken)
    }

    func application(
        _ application: UIApplication,
        didFailToRegisterForRemoteNotificationsWithError error: Error
    ) {
        print("Failed to register for remote notifications: \(error)")
    }
}

final class NavigationState: ObservableObject {
    @Published var selectedDiffRef: String?
    @Published var selectedApprovalId: String?
}
```

### ContentView.swift
```swift
import SwiftUI

struct ContentView: View {
    @EnvironmentObject var nav: NavigationState

    var body: some View {
        NavigationStack {
            DashboardView()
                .navigationTitle("Admiral")
                .navigationDestination(item: $nav.selectedDiffRef) { ref in
                    DiffView(diffRef: ref)
                }
        }
        .onReceive(NotificationCenter.default.publisher(for: .showDiff)) { notif in
            nav.selectedDiffRef = notif.userInfo?["diffRef"] as? String
        }
        .onReceive(NotificationCenter.default.publisher(for: .approvalTapped)) { _ in
            // Refresh dashboard when an approval action occurs
        }
    }
}

extension String: @retroactive Identifiable {
    public var id: String { self }
}
```

### Views/DashboardView.swift
```swift
import SwiftUI

struct DashboardView: View {
    @State private var runs: [DiagnosticsRun] = []
    @State private var approvals: [DiagnosticsApproval] = []
    @State private var isRefreshing = false
    @State private var errorMessage: String?
    @State private var deviceToken: String?

    private let timer = Timer.publish(every: 10, on: .main, in: .common).autoconnect()

    var body: some View {
        List {
            // Status Section
            Section("Status") {
                HStack {
                    Circle()
                        .fill(errorMessage == nil ? Color.green : Color.red)
                        .frame(width: 8, height: 8)
                    Text(errorMessage == nil ? "Connected" : "Offline")
                        .font(.subheadline)
                        .foregroundStyle(.secondary)
                }

                if let token = deviceToken {
                    VStack(alignment: .leading, spacing: 4) {
                        Text("Device Token")
                            .font(.caption)
                            .foregroundStyle(.secondary)
                        Text(token)
                            .font(.caption2)
                            .monospaced()
                            .foregroundStyle(.tertiary)
                    }
                }
            }

            // Pending Approvals Section
            Section("Pending Approvals (\(approvals.count))") {
                if approvals.isEmpty {
                    Text("No pending approvals")
                        .font(.subheadline)
                        .foregroundStyle(.tertiary)
                } else {
                    ForEach(approvals, id: \.approvalId) { approval in
                        ApprovalRow(approval: approval)
                    }
                }
            }

            // Active Runs Section
            Section("Recent Runs (\(runs.count))") {
                if runs.isEmpty {
                    Text("No runs yet")
                        .font(.subheadline)
                        .foregroundStyle(.tertiary)
                } else {
                    ForEach(runs, id: \.runId) { run in
                        RunRow(run: run)
                    }
                }
            }
        }
        .refreshable { await refresh() }
        .onReceive(timer) { _ in Task { await refresh() } }
        .task { await refresh() }
    }

    private func refresh() async {
        isRefreshing = true
        defer { isRefreshing = false }

        do {
            let diag = try await RelayClient.fetchDiagnostics()
            runs = diag.recentRuns
            approvals = diag.pendingApprovalItems
            errorMessage = nil
        } catch {
            errorMessage = error.localizedDescription
        }
    }
}

struct RunRow: View {
    let run: DiagnosticsRun

    var body: some View {
        VStack(alignment: .leading, spacing: 4) {
            HStack {
                Text(run.runId)
                    .font(.headline)
                Spacer()
                StatusBadge(status: run.status)
            }
            Text("\(run.repo) · Phase \(run.phase)/\(run.phases.count)")
                .font(.caption)
                .foregroundStyle(.secondary)
        }
        .padding(.vertical, 2)
    }
}

struct StatusBadge: View {
    let status: String

    private var color: Color {
        switch status {
        case "running": return .blue
        case "complete": return .green
        case "failed": return .red
        case "awaiting_approval": return .orange
        case "cancelled": return .gray
        default: return .secondary
        }
    }

    var body: some View {
        Text(status.replacingOccurrences(of: "_", with: " ").capitalized)
            .font(.caption2)
            .fontWeight(.medium)
            .padding(.horizontal, 8)
            .padding(.vertical, 2)
            .background(color.opacity(0.15))
            .foregroundStyle(color)
            .clipShape(Capsule())
    }
}
```

### Views/ApprovalRow.swift
```swift
import SwiftUI

struct ApprovalRow: View {
    let approval: DiagnosticsApproval

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            Text(approval.summary)
                .font(.subheadline)
            Text("Run: \(approval.runId)")
                .font(.caption)
                .foregroundStyle(.secondary)

            HStack(spacing: 12) {
                Button {
                    Task { try? await RelayClient.approve(approvalId: approval.approvalId) }
                } label: {
                    Label("Approve", systemImage: "checkmark.circle.fill")
                        .frame(maxWidth: .infinity)
                }
                .buttonStyle(.borderedProminent)
                .tint(.green)

                Button {
                    Task { try? await RelayClient.deny(approvalId: approval.approvalId) }
                } label: {
                    Label("Deny", systemImage: "xmark.circle.fill")
                        .frame(maxWidth: .infinity)
                }
                .buttonStyle(.borderedProminent)
                .tint(.red)
            }
        }
        .padding(.vertical, 4)
    }
}
```

### Views/DiffView.swift
```swift
import SwiftUI

struct DiffView: View {
    let diffRef: String
    @State private var content: String = ""
    @State private var isLoading = true

    var body: some View {
        Group {
            if isLoading {
                ProgressView("Loading diff...")
            } else if content.isEmpty {
                ContentUnavailableView(
                    "No Diff Content",
                    systemImage: "doc.text.magnifyingglass",
                    description: Text("No diff found for \"\(diffRef)\"")
                )
            } else {
                ScrollView {
                    Text(content)
                        .font(.system(.caption, design: .monospaced))
                        .padding()
                        .frame(maxWidth: .infinity, alignment: .leading)
                }
            }
        }
        .navigationTitle(diffRef)
        .task { await load() }
    }

    private func load() async {
        isLoading = true
        defer { isLoading = false }
        do {
            content = try await RelayClient.getDiff(ref: diffRef)
        } catch {
            content = "Error loading diff: \(error.localizedDescription)"
        }
    }
}
```

### AdmiralPagerWidget/AdmiralPagerWidget.swift
Replace the generated Widget file with:

```swift
import WidgetKit
import SwiftUI

struct RunProgressEntry: TimelineEntry {
    let date: Date
    let runId: String
    let phase: Int
    let phaseName: String
    let status: String
    let cost: String
    let totalPhases: Int
}

struct RunProgressWidget: Widget {
    let kind = "RunProgressWidget"

    var body: some WidgetConfiguration {
        ActivityConfiguration(for: RunProgressEntry.self) { context in
            HStack {
                VStack(alignment: .leading, spacing: 2) {
                    Text(context.state.runId)
                        .font(.caption)
                        .foregroundStyle(.secondary)
                    Text("Phase \(context.state.phase + 1)/\(context.state.totalPhases): \(context.state.phaseName)")
                        .font(.headline)
                }
                Spacer()
                StatusTag(status: context.state.status)
                Text(context.state.cost)
                    .font(.caption)
                    .foregroundStyle(.secondary)
            }
            .padding()
        } dynamicIsland: { context in
            DynamicIsland {
                DynamicIslandExpandedRegion(.leading) {
                    Text(context.state.runId).font(.caption)
                }
                DynamicIslandExpandedRegion(.center) {
                    Text("\(context.state.phaseName) — \(context.state.status)")
                }
                DynamicIslandExpandedRegion(.trailing) {
                    Text(context.state.cost)
                }
            } compactLeading: {
                Text("P\(context.state.phase + 1)")
            } compactTrailing: {
                Text(context.state.status.prefix(4))
            } minimal: {
                Text("\(context.state.phase + 1)")
            }
        }
    }
}

struct StatusTag: View {
    let status: String
    var color: Color {
        switch status {
        case "running": return .blue
        case "complete": return .green
        case "failed": return .red
        default: return .secondary
        }
    }
    var body: some View {
        Text(status.capitalized)
            .font(.caption2)
            .padding(.horizontal, 6)
            .padding(.vertical, 2)
            .background(color.opacity(0.2))
            .foregroundStyle(color)
            .clipShape(Capsule())
    }
}
```

### NotificationService/NotificationService.swift
Replace the generated file with:

```swift
import UserNotifications

class NotificationService: UNNotificationServiceExtension {
    var contentHandler: ((UNNotificationContent) -> Void)?
    var bestAttemptContent: UNMutableNotificationContent?

    override func didReceive(
        _ request: UNNotificationRequest,
        withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void
    ) {
        self.contentHandler = contentHandler
        bestAttemptContent = (request.content.mutableCopy() as? UNMutableNotificationContent)

        guard let bestAttemptContent = bestAttemptContent else {
            contentHandler(request.content)
            return
        }

        // Forward all custom payload keys so the main app can read them
        // (approval_id, run_id, diff_ref are already in userInfo from APNs)
        contentHandler(bestAttemptContent)
    }

    override func serviceExtensionTimeWillExpire() {
        if let contentHandler = contentHandler, let bestAttemptContent = bestAttemptContent {
            contentHandler(bestAttemptContent)
        }
    }
}
```

## Xcode Capabilities
After creating files, enable these in the main target's Signing & Capabilities:
- Push Notifications
- Background Modes (check "Remote notifications")

In the Widget Extension target:
- No extra capabilities needed (Live Activity inherits from main app)

## Build Settings to Verify
- Main target: Enable Modules (YES), Swift Language Version (Swift 6)
- Widget target: Same, plus "Supports Live Activities" (YES) in Info.plist
- Notification Service target: Deployment target matches main app

## Build & Run on Simulator
```bash
# Select a simulator
xcrun simctl list devices | grep iPhone

# Build
xcodebuild -project "Admiral Pager.xcodeproj" \
  -scheme "Admiral Pager" \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' \
  build

# Or open in Xcode and press Cmd+R
```

## After Building
1. Run the app on a simulator. Look in Xcode console for:
   "APNs device token: <hex string>"
2. Copy that token to ADMIRAL_APNS_DEVICE_TOKEN in .env on the Windows
   server. This is how the server knows which device to push to.

## Testing Without APNs
You can test the relay callbacks without push notifications:

From Mac Terminal:
```bash
# Fetch diagnostics to see pending approvals
curl http://100.118.171.110:11089/api/v1/diagnostics | python3 -m json.tool

# Approve a pending approval
curl -X POST http://100.118.171.110:11089/relay/approve \
  -H "Authorization: Bearer admin" \
  -H "Content-Type: application/json" \
  -d '{"approval_id":"<approval-id-from-diagnostics>"}'
```
```