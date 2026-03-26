# Creative & Media Tools

> Photo/video editors, DAWs, 3D modeling, animation tools, design software, music production

---

## What Defines Creative/Media Apps?

Creative applications share common architectural needs:

- **Custom canvas rendering**: Not standard form controls -- custom drawing surfaces with zoom, pan, layers
- **Large file handling**: Images (100MP+), video (4K/8K), audio (multi-track sessions), 3D scenes
- **Plugin architectures**: VST3/CLAP (audio), OFX (video), custom plugin APIs
- **Undo/redo**: Deep undo stacks with memory-efficient state management
- **Non-destructive editing**: Adjustment layers, effect chains, node graphs
- **GPU acceleration**: Filters, effects, real-time preview, 3D rendering
- **Color management**: ICC profiles, wide gamut, HDR support
- **Custom input**: Pen/tablet pressure sensitivity (Wacom, Surface Pen), MIDI controllers

---

## Key Technical Requirements

| Requirement | Why |
|-------------|-----|
| **Custom rendering pipeline** | Standard widgets can't draw photo canvases or 3D viewports |
| **GPU compute (DirectX/Vulkan/OpenCL)** | Real-time filters, video effects, 3D rendering |
| **Low-latency input** | Pen/stylus must feel instant (<5ms input-to-display) |
| **Large memory management** | Multi-GB documents require careful allocation |
| **File format support** | PSD, RAW, EXR, ProRes, multi-format codecs |
| **Extensibility** | Plugin loading, scripting (Python/Lua), macro recording |
| **Multi-window/docking** | Tool palettes, floating panels, dockable layouts |

---

## Top Framework Recommendations

### 1. Qt (C++ / QML) -- Industry Standard

Qt dominates creative tools because:
- **QGraphicsView / Qt Quick Scene Graph**: Purpose-built for custom 2D canvas rendering
- **Direct GPU access**: OpenGL/Vulkan integration for 3D viewports and accelerated effects
- **Plugin system**: QPlugin with clean C++ ABI for loadable modules
- **Docking**: Advanced dock widget system (or use KDDockWidgets)
- **Proven**: Maya, Substance 3D, Krita, Shotcut, Blender (partially), Houdini use Qt

**Best for:** 3D tools, video editors, complex creative suites

### 2. WPF -- Strong for 2D Creative Tools

WPF's strengths for creative apps:
- **Canvas + DrawingVisual**: Hardware-accelerated 2D drawing
- **D3DImage**: Host DirectX content in WPF for 3D viewports or GPU effects
- **Ink Canvas**: Built-in pen/stylus support with pressure sensitivity
- **Adorner layer**: Overlays for selection handles, guides, rulers
- **AvalonDock**: Mature docking library for tool palettes

**Best for:** 2D image editors, diagram tools, vector graphics, screenshot/annotation tools (Snagit uses WPF)

### 3. Dear ImGui -- For Engine-Embedded Editors

When the creative tool IS the engine:
- **Node editors**: imnodes, imgui-node-editor libraries for node-based workflows
- **Property inspectors**: Instant property grids for any data type
- **Viewport integration**: Renders directly in your DirectX/OpenGL/Vulkan context
- **Used by**: Unity Editor (internal tools), Unreal (debug), custom game engines

**Best for:** Game engine editors, 3D tool UIs, node-based effect editors

### 4. Win32 + DirectX -- Maximum Control

For teams that need absolute control:
- Direct DirectX/Direct2D rendering pipeline
- Custom compositor for layers, blending modes
- Media Foundation for video decode/encode
- Adobe Photoshop core architecture (Win32 + custom rendering)

**Best for:** Performance-critical image/video processing tools where framework overhead is unacceptable

### 5. Avalonia UI -- Cross-Platform Creative

Emerging option for cross-platform creative tools:
- **Skia rendering**: Custom drawing via SkiaSharp is natural
- **Cross-platform**: Same creative tool on Windows, macOS, Linux
- **WPF-like**: Canvas, transformations, visual tree familiar to .NET developers
- **JetBrains adoption**: Validates the framework for complex UI

**Best for:** Cross-platform 2D creative tools, diagram editors

---

## Frameworks to Avoid for Creative Apps

| Framework | Why Not |
|-----------|---------|
| **WinForms** | GDI+ is CPU-rendered and slow. No GPU acceleration. Poor custom rendering. |
| **.NET MAUI** | Abstraction too high. No canvas drawing API suitable for creative tools. |
| **React Native Windows** | Native XAML controls are wrong paradigm for creative rendering. |
| **Blazor Hybrid** | WebView2 adds latency. Canvas API through web bridge is too slow. |
| **MFC** | Dated rendering. No GPU acceleration without significant custom work. |

---

## Real-World Creative Apps by Framework

| Application | Type | Framework |
|-------------|------|-----------|
| Autodesk Maya | 3D Animation | Qt |
| Adobe Substance 3D | Texture Painting | Qt |
| Krita | Digital Painting | Qt |
| Shotcut | Video Editor | Qt |
| OBS Studio | Streaming/Recording | Qt |
| Blender | 3D Suite | Custom + Python (some Qt) |
| Snagit | Screenshot/Annotation | WPF |
| Paint.NET | Image Editor | WinForms (migrating to Direct2D) |
| REAPER | DAW | Win32 + custom |
| FL Studio | DAW | Custom (Delphi/Pascal) |
| Adobe Photoshop | Image Editor | Win32 + custom |
| DaVinci Resolve | Video Editor | Qt |

---

*See also: [Real-Time Guide](real-time.md) | [Framework Profiles](../frameworks/) | [Best Picks](../best-picks.md)*
