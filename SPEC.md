# KaiTime — Full Specification

> **One thing, done amazingly: get Screen Time data out of iOS and into your health agent.**

---

## First Principles

### The Problem
Apple's Screen Time data is the most valuable digital wellness signal on the planet — and it's completely locked inside a walled garden. No API. No export. No way for an AI health agent to ask "how much did you use your phone yesterday?"

### The Constraint
Apple designed it this way on purpose. The DeviceActivityReport extension can READ Screen Time data but is sandboxed to prevent exporting it. The DeviceActivityMonitor can WRITE to shared storage but can't READ usage durations. This is not a bug — it's Apple's privacy architecture.

### Our Approach
For a single user (personal TestFlight, not App Store), we use the DeviceActivityReport extension to process Screen Time data and write a daily summary to App Group shared storage. The main app reads this summary and exports it via webhook.

**Key risk:** Apple's sandbox may block writes from the Report extension. If it does, we fall back to the Monitor extension approach (less accurate but fully supported). Both paths are specced below.

---

## Architecture

### Primary Path: Report Extension + App Group

```
┌──────────────────────────────────────────────────────────┐
│                    KaiTime (iOS App)                      │
│                                                           │
│  ┌────────────────────────┐  ┌─────────────────────────┐ │
│  │  DeviceActivityReport  │  │      Main App           │ │
│  │  Extension             │  │                         │ │
│  │                        │  │  ┌───────────────────┐  │ │
│  │  makeConfiguration()   │  │  │ Read App Group    │  │ │
│  │  ├─ Process data       │  │  │ daily summary     │  │ │
│  │  ├─ Write to App Group │──│──│                   │  │ │
│  │  └─ Return SwiftUI View│  │  │ POST to webhook   │──│─── HTTPS
│  │                        │  │  └───────────────────┘  │ │
│  └────────────────────────┘  └─────────────────────────┘ │
│                                                           │
│  ┌────────────────────────┐                               │
│  │  FamilyControls Auth   │  Authorization + app picker   │
│  └────────────────────────┘                               │
└──────────────────────────────────────────────────────────┘
                    │
                    │ HTTPS POST (authenticated)
                    ▼
        ┌─────────────────────┐
        │  kaitime-relay      │
        │  (CF Worker)        │
        │  Stores in KV/D1    │
        └────────┬────────────┘
                 │
                 │ Pulled by morning cron
                 ▼
        ┌─────────────────────┐
        │  OpenClaw / Kai     │
        │  health agent       │
        └─────────────────────┘
```

### Fallback Path: Monitor Extension

If the Report extension sandbox blocks App Group writes, we use DeviceActivityMonitor:

```
DeviceActivityMonitor Extension
  ├─ Fires on intervalDidEnd (hourly)
  ├─ Fires on eventDidReachThreshold (per-app)
  ├─ Writes accumulated events to App Group ✅ (officially supported)
  └─ Less accurate (threshold-based, not exact durations)
```

### Relay Worker (Cloudflare)

The iPhone can't POST directly to OpenClaw (it's on a local network). A thin CF Worker acts as relay:

- **Receive:** `POST /api/report` with auth token → store in KV
- **Serve:** `GET /api/report/latest` → return latest report (for cron pull)
- **Serve:** `GET /api/report/:date` → return specific day

The worker is stateless except KV storage. ~20 lines of code.

---

## Apple Frameworks

| Framework | What we use | Sandbox restrictions |
|-----------|-------------|---------------------|
| **FamilyControls** | `AuthorizationCenter.shared.requestAuthorization(for: .individual)` — get permission | None — standard auth flow |
| **DeviceActivity** (Report) | `DeviceActivityReportScene.makeConfiguration()` — read usage data | **Cannot write to UserDefaults.** May or may not block App Group file writes. |
| **DeviceActivity** (Monitor) | `intervalDidEnd`, `eventDidReachThreshold` — receive events | **Can write to App Group.** Cannot read usage durations directly. |

### Entitlement: `com.apple.developer.family-controls`

**Required for ALL three targets** (main app + report extension + monitor extension). Must be requested from Apple Developer portal for each App ID.

**Action item:** Apply for this entitlement BEFORE writing any code. Without it, nothing works.

Apply here: https://developer.apple.com/contact/request/family-controls-distribution

---

## Data Schema

### Daily Report (v1)

