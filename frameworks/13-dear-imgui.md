# Dear ImGui

> Immediate-mode graphical user interface for C++ with minimal state and maximum speed.

## Overview

Dear ImGui (often stylized as "ImGui") is an immediate-mode GUI library for C++ designed to create fast, disposable tool and debug interfaces. Unlike retained-mode frameworks that maintain a persistent widget tree, Dear ImGui redraws the entire UI every single frame. The calling code declares what widgets exist and what state they hold on each pass through the render loop, and the library handles layout, input, and drawing commands on the spot. This paradigm eliminates the synchronization headaches between application state and UI state that plague traditional GUI frameworks.

Dear ImGui is not a standalone application framework. It has no window creation, no event pump, and no rendering backend of its own. Instead, it integrates into an existing render loop -- typically one powered by DirectX, OpenGL, Vulkan, Metal, or a game engine. The library outputs a list of draw commands (vertex buffers and index buffers) that the host application submits to whatever graphics API it is using. This makes it remarkably portable: if you can draw textured triangles, you can run ImGui.

The library was created by Omar Cornut and released under the MIT license. It has grown into one of the most popular C++ GUI libraries on GitHub with over 62,000 stars, driven largely by the game development and engine tooling communities. It is explicitly designed for developer-facing tool UIs, not end-user consumer applications. There is no native OS look-and-feel, no accessibility tree, and no built-in theming that matches platform conventions. What it does offer is unmatched iteration speed: you can prototype a functional tool interface in minutes.

## Key Facts

