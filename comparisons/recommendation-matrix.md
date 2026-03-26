# Project-Type Recommendation Matrix

> Which framework is best for your specific type of project?
> Ratings: **Excellent** | **Good** | **Fair** | **Poor** | **Not Recommended**

---

## The Matrix

| Framework | Real-Time (RT) | Enterprise / LOB | Creative / Media | Dev Tools | Data Viz / Scientific | Utility / System | Kiosk / Embedded |
|-----------|---------------|-------------------|-----------------|-----------|----------------------|-------------------|-----------------|
| **WPF** | Good | Excellent | Good | Good | Excellent | Good | Good |
| **WinForms** | Poor | Good | Poor | Fair | Fair | Excellent | Fair |
| **WinUI 3** | Good | Good | Good | Fair | Good | Fair | Good |
| **.NET MAUI** | Fair | Good | Fair | Poor | Fair | Poor | Fair |
| **Electron** | Fair | Good | Fair | Excellent | Good | Poor | Fair |
| **Tauri** | Fair | Good | Fair | Good | Good | Good | Good |
| **Qt** | Excellent | Good | Excellent | Good | Excellent | Excellent | Excellent |
| **Avalonia** | Good | Good | Good | Good | Good | Good | Good |
| **Flutter Win** | Good | Fair | Fair | Fair | Fair | Poor | Good |
| **Uno Platform** | Fair | Good | Fair | Fair | Fair | Poor | Fair |
| **RN Windows** | Poor | Fair | Poor | Fair | Poor | Poor | Poor |
| **GTK** | Fair | Fair | Fair | Fair | Good | Good | Fair |
| **Dear ImGui** | Excellent | Not Recommended | Good | Excellent | Good | Fair | Not Recommended |
| **Blazor Hybrid** | Poor | Good | Poor | Fair | Fair | Poor | Fair |
| **Win32 API** | Excellent | Poor | Fair | Good | Fair | Excellent | Good |
| **MFC** | Fair | Fair | Poor | Fair | Fair | Good | Fair |

---

## Detailed Rationale by Project Category

### Real-Time Applications
*Audio/video processing, trading terminals, gaming tools, IoT dashboards*

**Top Picks:**
| Rank | Framework | Why |
|------|-----------|-----|
| 1 | **Qt (C++ / QML)** | Sub-millisecond render latency, direct GPU pipeline access, battle-tested in broadcast/audio (VLC, OBS). Scene graph in Qt Quick designed for 60fps+. No GC pauses. |
| 2 | **Dear ImGui** | Immediate-mode = zero retained state overhead. Redraws at GPU refresh rate. Ideal for game engine tools, profilers, overlays. Requires host render loop. |
| 3 | **Win32 API / DirectX** | Zero abstraction overhead. Direct access to WASAPI (audio), Media Foundation (video), DirectX (rendering). Maximum control over frame timing. |
| 4 | **WPF** | Composition thread separate from UI thread enables smooth animations. Good for trading dashboards with virtualized data grids. GC pauses can cause hiccups in extreme RT scenarios. |
| 5 | **Avalonia** | Skia rendering is fast. Separate render thread. Good for cross-platform RT dashboards. |

