# .NET MAUI

> Microsoft's cross-platform framework for building native mobile and desktop apps from a single C# codebase.

## Overview

.NET Multi-platform App UI (MAUI) is Microsoft's cross-platform framework, the successor to Xamarin.Forms. It enables building applications for Windows, macOS, iOS, and Android from a single codebase using C# and XAML. On Windows, MAUI renders using WinUI 3 under the hood; on other platforms, it maps to native UI controls.

MAUI shipped with .NET 6 in 2022 and has been improving with each .NET release. It aims to provide a "write once, run anywhere" experience for .NET developers, though the reality involves platform-specific adjustments for polished apps.

Microsoft maintains MAUI as part of the .NET ecosystem, with releases aligned to .NET's annual cadence. It's backed by the same team that built Xamarin, with deep platform integration expertise.

## Key Facts

| Attribute | Value |
|-----------|-------|
| Primary Language(s) | C# |
| Markup/UI Language | XAML (.NET MAUI flavored) |
| Rendering Model | Platform-native controls (WinUI 3 on Windows) |
| First Stable Release | 2022 (.NET 6) |
| Current Stable Version | .NET 9 (2024) |
| License | MIT |
| Corporate Backing | Microsoft |
| Platform Support | Windows, macOS, iOS, Android |
| GitHub Stars | ~22,000 |
| Package Ecosystem | NuGet |

## Architecture & Rendering

MAUI uses a handler architecture that maps abstract UI controls to platform-native implementations:

- **Windows**: WinUI 3 controls (DirectX-composed)
- **macOS**: Mac Catalyst / AppKit
- **iOS**: UIKit
- **Android**: Android Views / Material Design

The architecture layers:
1. **.NET MAUI Controls** -- Cross-platform abstract controls
2. **Handlers** -- Map abstract controls to platform-native implementations
3. **Platform Controls** -- Native UI elements on each OS

This means MAUI apps look and feel native on each platform, but behavior differences between platforms can require platform-specific code.

## Performance Profile

- **Cold startup**: ~1.5-3 seconds on Windows (WinUI 3 + MAUI abstraction layers)
- **Memory baseline**: ~80-120 MB (WinUI 3 runtime + MAUI framework)
- **Frame rate**: 60fps capable (via WinUI 3 composition on Windows)
- **Threading**: STA + async/await pattern
- **Known bottlenecks**: Startup time is a common complaint; XAML compilation helps

MAUI's abstraction layer adds overhead compared to using WinUI 3 directly. The startup penalty is noticeable, especially compared to WPF or WinForms.

## Developer Experience

- **IDE**: Visual Studio 2022 (primary); VS Code with MAUI extension (limited)
- **Hot Reload**: XAML Hot Reload and .NET Hot Reload supported
- **Visual Designer**: No official visual designer; XAML preview via third-party tools
- **Learning Curve**: Moderate (3/5) -- familiar for Xamarin/WPF developers
- **Documentation**: Microsoft docs are comprehensive; many tutorials and samples
- **Debugging**: Full Visual Studio debugging across platforms; device emulators

The lack of a visual designer is a frequent complaint. Developers must write XAML by hand or use community tools for preview.

## Ecosystem & Community

- **Third-party controls**: Syncfusion, Telerik, DevExpress offer MAUI control suites
- **Community Toolkit**: .NET MAUI Community Toolkit provides additional controls and behaviors
- **NuGet packages**: Growing but not all Xamarin packages have migrated
- **Stack Overflow**: Active community, though smaller than WPF/Xamarin.Forms
- **Conferences**: .NET Conf, MAUI-focused sessions

The ecosystem is growing but is not yet as rich as WPF's (for desktop) or native iOS/Android (for mobile). Some Xamarin plugins have not been updated for MAUI.

## Distribution & Deployment

- **App size**: 15-30 MB (Windows, framework-dependent) / larger self-contained
- **Packaging**: MSIX (Windows), .app bundle (macOS), APK/AAB (Android), IPA (iOS)
- **Self-contained**: Supported
- **Auto-update**: Via platform stores or third-party solutions
- **Code signing**: Platform-standard signing on each target

## Strengths

- Single codebase for Windows, macOS, iOS, and Android
- Uses platform-native controls (native look and feel)
- C# and XAML -- familiar for .NET developers
- Microsoft-backed with .NET LTS support
- Handler architecture is cleaner than Xamarin.Forms renderers
- Hot Reload for rapid development
- Access to full .NET BCL and NuGet ecosystem
- Blazor Hybrid support (embed web UI in MAUI shell)

## Weaknesses

- Higher startup time than platform-native frameworks
- Abstraction layer means some platform features need platform-specific code
- No visual designer
- Desktop support (especially macOS) feels less mature than mobile
- Memory overhead from multiple abstraction layers
- Some Xamarin.Forms plugins haven't migrated to MAUI
- Linux not officially supported (community projects exist)
- Debugging platform-specific issues can be challenging
- Historical reliability concerns (early releases had stability issues)

## Notable Applications

- **Microsoft Azure mobile app** (parts using MAUI)
- **.NET Podcasts** -- Microsoft's reference app
- **Various enterprise internal apps** migrated from Xamarin.Forms
- Adoption is growing but fewer high-profile public apps compared to Flutter/Electron

## Best Suited For

| Category | Rating | Notes |
|----------|--------|-------|
| Real-Time | Fair | WinUI 3 underneath is capable, but MAUI adds overhead |
| Enterprise/LOB | Good | Forms, data binding, cross-platform enterprise apps |
| Creative/Media | Fair | Abstraction too high for custom rendering |
| Dev Tools | Poor | Wrong level of abstraction for dev tools |
| Data Viz/Scientific | Fair | Limited charting compared to WPF |
| Utility/System | Poor | Overkill; no system tray support |
| Kiosk/Embedded | Fair | Touch support via platform; overhead for embedded |

## Verdict

.NET MAUI is the right choice when you genuinely need to target Windows + macOS + mobile from a single C# codebase. For Windows-only desktop apps, WPF or WinUI 3 are better choices with richer ecosystems and less overhead. MAUI has improved significantly since its rocky launch and is a viable cross-platform option, but teams should set realistic expectations about platform-specific work needed for polished apps.