```json
{
  "schema": "kaitime.daily.v1",
  "date": "2026-02-25",
  "device": "iPhone",
  "timezone": "America/Monterrey",
  "exported_at": "2026-02-25T08:00:00-06:00",
  "source": "report_extension",
  "summary": {
    "total_screen_time_min": 247,
    "total_pickups": 45,
    "first_pickup": "07:12",
    "last_screen_off": "23:41",
    "longest_session_min": 62,
    "longest_session_category": "Entertainment"
  },
  "categories": [
    {
      "name": "Social Networking",
      "token_hash": "a1b2c3",
      "minutes": 87
    },
    {
      "name": "Entertainment",
      "token_hash": "d4e5f6",
      "minutes": 62
    }
  ],
  "hourly": [
    { "hour": 0, "minutes": 0 },
    { "hour": 7, "minutes": 12 },
    { "hour": 8, "minutes": 8 }
  ],
  "apps_labeled": [
    {
      "label": "Twitter/X",
      "category": "Social Networking",
      "minutes": 45
    }
  ]
}
```

**Notes on Apple privacy:**
- App names are opaque `ApplicationToken` objects — no string name extractable
- Categories ARE human-readable strings (e.g., `ActivityCategory.socialNetworking`)
- `apps_labeled` only populated for apps the user manually labels during onboarding
- `token_hash` is a stable hash of the opaque token — allows tracking over time without names

### Fallback Schema (Monitor-based)

When using the Monitor fallback, the data is less granular:

```json
{
  "schema": "kaitime.daily.v1",
  "source": "monitor_extension",
  "summary": {
    "total_screen_time_min": null,
    "total_pickups": null,
    "first_pickup": "07:15",
    "last_screen_off": "23:38"
  },
  "thresholds_hit": [
    { "category": "Social Networking", "threshold_min": 30, "hit_at": "14:22" },
    { "category": "Entertainment", "threshold_min": 60, "hit_at": "21:45" }
  ],
  "intervals": [
    { "hour": 7, "active": true },
    { "hour": 8, "active": true },
    { "hour": 12, "active": false }
  ]
}
```

---

## Xcode Project Structure

```
KaiTime.xcodeproj
│
├── KaiTime/                              # Main app target
│   ├── KaiTimeApp.swift                  # @main, background task registration
│   ├── Views/
│   │   ├── DashboardView.swift           # Today's summary + 7-day chart
│   │   ├── OnboardingView.swift          # Auth → picker → label → webhook
│   │   └── SettingsView.swift            # Webhook URL, export time, re-auth
│   ├── Services/
│   │   ├── AuthManager.swift             # FamilyControls authorization
│   │   ├── WebhookExporter.swift         # POST to relay worker
│   │   ├── ReportDataReader.swift        # Read daily summary from App Group
│   │   └── BackgroundExport.swift        # BGAppRefreshTask scheduling
│   ├── Models/
│   │   ├── DailyReport.swift             # Codable model matching JSON schema
│   │   └── AppLabel.swift                # User-assigned app name labels
│   ├── Shared/
│   │   └── AppGroupConstants.swift       # App Group ID, file paths, shared types
│   └── Assets.xcassets
│
├── ReportExtension/                      # DeviceActivity Report Extension
│   ├── ReportExtension.swift             # @main DeviceActivityReportExtension
│   ├── DailyReportScene.swift            # makeConfiguration() → process + write
│   └── Info.plist
│
├── MonitorExtension/                     # DeviceActivity Monitor Extension (fallback)
│   ├── MonitorExtension.swift            # @main DeviceActivityMonitorExtension
│   └── Info.plist
│
├── Shared/                               # Shared code (all targets)
│   ├── AppGroupConstants.swift           # App Group ID, shared paths
│   ├── DailyReport.swift                 # Shared data model
│   └── AppLabel.swift                    # Shared label model
│
├── kaitime-relay/                        # Cloudflare Worker (TypeScript)
│   ├── src/
│   │   └── index.ts                      # Worker logic (~50 lines)
│   ├── wrangler.toml
│   └── package.json
│
└── KaiTime.entitlements                  # Family Controls + App Group
```

### Entitlements

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "...">
<plist version="1.0">
<dict>
    <key>com.apple.developer.family-controls</key>
    <true/>
    <key>com.apple.security.application-groups</key>
    <array>
        <string>group.com.moshi-vega.kaitime</string>
    </array>
</dict>
</plist>
```

---

## User Experience

### Onboarding (4 screens, ~60 seconds)

**Screen 1: Welcome**
```
        [KaiTime icon]

   Track your screen time.
   Understand your habits.

        [Get Started]
```

**Screen 2: Permission**
```
   KaiTime needs Screen Time
   access to read your usage data.

   Your data stays on your phone
   until you choose to export it.

   [Allow Screen Time Access]
        ↓
   (System FamilyControls dialog)
```

**Screen 3: Select Apps**
```
   Choose apps to track

   (System FamilyActivityPicker)

   Tap the apps and categories
   you want to monitor.

        [Done]
