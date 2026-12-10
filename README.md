# BrowsersDEV (iOS)

Trình duyệt bảo mật iOS phát triển bởi **Zhee Dev (Hồ Đức Minh)**.

## Kiến trúc hệ thống

```mermaid
flowchart LR
  User["iPhone User (iOS)"] --> App["BrowsersDEV App (Swift/SwiftUI)"]
  App --> Core["iOS Core & BrowserServicesKit"]
  App --> VPN["PacketTunnelProvider & DuckWireGuard"]
  App --> Ext["Autofill & Share Extensions"]
  Core --> Scripts["UserScript & Autoconsent (Rollup)"]
  Core --> Block["Tracker & Privacy Blocking"]
```

## Tác giả & Liên hệ
- **Tác giả**: Zhee Dev (Hồ Đức Minh)
- **GitHub**: https://github.com/zheedevVn
- **Website**: https://mmovn.space
- **Telegram**: https://t.me/zheevipvl
- **Zalo**: https://zalo.me/0944921186
- **TikTok**: https://tiktok.com/@nv1qda
- **Facebook**: `hoducminh.depzai`

## Build IPA (GitHub Actions)
- Workspace: `BrowsersDEV.xcworkspace`
- Project: `iOS/BrowsersDEV-iOS.xcodeproj`
- Scheme: `BrowsersDEV`
- Workflow: `.github/workflows/build-browsersdev-ipa.yml` (tự động build `BrowsersDEV.ipa` trên `macos-15`).
