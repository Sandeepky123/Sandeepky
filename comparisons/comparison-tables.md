# Framework Comparison Tables

> Quick-scan reference tables for comparing all 16 frameworks across key dimensions.
> For detailed analysis, see individual [Framework Profiles](../frameworks/).

---

## Table 1: Language & Rendering

| Framework | Primary Language | UI Markup | Rendering Engine | GPU Accelerated | Native Controls |
|-----------|-----------------|-----------|-----------------|-----------------|-----------------|
| **WPF** | C# | XAML | DirectX (MilCore) | Yes | No (custom-drawn) |
| **WinForms** | C# | Designer/Code | GDI/GDI+ | No | Yes (Win32 wrapped) |
| **WinUI 3** | C# | XAML | DirectX (Composition) | Yes | No (custom-composed) |
| **.NET MAUI** | C# | XAML | Platform-native (WinUI 3 on Windows) | Yes (via WinUI) | Platform-native |
| **Electron** | JS/TS | HTML/CSS | Chromium (Skia + GPU) | Yes | No (web rendering) |
| **Tauri** | Rust + JS/TS | HTML/CSS | WebView2 (system) | Yes | No (web rendering) |
| **Qt** | C++ / Python | QML / Widgets | Custom (QPainter / RHI) | Yes (Qt Quick) | Optional (Widgets mode) |
| **Avalonia** | C# | AXAML | Skia / Direct2D | Yes | No (custom-drawn) |
| **Flutter Windows** | Dart | Widget code | Skia / Impeller | Yes | No (custom-drawn) |
| **Uno Platform** | C# | XAML | WinUI 3 (Win) / Skia (other) | Yes | Platform-dependent |
| **React Native Win** | JS/TS | JSX | Native XAML controls | Yes (via WinUI) | Yes |
| **GTK** | C / C++ / Python | XML (Glade) / Code | Cairo / Vulkan (GSK) | Partial (GTK 4) | Themed custom |
| **Dear ImGui** | C++ | Code-only | DirectX/OpenGL/Vulkan | Yes | No (immediate-mode) |
| **Blazor Hybrid** | C# | Razor/HTML/CSS | WebView2 | Yes | No (web rendering) |
| **Win32 API** | C/C++ | Resource scripts | GDI/Direct2D/DirectX | Manual | Yes (native) |
| **MFC** | C++ | Resource scripts | GDI/GDI+ | No (default) | Yes (Win32 wrapped) |

---

## Table 2: Performance Comparison

| Framework | Cold Startup | Memory Baseline (Hello World) | 60fps+ Capable | Threading Model | Garbage Collection |
|-----------|-------------|-------------------------------|----------------|-----------------|-------------------|
| **WPF** | ~1-2s | ~50-80 MB | Yes (with care) | STA UI thread + background | .NET GC |
| **WinForms** | ~0.5-1s | ~25-40 MB | Limited | STA UI thread | .NET GC |
| **WinUI 3** | ~1-2s | ~60-90 MB | Yes | STA + composition thread | .NET GC |
| **.NET MAUI** | ~1.5-3s | ~80-120 MB | Yes (via WinUI) | STA + async | .NET GC |
| **Electron** | ~2-5s | ~150-300 MB | Yes (Chromium) | Multi-process (main + renderer) | V8 GC |
| **Tauri** | ~0.5-1.5s | ~30-80 MB | Yes (WebView2) | Multi-thread Rust + WebView | Rust (no GC) + JS GC |
| **Qt** | ~0.5-1s | ~20-50 MB | Yes (Qt Quick) | Flexible multi-thread | Manual / Smart ptrs |
| **Avalonia** | ~1-2s | ~50-80 MB | Yes | STA UI + render thread | .NET GC |
| **Flutter Windows** | ~1-2s | ~60-100 MB | Yes (designed for it) | Dart isolates + GPU thread | Dart GC |
| **Uno Platform** | ~1.5-3s | ~70-110 MB | Yes | Platform-dependent | .NET GC |
| **React Native Win** | ~2-4s | ~100-180 MB | Possible (native) | JS thread + UI thread | JS GC + .NET GC |
| **GTK** | ~0.5-1s | ~20-40 MB | Partial (GTK 4) | GLib main loop | Manual / GObject ref |
| **Dear ImGui** | ~instant* | ~5-15 MB* | Yes (designed for it) | App-controlled | Manual |
| **Blazor Hybrid** | ~1.5-3s | ~80-130 MB | Limited | WebView2 + .NET | .NET GC + JS GC |
| **Win32 API** | ~instant | ~2-10 MB | Yes (manual) | Full control | Manual |
| **MFC** | ~0.3-0.8s | ~10-25 MB | Limited | MFC thread classes | Manual |

*Dear ImGui numbers depend entirely on the host application/renderer.

---

## Table 3: Ecosystem & Maturity

