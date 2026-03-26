# Best Picks Summary

> The TL;DR of the entire research. Opinionated, practical recommendations.

---

## Best Overall for New Projects (2025-2026)

### If your team knows C# / .NET:

| Scenario | Pick | Why |
|----------|------|-----|
| **Windows-only, rich UI** | **WPF** | 18 years of maturity, unmatched ecosystem, battle-tested. Still the most complete .NET desktop framework. |
| **Windows-only, modern look** | **WinUI 3** | Microsoft's future direction. Fluent Design. Growing fast, but younger ecosystem. |
| **Cross-platform desktop** | **Avalonia** | The "WPF everywhere." Skia-rendered, MIT licensed, proven by JetBrains. |
| **Desktop + Mobile** | **.NET MAUI** | Microsoft's official cross-platform. Improving rapidly. |
| **Quick internal tools** | **WinForms** | Fastest time-to-working-app. Don't overthink simple tools. |

### If your team knows JavaScript / TypeScript:

| Scenario | Pick | Why |
|----------|------|-----|
| **Maximum ecosystem** | **Electron** | VS Code proves it works. Largest library ecosystem. |
| **Lightweight / modern** | **Tauri** | 10-20x smaller than Electron. Rust backend. Rising star. |
| **Need native controls** | **React Native Windows** | Microsoft-maintained, but still maturing for desktop. |

### If your team knows C++:

| Scenario | Pick | Why |
|----------|------|-----|
| **Full application framework** | **Qt** | 30 years of maturity. Cross-platform. Industry standard. |
| **Tool / debug UI** | **Dear ImGui** | Immediate-mode simplicity. Zero overhead. Perfect for tools. |
| **Maximum control / minimal deps** | **Win32 API** | No framework overhead. For when every byte matters. |

### If your team knows Dart:
**Flutter** -- Only real option, and it's a good one for cross-platform UIs.

### If your team knows Python:
**PyQt6 / PySide6** -- Qt's power with Python's ease. Great for scientific and data apps.

### If your team knows Rust:
**Tauri** -- Natural fit. Rust backend + any web frontend.

---

## Best for Each Project Category

| Category | Top Pick | Runner-Up | Honorable Mention | Rationale |
|----------|----------|-----------|-------------------|-----------|
| **Real-Time** | **Qt** | Dear ImGui | Win32+DirectX | Qt: No GC, GPU pipeline, proven in broadcast/audio. ImGui: unbeatable for tool overlays. |
| **Enterprise/LOB** | **WPF** | WinUI 3 | Electron | WPF: Unmatched data binding + control ecosystem. WinUI 3: Modern look, Microsoft's future. |
| **Creative/Media** | **Qt** | WPF | Dear ImGui | Qt: Industry standard (Maya, Krita, OBS). WPF: Strong for 2D tools. |
| **Developer Tools** | **Electron** | Dear ImGui | Qt | Electron: VS Code changed everything. ImGui: Profilers/debuggers. |
| **Data Viz/Scientific** | **WPF** | Qt | Electron | WPF: SciChart, LiveCharts, OxyPlot. Qt: VTK, QCustomPlot. Electron: D3/Plotly. |
| **Utility/System** | **Win32** | WinForms | Tauri | Win32: Minimal footprint. WinForms: Fast development. Tauri: Modern + lightweight. |
| **Kiosk/Embedded** | **Qt** | WPF | Flutter | Qt: Embedded standard. WPF: Windows kiosk proven. Flutter: Beautiful touch UIs. |

---

## Best for Long-Term Maintainability

Frameworks ranked by longevity signals:

| Rank | Framework | Longevity Assessment | Risk Level |
|------|-----------|---------------------|------------|
| 1 | **Win32 API** | Will exist as long as Windows exists. Indefinite support. | Minimal |
| 2 | **WPF** | Microsoft committed to .NET LTS. Massive installed base prevents abandonment. | Low |
| 3 | **Qt** | 30+ year track record. Dual revenue (open source + commercial). Qt Group publicly traded. | Low |
| 4 | **WinForms** | In .NET LTS. Microsoft won't break millions of existing apps. Maintenance mode but stable. | Low |
| 5 | **Electron** | OpenJS Foundation stewardship. VS Code dependency ensures Chromium investment continues. | Low |
| 6 | **WinUI 3** | Microsoft's stated direction. Backed by Windows team. But younger = less proven. | Low-Medium |
| 7 | **Tauri** | Growing fast but younger. Community-driven foundation. Less corporate lock-in risk. | Medium |
| 8 | **Avalonia** | Strong trajectory, JetBrains adoption is a strong signal. Smaller company than alternatives. | Medium |
| 9 | **Flutter** | Google has a history of abandoning projects. But massive investment and community mitigate risk. | Medium |
| 10 | **.NET MAUI** | Microsoft has killed Xamarin predecessors before. MAUI is the current attempt. | Medium |