```

**Screen 4: Connect**
```
   Where should we send your data?

   ┌─────────────────────────────┐
   │ Webhook URL                 │
   │ https://kaitime...          │
   └─────────────────────────────┘

   ┌─────────────────────────────┐
   │ Auth Token                  │
   │ ••••••••••••                │
   └─────────────────────────────┘

   [Test Connection]  ✅ Connected

   Export daily at: [8:00 AM ▾]

        [Start Tracking]
```

### Dashboard (Single Screen)

```
┌─────────────────────────────────────────┐
│ KaiTime                        [⚙️]     │
│                                          │
│           4h 7m                          │
│        total screen time                 │
│                                          │
│ ┌──────────────────────────────────────┐ │
│ │ ████████████░░░░░░░░  Social   1h27m│ │
│ │ ████████░░░░░░░░░░░░  Entertain 62m │ │
│ │ ██████░░░░░░░░░░░░░░  Product.  45m │ │
│ │ ████░░░░░░░░░░░░░░░░  Comms     31m │ │
│ │ ██░░░░░░░░░░░░░░░░░░  Other     22m │ │
│ └──────────────────────────────────────┘ │
│                                          │
│ 45 pickups · First: 7:12 · Last: 23:41  │
│                                          │
│ ┌──────────────────────────────────────┐ │
│ │ Weekly                               │ │
│ │  M  T  W  T  F  S  S               │ │
│ │  █  █  █  █  █  █  ▓               │ │
│ │  3h 4h 5h 3h 4h 6h 2h              │ │
│ └──────────────────────────────────────┘ │
│                                          │
│ Last export: Today 8:00 AM ✅            │
└─────────────────────────────────────────┘
```

---

## Security Model

### Data Flow Security

```
Phone → Worker: HTTPS + Bearer token (shared secret)
Worker → KV:    Encrypted at rest (CF default)
Cron → Worker:  HTTPS + same Bearer token
Cron → Disk:    chmod 600, inside ~/.openclaw/workspace-health/
```

### Authentication

Single shared token between iOS app and CF Worker. Stored in:
- **iOS:** Keychain
- **Worker:** Worker secret (env var)
- **OpenClaw:** `~/.openclaw/secrets/kaitime.env`

### Privacy Guarantees

1. **No analytics.** Zero telemetry, no third-party SDKs.
2. **No cloud storage** beyond the CF Worker relay (KV, 7-day TTL).
3. **User controls export.** Toggle on/off, change webhook URL, delete data.
4. **App names stay opaque.** Only category names and user-labeled apps are exported.
5. **Open source.** Full code audit by anyone.

---

## Relay Worker (Cloudflare)

### `src/index.ts`

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url);
    const auth = request.headers.get("Authorization");
    
    if (auth !== `Bearer ${env.AUTH_TOKEN}`) {
      return new Response("Unauthorized", { status: 401 });
    }

    // POST /api/report — store daily report
    if (request.method === "POST" && url.pathname === "/api/report") {
      const body = await request.json();
      const date = body.date || new Date().toISOString().split("T")[0];
      await env.KV.put(`report:${date}`, JSON.stringify(body), {
        expirationTtl: 7 * 86400, // 7 days
      });
      return Response.json({ ok: true, date });
    }

    // GET /api/report/latest — get most recent report
    if (request.method === "GET" && url.pathname === "/api/report/latest") {
      const today = new Date().toISOString().split("T")[0];
      const data = await env.KV.get(`report:${today}`);
      if (!data) return new Response("No report for today", { status: 404 });
      return new Response(data, { headers: { "Content-Type": "application/json" } });
    }

    // GET /api/report/:date — get specific day
    if (request.method === "GET" && url.pathname.startsWith("/api/report/")) {
      const date = url.pathname.split("/").pop();
      const data = await env.KV.get(`report:${date}`);
      if (!data) return new Response("Not found", { status: 404 });
      return new Response(data, { headers: { "Content-Type": "application/json" } });
    }

    return new Response("Not found", { status: 404 });
  },
};

interface Env {
  AUTH_TOKEN: string;
  KV: KVNamespace;
}
```

### `wrangler.toml`

```toml
name = "kaitime-relay"
main = "src/index.ts"
compatibility_date = "2026-02-25"

[[kv_namespaces]]
binding = "KV"
id = "TBD"
```

---

## OpenClaw Integration

### Sync Script Addition

Add to `~/.openclaw/scripts/whoop-sync.py` (or create `kaitime-sync.py`):