| Framework | First Release | Latest Stable | License | GitHub Stars (approx) | Corporate Backer | LTS / Active Support |
|-----------|--------------|---------------|---------|----------------------|------------------|---------------------|
| **WPF** | 2006 | .NET 9 (2024) | MIT | ~7k | Microsoft | Yes (.NET LTS) |
| **WinForms** | 2002 | .NET 9 (2024) | MIT | ~4k | Microsoft | Yes (maintenance) |
| **WinUI 3** | 2022 (GA) | 1.6 (2024) | MIT | ~6k | Microsoft | Yes (active) |
| **.NET MAUI** | 2022 | .NET 9 (2024) | MIT | ~22k | Microsoft | Yes (.NET LTS) |
| **Electron** | 2014 | 33.x (2025) | MIT | ~115k | OpenJS Foundation | Yes (active) |
| **Tauri** | 2022 (v1) | 2.x (2024) | MIT/Apache 2.0 | ~88k | Tauri Foundation | Yes (active) |
| **Qt** | 1995 | 6.8 (2024) | LGPL/GPL/Commercial | ~3k (qtbase) | Qt Group (Digia) | Yes (LTS releases) |
| **Avalonia** | 2020 (v0.10) | 11.x (2024) | MIT | ~26k | AvaloniaUI Ltd | Yes (active) |
| **Flutter** | 2018 (mobile) | 3.27 (2025) | BSD 3-Clause | ~167k | Google | Yes (active) |
| **Uno Platform** | 2018 | 5.x (2024) | Apache 2.0 | ~9k | Nventive | Yes (active) |
| **React Native Win** | 2019 | 0.76 (2024) | MIT | ~16k | Microsoft | Yes (active) |
| **GTK** | 1998 | 4.16 (2024) | LGPL 2.1 | ~1k (gtk mirror) | GNOME Foundation | Yes (active) |
| **Dear ImGui** | 2014 | 1.91 (2024) | MIT | ~62k | Community | Community-driven |
| **Blazor Hybrid** | 2022 | .NET 9 (2024) | MIT | (part of .NET) | Microsoft | Yes (.NET LTS) |
| **Win32 API** | 1985 | Windows 11 SDK | Proprietary (SDK free) | N/A | Microsoft | Indefinite |
| **MFC** | 1992 | VS 2022 (v14.x) | VS License | N/A | Microsoft | Maintenance only |

---

## Table 4: Platform Reach

| Framework | Windows | macOS | Linux | Web (WASM) | iOS | Android |
|-----------|---------|-------|-------|------------|-----|---------|
| **WPF** | Yes | No | No | No | No | No |
| **WinForms** | Yes | No | No | No | No | No |
| **WinUI 3** | Yes (10+) | No | No | No | No | No |
| **.NET MAUI** | Yes | Yes | No* | No | Yes | Yes |
| **Electron** | Yes | Yes | Yes | No | No | No |
| **Tauri** | Yes | Yes | Yes | No | Yes (v2) | Yes (v2) |
| **Qt** | Yes | Yes | Yes | Yes (partial) | Yes | Yes |
| **Avalonia** | Yes | Yes | Yes | Yes (preview) | Yes | Yes |
| **Flutter** | Yes | Yes | Yes | Yes | Yes | Yes |
| **Uno Platform** | Yes | Yes | Yes | Yes | Yes | Yes |
| **React Native Win** | Yes | Yes (macOS) | No | No (React for web) | Yes | Yes |
| **GTK** | Yes* | Yes* | Yes | No | No | No |
| **Dear ImGui** | Yes | Yes | Yes | Yes (Emscripten) | No | No |
| **Blazor Hybrid** | Yes | Yes | No | Yes (Blazor WASM) | Yes | Yes |
| **Win32 API** | Yes | No | No | No | No | No |
| **MFC** | Yes | No | No | No | No | No |

*Notes: .NET MAUI has community Linux support via Avalonia/Uno. GTK Windows/macOS support is functional but secondary to Linux.

---

## Table 5: Distribution & App Size

| Framework | Typical App Size (Release) | Self-Contained Option | MSIX Support | Auto-Update Built-in | Portable Mode |
|-----------|---------------------------|----------------------|--------------|---------------------|---------------|
| **WPF** | 5-15 MB (FDD) / 60-80 MB (SCD) | Yes (.NET publish) | Yes | No (use Squirrel, etc.) | Yes |
| **WinForms** | 3-10 MB (FDD) / 50-70 MB (SCD) | Yes | Yes | No | Yes |
| **WinUI 3** | 10-20 MB + runtime | Yes (with runtime) | Yes (preferred) | No | Limited |
| **.NET MAUI** | 15-30 MB + runtime | Yes | Yes | No | No |
| **Electron** | 150-250 MB | Always (ships Chromium) | Yes | Yes (electron-updater) | Yes |
| **Tauri** | 3-10 MB | Yes (system WebView) | Yes | Yes (built-in updater) | Yes |
| **Qt** | 15-40 MB (with DLLs) | Yes (windeployqt) | Yes | Yes (Qt Installer FW) | Yes |
| **Avalonia** | 10-25 MB (SCD) | Yes | Yes | No (use Velopack, etc.) | Yes |
| **Flutter Windows** | 15-30 MB | Yes (always ships engine) | Yes | No (use msix package) | Yes |
| **Uno Platform** | 10-30 MB | Yes | Yes | No | Platform-dependent |
| **React Native Win** | 20-50 MB | Yes | Yes | No | No |
| **GTK** | 20-40 MB (with DLLs) | Yes (bundle DLLs) | No (typically) | No | Yes (MSYS2) |
| **Dear ImGui** | 1-5 MB* | Yes (native) | No (typically) | No | Yes |
| **Blazor Hybrid** | 15-30 MB | Yes | Yes | No | No |
| **Win32 API** | 0.1-2 MB | Yes (native) | Yes | No | Yes |
| **MFC** | 2-10 MB | Yes (static link) | Yes | No | Yes |

