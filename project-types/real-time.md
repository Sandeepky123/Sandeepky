# Real-Time Applications

> Audio/video processing, trading terminals, gaming tools, IoT dashboards, live data feeds

---

## What Defines "Real-Time" in Desktop UI?

Real-time desktop applications must process and display data with strict latency constraints. Unlike web servers where "real-time" means sub-second, desktop RT means:

- **Soft real-time**: UI updates at consistent frame rates (60fps = 16.67ms frame budget, 120fps = 8.33ms)
- **Hard real-time**: Processing deadlines that must never be missed (audio buffers, control systems)
- **Streaming real-time**: Continuous data ingestion and visualization (trading, IoT, telemetry)

The key challenge is that your UI framework must not introduce latency between data arrival and visual update.

---

## Key Technical Requirements

| Requirement | Why It Matters |
|-------------|---------------|
| **Low render latency** | Data must appear on screen within 1-2 frames of arrival |
| **Predictable frame timing** | No GC pauses, no layout storms, no surprise reflows |
| **Efficient data binding** | Updating 10,000+ data points per second without UI thread starvation |
| **GPU acceleration** | Hardware-accelerated rendering for charts, waveforms, video |
| **Thread separation** | Data processing on background threads, rendering on dedicated GPU thread |
| **Low memory churn** | Minimize allocations to avoid garbage collection pauses |
| **Direct hardware access** | WASAPI/ASIO for audio, Media Foundation for video, DirectX for graphics |

---

## Rendering Pipeline Analysis

### Retained-Mode Frameworks (WPF, WinUI 3, Avalonia, Flutter)

```
Data Change → Property Notification → Layout Pass → Render Pass → GPU Composite → Display
```

- **Pros**: Automatic dirty-region tracking, efficient partial updates
- **Cons**: Layout recalculation can be expensive; GC pauses in .NET/Dart
- **RT suitability**: Good for dashboards and trading UIs; careful optimization needed for 120fps+

### Immediate-Mode (Dear ImGui)

```
Input Poll → App Logic → Draw Commands → GPU Render → Display
```

- **Pros**: Zero retained state overhead, entire UI redrawn every frame, no stale state bugs
- **Cons**: CPU cost scales with visible widget count; no built-in layout engine
- **RT suitability**: Excellent for tool overlays, profilers, engine editors

### Web-Based (Electron, Tauri, Blazor Hybrid)

```
Data → JS/WASM → DOM Update → Style Calc → Layout → Paint → Composite → Display
```

- **Pros**: Rich visualization libraries (D3, WebGL, Canvas)
- **Cons**: DOM/CSS pipeline adds latency; JS GC pauses; multi-process overhead in Electron
- **RT suitability**: Fair for dashboards; Poor for sub-16ms requirements

### Native/Direct (Win32, Qt Widgets)

```
Data → Direct Draw Calls (GDI/DirectX/QPainter) → Display
```

- **Pros**: Minimal overhead, direct hardware access, predictable timing
- **Cons**: More manual work, no automatic layout
- **RT suitability**: Excellent for all RT scenarios

---

## Sub-Category Analysis

### Audio Applications (DAWs, Audio Editors, Music Production)

**Critical requirements:**
- Audio buffer processing at 44.1/48/96/192 kHz sample rates
- Buffer sizes as low as 64 samples (~1.3ms at 48kHz) for live monitoring
- WASAPI Exclusive Mode or ASIO driver access
- Waveform/spectrum visualization at 60fps+
- Plugin hosting (VST3, CLAP) with strict timing guarantees

**Best frameworks:**
1. **Qt + C++**: JUCE (the audio framework) uses Qt-compatible patterns. Direct WASAPI/ASIO access. No GC. Ardour, Audacity (uses wxWidgets but Qt is superior).
2. **Win32 + DirectX**: Maximum control. Reaper's UI is largely custom Win32.
3. **Dear ImGui**: For audio tool/plugin UIs. Lightweight, embeddable in audio host processes.
4. **WPF**: NAudio library for audio I/O. Good for audio dashboards but GC pauses can cause glitches in processing threads (keep audio on native threads).

**Avoid**: Electron (latency), React Native Windows (bridge overhead), WinForms (GDI+ too slow for waveforms).

### Video Applications (Players, Editors, Streaming Tools)

**Critical requirements:**
- Hardware-accelerated video decode (DXVA2, D3D11VA, NVDEC)
- Frame-accurate playback and scrubbing
- GPU-based video effects and compositing
- Low-latency preview (< 2 frames)
- Large timeline UIs with thousands of clips

**Best frameworks:**
1. **Qt**: VLC, OBS Studio, Shotcut all use Qt. Excellent Media Foundation / FFmpeg integration. QML for smooth timeline UIs.
2. **Win32 + DirectX**: Direct Media Foundation / DirectShow access. Maximum decode performance.
3. **WPF**: MediaElement for basic playback; custom D3DImage for advanced. Good timeline UI controls.
4. **Electron**: Video.js, FFmpeg.wasm for simpler tools. Clipchamp (now Microsoft) started as web-based.

### Trading Terminals

**Critical requirements:**
- Tick-to-render latency < 10ms
- Data grids updating 10,000+ cells/second
- Multiple chart windows with real-time candlestick/order book updates
- Memory-mapped data feeds, FIX protocol integration
- 12+ hour runtime stability (no memory leaks, no GC degradation)