---

## Frameworks to Avoid (and When)

| Framework | Avoid When... | But Use When... |
|-----------|---------------|-----------------|
| **MFC** | Starting any new project. It's 1992 technology. | Maintaining existing MFC codebase with no migration budget. |
| **WinForms** | Building modern-looking consumer apps. GDI+ rendering is dated. | Quick internal tools where aesthetics don't matter. |
| **React Native Windows** | Building complex desktop apps. Desktop support is secondary to mobile. | Already have a React Native mobile app and need basic Windows support. |
| **Electron** | Building system utilities (150MB for a tray app). Memory-constrained environments. | Cross-platform apps where web ecosystem access matters more than footprint. |
| **Dear ImGui** | Building consumer-facing apps. No accessibility, no native look. | Building developer/internal tools where function > form. |
| **.NET MAUI** | Windows-only apps (just use WPF). Complex desktop UIs (WPF is more capable). | Genuinely need Windows + macOS + iOS + Android from one codebase. |
| **GTK** | Windows-first apps. GTK's Windows support is second-class. | Linux-first apps that also need basic Windows support. |
| **Uno Platform** | Simple single-platform apps. | Need to target every platform including WebAssembly from C#/XAML. |

---

## "If I Could Only Pick One" Recommendation

### For .NET Teams: **WPF**

Despite being 18 years old, WPF remains the most complete, most capable, and most ecosystem-rich desktop framework for Windows. The data binding is unmatched, the control vendor ecosystem is enormous, and it handles everything from simple utilities to complex trading terminals. If WinUI 3 fully matures and matches WPF's ecosystem, it may eventually overtake it -- but today, WPF is still the safer bet.

### For C++ Teams: **Qt**

Nothing else comes close for C++ desktop development. 30 years of maturity, cross-platform, GPU-accelerated, and used by the most demanding applications in the world (Maya, VLC, OBS, embedded automotive). The LGPL license makes it free for most use cases.

### For Web Teams: **Tauri**

In 2025-2026, Tauri has matured to the point where it's the recommended choice over Electron for new projects unless you specifically need Electron's Node.js ecosystem. 10-20x smaller apps, 3-5x less memory, and the Rust backend is more secure than Node.js.

### For Cross-Platform Teams: **Flutter** or **Avalonia**

- **Flutter** if you're okay with Dart and want the most polished cross-platform experience
- **Avalonia** if your team is .NET and you want WPF-like development everywhere

### The Universal Answer:

If forced to pick exactly one framework for any project type: **Qt**. It handles real-time, enterprise, creative, dev tools, utilities, embedded, and scientific apps. It's cross-platform, GPU-accelerated, has no GC, and has 30 years of proven reliability. The learning curve is steep and licensing can be complex, but nothing matches its versatility.

---

## Framework Trajectory (Where Things Are Heading)

| Framework | Trajectory | 2026-2028 Outlook |
|-----------|-----------|-------------------|
| **WPF** | Stable plateau | Will remain relevant for 10+ years but won't gain major features |
| **WinForms** | Slow decline | Maintained but declining in new projects |
| **WinUI 3** | Rising | Will gain ecosystem parity with WPF within 2-3 years |
| **.NET MAUI** | Stabilizing | Improving rapidly, but adoption slower than hoped |
| **Electron** | Mature plateau | Dominant but Tauri is taking new-project share |
| **Tauri** | Rising fast | v2 with mobile support positions it as Electron's successor |
| **Qt** | Stable leader | Continues to dominate C++ and embedded |
| **Avalonia** | Rising | Becoming the default cross-platform .NET choice |
| **Flutter** | Expanding | Desktop maturing, but Google commitment questions linger |
| **Dear ImGui** | Stable niche | Will remain the standard for tool/debug UIs |
| **Blazor Hybrid** | Growing | Compelling for web-to-desktop migration |
| **React Native Win** | Uncertain | Microsoft's commitment level unclear |
| **GTK** | Stable (Linux) | Unlikely to gain significant Windows traction |
| **Uno Platform** | Niche growing | Good for maximum-reach C# apps |
| **Win32 API** | Eternal | Will outlive every framework on this list |
| **MFC** | Legacy decline | Only for maintaining existing codebases |

---

*For detailed analysis, start with the [GUIDE](GUIDE.md) or dive into specific [Framework Profiles](frameworks/) and [Project-Type Guides](project-types/).*
