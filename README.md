# KaiTime

iOS app that exports your Screen Time data to health agents (via webhook). Built for [OpenClaw](https://github.com/openclaw/openclaw).

**Status:** Early development. Single-user (personal use via TestFlight).

## What it does

KaiTime reads your iOS Screen Time data and sends a daily JSON summary to your health agent. This lets AI agents correlate screen habits with sleep quality, HRV, recovery, mood, and stress.

## Why

Apple locks Screen Time data behind privacy-first APIs with no export mechanism. If you want your AI health coach to know that your 3-hour doom-scroll last night correlated with poor sleep, you need a bridge. This is that bridge.

## Architecture

```
iPhone (KaiTime)
    │
    ├── DeviceActivityReport Extension → reads Screen Time data
    ├── App Group → shared storage between extension and main app  
    ├── Main App → daily webhook export
    │
    ▼
CF Worker (kaitime-relay)
    │
    ▼
OpenClaw / Kai (health agent)
```

## Requirements

- iOS 17.0+
- Apple Developer Program membership
- `com.apple.developer.family-controls` entitlement
- Xcode 16+

## License

MIT