```python
# Pull screen time data from relay worker
def sync_screentime(date_str):
    token = load_kaitime_token()
    url = f"https://kaitime-relay.workers.dev/api/report/{date_str}"
    result = subprocess.run(
        ["curl", "-s", "-H", f"Authorization: Bearer {token}", url],
        capture_output=True, text=True
    )
    if result.returncode == 0 and result.stdout:
        data = json.loads(result.stdout)
        outfile = HEALTH_DATA / "checkins" / f"{date_str}-screentime.json"
        outfile.write_text(json.dumps(data, indent=2))
```

### Kai Correlation

Kai reads `YYYY-MM-DD-screentime.json` alongside `YYYY-MM-DD-whoop.json` in the morning sync. Correlation targets:

| Screen Time Signal | Health Signal | Hypothesis |
|-------------------|---------------|------------|
| Evening screen time (>9PM) | Sleep latency, sleep quality | Late screens → worse sleep |
| Total daily screen time | Recovery score, HRV | More screen → lower recovery |
| Pickup frequency | Anxiety, stress rating | Fragmented attention → stress |
| Social media duration | Mood rating | Doomscroll → mood drop |
| First pickup time | Morning energy | Early phone → less energy |
| Category mix (productive vs. passive) | Clarity rating | Passive → brain fog |

---

## Development Plan

### Phase 0: Entitlement (Day 1)
- [ ] Apply for `family-controls` entitlement on Apple Developer portal
- [ ] Create App IDs for all 3 targets (main, report ext, monitor ext)
- [ ] Create provisioning profiles with entitlement

### Phase 1: Project Scaffold (Day 1-2)
- [ ] Create Xcode project with all 3 targets
- [ ] Configure App Group (`group.com.moshi-vega.kaitime`)
- [ ] Configure entitlements on all targets
- [ ] Implement FamilyControls authorization flow
- [ ] Implement FamilyActivityPicker for app selection
- [ ] Implement App Group shared storage (read/write helpers)

### Phase 2: Report Extension (Day 2-3)
- [ ] Implement `DeviceActivityReportScene` with `makeConfiguration()`
- [ ] Process `DeviceActivityResults` into `DailyReport` model
- [ ] **Test:** Write processed data to App Group from Report extension
- [ ] If write fails → implement Monitor extension fallback (Phase 2b)
- [ ] Render summary view in the Report extension

### Phase 2b: Monitor Fallback (if needed)
- [ ] Set up `DeviceActivitySchedule` for hourly intervals
- [ ] Set threshold events per tracked category (15m, 30m, 60m, 120m)
- [ ] Write events to App Group in `intervalDidEnd` and `eventDidReachThreshold`
- [ ] Main app aggregates events into daily summary

### Phase 3: Export Pipeline (Day 3-4)
- [ ] Deploy CF Worker relay (`kaitime-relay`)
- [ ] Implement `WebhookExporter` (POST with auth token + retry)
- [ ] Implement `BGAppRefreshTask` for daily scheduled export
- [ ] Write OpenClaw sync script (`kaitime-sync.py`)
- [ ] Add to morning cron

### Phase 4: UI Polish (Day 4)
- [ ] Dashboard view (today's summary + weekly chart)
- [ ] Settings view (webhook URL, export time, re-auth)
- [ ] Onboarding flow (auth → picker → label → webhook)
- [ ] App label management (map opaque tokens to names)

### Phase 5: TestFlight (Day 5)
- [ ] Build + archive
- [ ] Upload to App Store Connect
- [ ] Distribute via TestFlight (Cris only)
- [ ] Verify end-to-end: phone → worker → cron → Kai

---

## Open Questions

1. **Can the Report extension write to App Group?** Apple's docs say no for UserDefaults. File system writes to a shared container may work. This is the critical unknown — test immediately in Phase 2.

2. **Entitlement turnaround?** Apple says 1-3 business days. Could be instant, could be weeks. Apply first.

3. **Background refresh reliability?** `BGAppRefreshTask` is at iOS's discretion. For guaranteed daily export, consider also exporting on app foreground.

4. **Hourly data granularity?** The Report extension provides data for a `DateInterval`. We request a 24-hour interval split into hourly chunks. Need to verify this works vs. one 24h block.

---

## Constraints for Kōdo

- **iOS 17.0+** deployment target
- **SwiftUI only** — no UIKit except where required by framework
- **No third-party dependencies** — URLSession, SwiftData, native frameworks only
- **All targets need** `family-controls` entitlement and App Group
- **App Group ID:** `group.com.moshi-vega.kaitime`
- **Bundle ID:** `com.moshi-vega.kaitime` (main), `.report-extension`, `.monitor-extension`
- **Test on device only** — Screen Time APIs don't work in Simulator
- **Never hardcode webhook URL or tokens** — always from Keychain/Settings

---

*Spec v1.0 — February 25, 2026*
*Built for one user. Open sourced for everyone.*