**Avoid:** WinForms (GDI+ can't sustain 60fps), React Native Windows (JS bridge latency), Blazor Hybrid (WebView overhead).

---

### Enterprise / Line-of-Business
*Data entry forms, CRUD apps, reporting, role-based dashboards, AD/Entra integration*

**Top Picks:**
| Rank | Framework | Why |
|------|-----------|-----|
| 1 | **WPF** | Gold standard for .NET enterprise apps. Mature data binding, MVVM, rich third-party control ecosystems (DevExpress, Telerik, Syncfusion). Excellent printing/reporting. |
| 2 | **WinUI 3** | Microsoft's modern direction. Fluent Design, good for new enterprise apps targeting Windows 10/11. Growing control vendor support. |
| 3 | **Electron** | When you need cross-platform LOB or want to leverage web dev teams. Mature ecosystem. |
| 4 | **Blazor Hybrid** | Perfect for teams with existing ASP.NET/Blazor web apps wanting a desktop version with local data access. |
| 5 | **Tauri** | Lightweight alternative to Electron for web-tech LOB apps. |

**Avoid:** Dear ImGui (no forms/data-binding), Win32 API (too low-level for forms-heavy apps).

---

### Creative & Media Tools
*Photo/video editors, DAWs, 3D modeling, animation tools, design software*

**Top Picks:**
| Rank | Framework | Why |
|------|-----------|-----|
| 1 | **Qt** | Industry standard for creative tools. Custom canvas rendering, plugin architectures. Used by Maya, Substance, Krita, Shotcut. |
| 2 | **WPF** | Excellent canvas/drawing support, hardware-accelerated. Used in tools like Snagit. Good for 2D creative apps. |
| 3 | **Dear ImGui** | Perfect for in-engine editors, node-based UIs, property inspectors. Used by virtually every game engine's internal tooling. |
| 4 | **Win32 + DirectX** | Maximum control for custom rendering pipelines. Photoshop uses this approach at its core. |
| 5 | **Avalonia** | Growing Skia-based rendering makes custom drawing easy. Cross-platform creative tools. |

**Avoid:** WinForms (poor custom rendering), .NET MAUI (abstraction too high), React Native Windows (wrong paradigm).

---

### Developer Tools
*IDEs, code editors, debuggers, profilers, terminal emulators, API clients*

**Top Picks:**
| Rank | Framework | Why |
|------|-----------|-----|
| 1 | **Electron** | VS Code, Postman, GitHub Desktop, Insomnia. Unmatched web ecosystem for text rendering, syntax highlighting, extensions. |
| 2 | **Dear ImGui** | Perfect for profilers, debuggers, engine tools. RenderDoc, many game profilers use it. |
| 3 | **Qt** | Qt Creator itself is built with Qt. Excellent for native-performance dev tools. |
| 4 | **WPF** | Parts of Visual Studio, LINQPad, dnSpy. Rich text rendering and extensibility. |
| 5 | **Tauri** | Lighter alternative to Electron for dev tools. Growing adoption. |

**Avoid:** .NET MAUI (wrong abstraction level), MFC (too dated).

---

### Data Visualization & Scientific
*Charts, graphs, 3D plotting, scientific instruments, data exploration*

**Top Picks:**
| Rank | Framework | Why |
|------|-----------|-----|
| 1 | **WPF** | Excellent charting libraries (LiveCharts2, OxyPlot, SciChart, Syncfusion). Hardware-accelerated rendering for large datasets. |
| 2 | **Qt** | QCustomPlot, QChart, VTK integration. Handles massive datasets. Used in scientific instruments, SCADA systems. |
| 3 | **Electron** | D3.js, Chart.js, Plotly.js, Three.js - the web has the richest visualization ecosystem anywhere. |
| 4 | **Dear ImGui** | ImPlot library for real-time plotting. Excellent for streaming data visualization. |
| 5 | **Avalonia** | LiveCharts2 support, ScottPlot. Cross-platform data apps. |

**Avoid:** React Native Windows (limited charting), MFC (no modern charting).

---

### Utility & System Tools
*System tray apps, file managers, clipboard managers, shell extensions, admin tools*

**Top Picks:**
| Rank | Framework | Why |
|------|-----------|-----|
| 1 | **Win32 API** | Minimal footprint, direct shell integration, system tray native support. PowerToys uses this. |
| 2 | **WinForms** | Quick to build, tiny footprint, native system tray support, NotifyIcon built-in. Perfect for simple utilities. |
| 3 | **Qt** | QSystemTrayIcon, cross-platform utilities, small footprint. |
| 4 | **Tauri** | System tray support, tiny bundle, cross-platform. Great for modern lightweight utilities. |
| 5 | **WPF** | More capable than WinForms for complex utilities. Good system tray via Hardcodet.NotifyIcon. |

**Avoid:** Electron (150MB+ for a tray app is absurd), .NET MAUI (no system tray support), Uno Platform (too heavy).

---

### Kiosk & Embedded Windows
*Touch screens, point-of-sale, digital signage, industrial HMIs, info terminals*

**Top Picks:**
| Rank | Framework | Why |
|------|-----------|-----|
| 1 | **Qt** | Industry standard for embedded UIs. Qt for MCUs, excellent touch support, kiosk mode built-in. Used in automotive HMIs, ATMs, medical devices. |
| 2 | **WPF** | Touch support, fullscreen kiosk mode, smooth animations. Used in many retail/POS systems. |
| 3 | **WinUI 3** | Modern touch-first design, Fluent animations. Good for Windows 10/11 kiosks. |
| 4 | **Flutter Windows** | Designed for touch-first UIs. Beautiful animations. Growing kiosk adoption. |
| 5 | **Tauri** | Lightweight, fullscreen web UI, good touch support via web standards. |

**Avoid:** Dear ImGui (no touch/accessibility), React Native Windows (immature for kiosk), MFC (dated UI).

---

## Quick Decision Table

*"I'm building a ____ and my team knows ____"*

| Your Team's Stack | Real-Time | Enterprise | Creative | Dev Tools | Utility |
|-------------------|-----------|------------|----------|-----------|---------|
| **C# / .NET** | WPF or Avalonia | WPF or WinUI 3 | WPF | WPF | WinForms |
| **C++** | Qt or Win32 | Qt | Qt | Qt or ImGui | Win32 |
| **JavaScript/TS** | Electron (w/ WebGL) | Electron or Tauri | Electron | Electron | Tauri |
| **Dart** | Flutter | Flutter (if simple) | Flutter | Flutter | Not ideal |
| **Python** | PyQt/PySide | PyQt/PySide | PyQt/PySide | PyQt | PyQt |
| **Rust** | Tauri + WebGL | Tauri | Tauri | Tauri | Tauri |

---

For detailed analysis of each project type, see the [Project-Type Guides](../project-types/).
For framework deep dives, see the [Framework Profiles](../frameworks/).