| Attribute | Value |
|-----------|-------|
| Primary Language(s) | C++ (C89-compatible core, C++ API) |
| Markup/UI Language | None -- pure imperative C++ calls |
| Rendering Model | Immediate mode (full redraw per frame) |
| First Stable Release | 2014 (v1.0) |
| Current Stable Version | ~1.91.x (2025) |
| License | MIT |
| Corporate Backing | Community-driven (Omar Cornut, individual sponsors) |
| Platform Support | Any platform with a graphics backend (Windows, macOS, Linux, consoles, mobile, web via Emscripten) |
| GitHub Stars | ~62,000+ |
| Package Ecosystem | vcpkg, Conan; many community bindings (Python, Rust, C#, Lua, etc.) |

## Architecture & Rendering

Dear ImGui follows the immediate-mode paradigm. There is no widget object graph, no layout tree to walk, and no retained state aside from a small internal cache (window positions, scroll offsets, text edit buffers). Each frame, application code calls functions like `ImGui::Begin()`, `ImGui::Button()`, `ImGui::SliderFloat()`, and `ImGui::End()`. These calls populate an internal command buffer of draw vertices and indices. At the end of the frame, the host application retrieves this draw data and submits it to the GPU.

Because the library produces raw vertex data, it is backend-agnostic. The official repository ships with example backends for DirectX 9/10/11/12, OpenGL 2/3, Vulkan, Metal, SDL, GLFW, and Win32. Community backends exist for virtually every other graphics API and engine. Integration into an existing render loop typically requires fewer than 100 lines of glue code.

Layout is handled automatically in a top-down, left-to-right flow within windows. Columns, tables, tree nodes, tabs, and docking (in the docking branch) provide structural organization. Custom rendering (charts, node editors, viewports) is supported by direct access to the draw list API, which lets you emit arbitrary geometry into the ImGui rendering pipeline.

## Performance Profile

Dear ImGui is exceptionally fast. Drawing a complex tool UI with hundreds of widgets routinely takes less than one millisecond of CPU time per frame. Memory allocation is minimal and mostly happens at startup. The library uses a single texture atlas for fonts and icons, reducing GPU state changes. Because there is no retained widget tree, there is zero overhead from diffing, reconciliation, or observer patterns.

The immediate-mode approach does mean the entire UI is evaluated every frame, but in practice the CPU cost is negligible compared to the 3D rendering workload that typically accompanies it. For applications running at 60+ FPS in a game engine, Dear ImGui adds almost no measurable overhead.

Startup time is near-instant. The library initializes in microseconds, loads a font atlas, and is ready to draw. There is no XAML parsing, no stylesheet compilation, no JIT warmup.

## Developer Experience

The API is refreshingly simple. A button that increments a counter is literally four lines of code. There is no event binding, no callback registration, no model-view separation to worry about. State lives in your application; the UI is a pure function of that state on each frame.

Debugging is straightforward because you can step through the UI code linearly -- there are no deferred callbacks or event queues to trace. The built-in demo window (`ImGui::ShowDemoWindow()`) serves as both a feature showcase and interactive documentation, covering nearly every widget and layout feature.

The downside is that complex UIs require discipline. Without a retained tree, features like undo/redo, serialization of UI state, and advanced focus management require manual bookkeeping. Text input widgets handle their own state internally, but anything beyond that is the developer's responsibility.

Hot-reload is not built in, but because the UI is just C++ function calls, recompiling a single translation unit and relinking (or using live code reloading tools) provides a fast iteration loop.

## Ecosystem & Community

The Dear ImGui community is large and highly active, centered on GitHub and Discord. The repository receives frequent updates from Omar Cornut, with a clear development roadmap. Community contributions include hundreds of third-party widgets, node editors (imnodes, imgui-node-editor), plotting libraries (ImPlot), file dialogs, markdown renderers, and color pickers.

Language bindings exist for Python (pyimgui, Dear PyGui), Rust (imgui-rs), C# (ImGui.NET), Java, Lua, Go, and many others. Dear PyGui in particular has emerged as a standalone Python framework that wraps ImGui with a more Pythonic retained-mode API.

There is no central package registry, but vcpkg and Conan both distribute ImGui. Most users simply drop the source files directly into their project -- the library is only a handful of .cpp and .h files.

## Distribution & Deployment

Dear ImGui does not produce standalone executables. It is a library linked into a host application. Distribution therefore depends entirely on the host: a game ships Dear ImGui as part of its tool overlay; a desktop application bundles it with whatever windowing and graphics backend it uses.

Binary size contribution is minimal -- typically 200-400 KB of compiled code plus font atlas data. There is no runtime to install, no framework dependency, and no managed environment.

For web deployment, Emscripten can compile the host application and Dear ImGui to WebAssembly, producing a browser-based tool UI. Several demos of this approach exist in the community.

## Strengths

- Extremely fast: sub-millisecond frame times for complex UIs
- Minimal integration footprint -- a handful of source files, no external dependencies
- Works with any graphics API that can draw textured triangles
- Immediate-mode paradigm eliminates state synchronization bugs
- Outstanding demo/documentation window built into the library
- Massive community with hundreds of extensions and bindings
- Perfect for debug overlays, engine editors, profilers, and internal tools
- MIT license with no strings attached

## Weaknesses

- Not a standalone framework -- requires a host render loop and graphics backend
- No native OS look and feel; applications always look like "ImGui apps"
- Zero accessibility support (no screen reader integration, no keyboard navigation standards)
- Not suitable for consumer-facing desktop or mobile applications
- Complex UI state (undo, serialization, focus chains) requires manual implementation
- Text rendering is basic; no rich text, no bidirectional text, limited Unicode shaping
- No built-in data binding, MVC/MVVM patterns, or reactive state management
- Theming is manual and cosmetic only -- no platform-adaptive styling

## Notable Applications

- Unity Editor debug/profiling overlays
- Unreal Engine plugin and tool interfaces
- Blender add-on tool panels (via Python bindings)
- Tracy Profiler -- a popular real-time frame profiler
- RemedyBG debugger interface
- Countless internal game studio tools, level editors, and asset pipelines
- GPU debugging and profiling tools (RenderDoc integration panels)

## Best Suited For

| Use Case | Rating |
|----------|--------|
| Real-Time / Game Engine Tools | Excellent |
| Enterprise / LOB | Poor |
| Creative / Media Tools | Good (as embedded tool UI) |
| Developer Tools | Excellent |
| Data Visualization | Good (with ImPlot) |
| Utility / System Tools | Fair |
| Kiosk / Embedded | Poor |

## Verdict

Dear ImGui is the gold standard for developer-facing tool UIs embedded in real-time applications. If you are building a game engine editor, a profiler, a debug overlay, or any internal tool where iteration speed and raw performance matter more than accessibility and native look-and-feel, Dear ImGui is almost certainly the right choice. It is not, however, a general-purpose application framework. It cannot produce a polished consumer desktop app, it offers no accessibility, and it requires a graphics backend to function. Treat it as what it is -- the fastest way to get a functional tool interface on screen inside a render loop -- and it will not disappoint.