*Dear ImGui size depends on the host application and renderer backend.

---

## Table 6: Developer Experience Ratings

| Framework | Learning Curve (1=Easy, 5=Hard) | Hot Reload | Visual Designer | Docs Quality (1-5) | Debugging DX (1-5) |
|-----------|-------------------------------|------------|-----------------|--------------------|--------------------|
| **WPF** | 3 | XAML Hot Reload | VS Designer | 5 | 5 |
| **WinForms** | 1 | No | VS Designer (excellent) | 4 | 5 |
| **WinUI 3** | 3 | XAML Hot Reload | VS Designer (basic) | 3 | 4 |
| **.NET MAUI** | 3 | XAML Hot Reload | No (community) | 3 | 4 |
| **Electron** | 2 | Webpack/Vite HMR | Chrome DevTools | 4 | 4 |
| **Tauri** | 3 | Vite HMR (frontend) | Chrome DevTools | 4 | 3 |
| **Qt** | 4 | QML Preview (limited) | Qt Designer / Qt Creator | 5 | 5 |
| **Avalonia** | 3 | AXAML Hot Reload | Avalonia Preview (VS ext) | 3 | 4 |
| **Flutter Windows** | 2 | Hot Reload (excellent) | No | 5 | 4 |
| **Uno Platform** | 3 | XAML Hot Reload | No | 3 | 3 |
| **React Native Win** | 3 | Fast Refresh | No | 3 | 3 |
| **GTK** | 3 | No | Glade / Cambalache | 3 | 3 |
| **Dear ImGui** | 2* | Instant (immediate mode) | No | 3 | 4 |
| **Blazor Hybrid** | 2 | .NET Hot Reload | No | 4 | 4 |
| **Win32 API** | 5 | No | Resource Editor (VS) | 4 (MSDN) | 5 (VS native) |
| **MFC** | 4 | No | Resource Editor | 3 (dated) | 5 (VS native) |

*Dear ImGui is easy to learn but requires existing graphics programming knowledge.

---

## Table 7: Accessibility Support

| Framework | Screen Reader (Narrator/NVDA) | High Contrast | Keyboard Nav | UI Automation |
|-----------|-------------------------------|---------------|--------------|---------------|
| **WPF** | Excellent | Excellent | Excellent | Full (UIA) |
| **WinForms** | Good | Good | Good | MSAA + UIA |
| **WinUI 3** | Excellent | Excellent | Excellent | Full (UIA) |
| **.NET MAUI** | Good (via platform) | Good | Good | Platform-native |
| **Electron** | Good (ARIA + Chromium) | Good (CSS) | Good (web standards) | Chromium UIA |
| **Tauri** | Good (ARIA + WebView2) | Good (CSS) | Good | WebView2 UIA |
| **Qt** | Good (QAccessible) | Good | Good | IAccessible2 |
| **Avalonia** | Fair (improving) | Good | Good | Partial UIA |
| **Flutter Windows** | Fair (improving) | Limited | Good | Custom (SemanticsNode) |
| **Uno Platform** | Good (via WinUI on Windows) | Good | Good | UIA (Windows) |
| **React Native Win** | Good (native XAML) | Good | Good | UIA |
| **GTK** | Fair (ATK/AT-SPI) | Limited on Windows | Good | ATK (not UIA) |
| **Dear ImGui** | None | None | Minimal | None |
| **Blazor Hybrid** | Good (ARIA + WebView2) | Good (CSS) | Good | WebView2 UIA |
| **Win32 API** | Excellent (manual) | Excellent (manual) | Full (manual) | Full (manual UIA) |
| **MFC** | Fair | Fair | Good | MSAA |

---

## How to Read These Tables

- **FDD** = Framework-Dependent Deployment (requires .NET runtime installed)
- **SCD** = Self-Contained Deployment (bundles runtime)
- **UIA** = UI Automation (Microsoft's accessibility framework)
- **MSAA** = Microsoft Active Accessibility (legacy)
- **STA** = Single-Threaded Apartment (COM threading model)
- **RHI** = Rendering Hardware Interface (Qt's abstraction over GPU APIs)

For detailed analysis of any framework, visit its [individual profile](../frameworks/).
For project-type specific recommendations, see the [Recommendation Matrix](recommendation-matrix.md).
