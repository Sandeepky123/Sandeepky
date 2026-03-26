# Avalonia UI

> The cross-platform .NET UI framework often called "WPF everywhere" -- Skia-rendered, XAML-based, running on Windows, macOS, Linux, Web, iOS, and Android.

## Overview

Avalonia UI is an open-source, cross-platform UI framework for .NET that takes heavy inspiration from WPF. It uses its own XAML dialect (AXAML) and renders via Skia (or Direct2D on Windows), giving it pixel-perfect consistency across platforms. Unlike .NET MAUI which wraps platform-native controls, Avalonia draws its own controls like WPF/Flutter.

Founded by Steven Kirk and now backed by AvaloniaUI Ltd, the framework gained significant credibility when JetBrains adopted it for several of their tools. Avalonia 11 (released 2023) was a major milestone with improved performance, theming, and API stabilization.

For .NET developers who need cross-platform desktop support but want the WPF-style development experience (data binding, styles, templates, MVVM), Avalonia is the leading choice.

## Key Facts

| Attribute | Value |
|-----------|-------|
| Primary Language(s) | C# |
| Markup/UI Language | AXAML (Avalonia XAML) |
| Rendering Model | Skia / Direct2D (retained mode, custom-drawn) |
| First Stable Release | 2020 (v0.10); 2023 (v11.0 - major stable release) |
| Current Stable Version | 11.x (2024) |
| License | MIT |
| Corporate Backing | AvaloniaUI Ltd |
| Platform Support | Windows, macOS, Linux, iOS, Android, Web (preview) |
| GitHub Stars | ~26,000 |
| Package Ecosystem | NuGet |

## Architecture & Rendering

Avalonia uses a WPF-inspired architecture with key differences:

1. **Visual tree + logical tree** -- similar to WPF
2. **Styling system** -- CSS-inspired (more powerful than WPF's, different syntax)
3. **Rendering** -- Skia for cross-platform consistency; Direct2D option on Windows for better performance
4. **Composition** -- Separate render thread from UI thread (like WPF)

Because Avalonia draws its own controls (like Flutter), apps look identical on every platform. This means no platform-native look, but consistent branding. Themes (Fluent, Simple, Citrus) can be applied globally.

## Performance Profile

- **Cold startup**: ~1-2 seconds
- **Memory baseline**: ~50-80 MB
- **Frame rate**: 60fps+ capable with render thread
- **Threading**: UI thread (STA) + separate render thread
- **Skia rendering**: GPU-accelerated, handles complex visual trees efficiently
- **Known bottlenecks**: .NET GC pauses under extreme load; Skia initialization adds to startup

Performance is comparable to WPF. The render thread separation means animations stay smooth even when the UI thread is doing work.

## Developer Experience

- **IDE**: JetBrains Rider (best support), Visual Studio (with Avalonia extension), VS Code
- **Hot Reload**: AXAML Hot Reload supported
- **Visual Designer**: Avalonia Preview panel in Rider and VS extension
- **Learning Curve**: Moderate (3/5) -- easy for WPF developers; AXAML differences need learning
- **Documentation**: Good and improving; not yet as comprehensive as WPF's
- **Debugging**: Full .NET debugging; Avalonia DevTools for visual tree inspection

JetBrains Rider provides the best Avalonia development experience, with integrated preview, code completion, and debugging.

## Ecosystem & Community

- **Third-party controls**: Growing -- Actipro, Syncfusion starting to add Avalonia support
- **Community controls**: Avalonia.Controls (DataGrid, Calendar, ColorPicker, etc.)
- **Charting**: LiveCharts2, ScottPlot have Avalonia backends
- **Text editors**: AvaloniaEdit (port of AvalonEdit from WPF)
- **Docking**: Dock (Avalonia docking library)
- **Stack Overflow**: Growing but smaller than WPF
- **GitHub**: Very active, responsive maintainers

## Distribution & Deployment

- **App size**: 10-25 MB (self-contained with trimming)
- **Packaging**: Standard .NET publish; MSIX on Windows; .app on macOS; AppImage/deb on Linux
- **Self-contained**: Yes (standard .NET self-contained publish)
- **Auto-update**: Via Velopack, NetSparkle, or custom solutions
- **Portable**: Yes (single-file publish works)

## Strengths

- True cross-platform: Windows, macOS, Linux, iOS, Android, WebAssembly (preview)
- WPF-like XAML development model (easiest transition for WPF developers)
- Consistent rendering across platforms (Skia)
- Separate render thread for smooth UI
- MIT license (no commercial licensing concerns)
- JetBrains adoption validates the framework for complex applications
- Active development with frequent releases
- Strong MVVM support (ReactiveUI, CommunityToolkit.Mvvm)
- Custom drawing via SkiaSharp is straightforward

## Weaknesses

- Smaller third-party control ecosystem than WPF
- Not platform-native look (custom-drawn controls may feel non-native)
- Documentation still catching up to WPF's depth
- No visual designer as mature as WPF's in Visual Studio
- Younger framework means fewer Stack Overflow answers and blog posts
- AXAML syntax differs from WPF XAML (not 1:1 compatible)
- Company backing is smaller than Microsoft/Google/Qt Group
- Web and mobile support still maturing

## Notable Applications

| Application | Type |
|-------------|------|
| **JetBrains tooling** (various) | Developer tools |
| **Wasabi Wallet** | Bitcoin wallet |
| **Core2D** | 2D diagram editor |
| **Lunern** | Learning platform |
| **RiderFlow** | Unity scene tool |
| **Loon** | Database tool |
| **Synfig Studio** (UI migration) | Animation |

## Best Suited For

| Category | Rating | Notes |
|----------|--------|-------|
| Real-Time | Good | Render thread separation; Skia is fast; .NET GC is the limiter |
| Enterprise/LOB | Good | Data binding, MVVM, growing control ecosystem |
| Creative/Media | Good | SkiaSharp drawing, custom rendering straightforward |
| Dev Tools | Good | AvaloniaEdit for text editing; JetBrains uses it |
| Data Viz/Scientific | Good | LiveCharts2, ScottPlot; SkiaSharp for custom viz |
| Utility/System | Good | Small footprint, system tray support |
| Kiosk/Embedded | Good | Touch support, fullscreen, cross-platform |

## Verdict

Avalonia is the best choice for .NET developers who need cross-platform desktop applications. It provides the closest experience to WPF while running on Windows, macOS, and Linux. The JetBrains endorsement and growing ecosystem make it a serious framework. For Windows-only apps, WPF still has a richer ecosystem, but Avalonia is the clear winner when cross-platform matters.