**Best frameworks:**
1. **WPF**: Bloomberg Terminal (parts), many prop trading firms use WPF. Virtualized data grids from DevExpress/Syncfusion handle massive datasets. SciChart for real-time financial charts.
2. **Qt**: Used by some trading firms for ultra-low-latency UIs. No GC = predictable performance over 12+ hours.
3. **Win32 + DirectX**: Some HFT firms use custom Win32 UIs for absolute minimum latency.
4. **Avalonia**: Cross-platform alternative to WPF. LiveCharts2 for charting.

**Avoid**: Electron (memory bloat over long sessions), .NET MAUI (abstraction overhead).

### IoT Dashboards

**Critical requirements:**
- MQTT/WebSocket/AMQP data ingestion
- Chart update frequency 1-30 Hz
- Running on lower-spec hardware (industrial PCs, tablets)
- 24/7 unattended operation
- Touch-friendly UI

**Best frameworks:**
1. **Qt**: Industry standard for IoT/embedded UIs. Qt for MCUs for resource-constrained devices. MQTT library built-in.
2. **WPF**: Good for Windows-based IoT dashboards. SignalR for real-time data.
3. **Tauri**: Lightweight, web-based dashboards with Rust backend for data processing. Low resource usage.
4. **Flutter**: Beautiful touch-first dashboards. mqtt_client package.
5. **Electron**: Rich web visualization libraries, but heavy for constrained hardware.

### Gaming Tools (Overlays, Mods, Companion Apps)

**Critical requirements:**
- Transparent overlay rendering on top of games
- DirectX/Vulkan interop
- Minimal input latency impact
- Low CPU/GPU overhead (game needs the resources)
- Hook into game processes

**Best frameworks:**
1. **Dear ImGui**: The standard for game overlays and debug tools. Renders directly in the game's render loop. Used by virtually every game engine internally.
2. **Win32 + DirectX**: Direct overlay creation, transparent windows, minimal overhead.
3. **Qt**: For standalone companion apps (not overlays). Good for map tools, build planners.
4. **WPF**: AllowsTransparency for overlay-style windows. Higher overhead than ImGui.

---

## RT Framework Ranking

| Rank | Framework | RT Score (1-10) | Best RT Sub-Category | Key Strength | Key Limitation |
|------|-----------|----------------|---------------------|--------------|----------------|
| 1 | **Qt (C++)** | 9.5 | All RT categories | No GC, GPU pipeline, proven in broadcast/industrial | Commercial license cost |
| 2 | **Dear ImGui** | 9.0 | Gaming tools, profilers | Zero-overhead immediate mode | Not a full app framework |
| 3 | **Win32 + DirectX** | 9.0 | Audio, video, HFT | Absolute minimum latency | Massive development effort |
| 4 | **WPF** | 7.0 | Trading, dashboards | Composition thread, rich data binding | GC pauses under extreme load |
| 5 | **Avalonia** | 6.5 | Cross-platform dashboards | Skia rendering, render thread | Younger ecosystem |
| 6 | **Flutter** | 6.0 | IoT dashboards | Smooth 60fps animations | Dart GC, limited native interop |
| 7 | **WinUI 3** | 6.0 | Modern dashboards | DirectX composition | Still maturing |
| 8 | **Tauri** | 5.5 | IoT dashboards | Rust backend for data processing | WebView rendering pipeline |
| 9 | **Electron** | 4.5 | Web-tech dashboards | WebGL, Canvas, rich viz libs | Memory heavy, Chromium overhead |
| 10 | **GTK** | 4.5 | Linux-first dashboards | Cairo/Vulkan rendering | Windows is second-class |
| 11 | **WinForms** | 3.0 | Simple data displays | Simple, fast startup | GDI+ can't do 60fps easily |
| 12 | **Blazor Hybrid** | 3.0 | None specifically | Web UI skills reuse | WebView latency |
| 13 | **.NET MAUI** | 3.0 | None specifically | Cross-platform | Abstraction overhead |
| 14 | **MFC** | 3.0 | Legacy RT systems | Low overhead | Dated, minimal GPU support |
| 15 | **Uno Platform** | 2.5 | None specifically | Code sharing | Performance overhead |
| 16 | **RN Windows** | 2.0 | None specifically | N/A | JS bridge kills RT perf |

---

## Key Takeaways

1. **If you need true real-time** (audio, video, HFT): Use **C++ (Qt or Win32)**. No garbage collector, direct hardware access, proven in production.

2. **If you need real-time dashboards** (trading, IoT): **WPF** is battle-tested for .NET teams. **Qt** for C++ teams. Both handle 10K+ updates/second.

3. **If you need gaming tool overlays**: **Dear ImGui** is the only serious choice. It's what the industry uses.

4. **If you need cross-platform RT dashboards**: **Avalonia** (C#) or **Qt** (C++/Python) are your best options.

5. **Web-based frameworks (Electron, Tauri, Blazor)** are generally **not recommended** for strict RT requirements, but can work for relaxed "live dashboard" scenarios (1-10 Hz update rates).

---

*See also: [Comparison Tables](../comparisons/comparison-tables.md) | [Decision Flowcharts](../decision-guides/decision-flowcharts.md) | [Best Picks](../best-picks.md)*
