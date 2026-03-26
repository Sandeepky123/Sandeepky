# Developer Tools

> IDEs, code editors, debuggers, profilers, terminal emulators, API clients, database tools

---

## What Defines Developer Tools?

Developer tools have unique UI requirements:

- **Text rendering**: High-performance syntax-highlighted code display with millions of lines
- **Tree views**: Deep file trees, AST explorers, symbol browsers
- **Tabbed/split interfaces**: Multiple editors, panels, tool windows
- **Extension systems**: Plugin APIs for third-party additions
- **Terminal integration**: Embedded terminal emulators with full ANSI support
- **Search**: Fast full-text search across large codebases
- **Theming**: Light/dark mode, customizable color schemes
- **Cross-platform**: Developers use Windows, macOS, and Linux

---

## Key Technical Requirements

| Requirement | Details |
|-------------|---------|
| **Text editor component** | Virtualized, syntax-highlighted, multi-cursor, code folding |
| **Performance at scale** | Handle 1M+ line files, 100K+ node trees |
| **Extension architecture** | Sandboxed plugins, marketplace, API versioning |
| **IPC / LSP** | Language Server Protocol for intellisense |
| **Git integration** | Diff views, blame, branch management |
| **Debugger UI** | Breakpoints, call stacks, variable inspection, watch windows |
| **Accessibility** | Screen reader support critical for developer inclusivity |

---

## Top Framework Recommendations

### 1. Electron -- The Dominant Choice

Electron owns the developer tools space because:
- **VS Code**: The most successful dev tool of the decade, proving Electron can handle complex IDEs
- **Monaco Editor**: Microsoft's web-based code editor component, battle-tested
- **xterm.js**: Terminal emulator in the browser, used by VS Code, Hyper
- **Extension ecosystem**: npm has millions of packages for any dev tool need
- **Cross-platform by default**: Same app on Windows, macOS, Linux
- **Chromium DevTools**: Debugging the tool itself is easy

**Notable apps:** VS Code, GitHub Desktop, Postman, Insomnia, MongoDB Compass, Figma, Notion

**Limitations:** Memory usage (VS Code with extensions can use 1-2GB+). Startup time.

### 2. Dear ImGui -- For Profilers & Engine Tools

When your dev tool is performance-focused:
- **Profilers**: Frame-by-frame analysis UIs, flame graphs, memory visualizers
- **Debuggers**: Custom debugging overlays for game engines, embedded systems
- **RenderDoc**: GPU debugger uses Dear ImGui
- **Tracy Profiler**: Real-time frame profiler, entirely Dear ImGui
- **Zero overhead**: The profiler shouldn't impact what it's profiling

**Best for:** Game dev tools, profilers, GPU debuggers, internal engine tooling

### 3. Qt -- Native Performance Dev Tools

For dev tools that need native performance:
- **Qt Creator**: Qt's own IDE proves the framework handles complex dev tools
- **Scintilla/QScintilla**: Mature code editor component
- **Wireshark**: Network analyzer, complex tree/table views
- **CMake GUI**: Build system interface

**Best for:** Native-performance IDEs, network tools, system-level debuggers

### 4. WPF -- .NET Developer Tools

For .NET-focused development tools:
- **AvalonEdit**: WPF code editor with syntax highlighting (used by ILSpy, SharpDevelop)
- **LINQPad**: The beloved .NET scratchpad
- **dnSpy**: .NET decompiler/debugger (now archived, but showcases WPF capability)
- **Parts of Visual Studio**: Shell and many tool windows

**Best for:** .NET-specific dev tools, decompilers, XAML designers

### 5. Tauri -- Lightweight Alternative to Electron

Emerging for dev tools that don't need Electron's weight:
- Rust backend handles file system operations efficiently
- Web frontend for familiar dev tool UIs
- 10-20x smaller than Electron
- Growing ecosystem of developer-focused projects

**Best for:** Lightweight API clients, config editors, database browsers

---

## Text Editor Components by Framework

| Framework | Editor Component | Features |
|-----------|-----------------|----------|
| **Electron** | Monaco Editor | Full IDE-grade editor (VS Code's engine) |
| **Electron** | CodeMirror 6 | Lightweight, extensible, mobile-friendly |
| **WPF** | AvalonEdit | Syntax highlighting, code folding, good performance |
| **Qt** | QScintilla | Mature, based on Scintilla (Notepad++ engine) |
| **Qt** | KSyntaxHighlighting | KDE's syntax highlighting engine |
| **Avalonia** | AvaloniaEdit | Port of AvalonEdit, cross-platform |
| **Dear ImGui** | ImGuiColorTextEdit | Basic syntax highlighting |
| **Win32** | Scintilla (native) | The original, used by Notepad++ |

---

## Frameworks to Avoid for Dev Tools

| Framework | Why Not |
|-----------|---------|
| **WinForms** | TextBox control is inadequate. No good code editor component. |
| **.NET MAUI** | Cross-platform abstraction hides the power needed for dev tools. |
| **React Native Windows** | No good terminal or code editor components. |
| **MFC** | Scintilla can be embedded, but everything else is dated. |
| **Blazor Hybrid** | WebView bridge adds latency for text editing. |

---

## Real-World Developer Tools by Framework

| Application | Type | Framework |
|-------------|------|-----------|
| Visual Studio Code | IDE | Electron |
| Postman | API Client | Electron |
| GitHub Desktop | Git Client | Electron |
| MongoDB Compass | Database Tool | Electron |
| Hyper | Terminal | Electron |
| RenderDoc | GPU Debugger | Dear ImGui (Qt host) |
| Tracy Profiler | Frame Profiler | Dear ImGui |
| Qt Creator | IDE | Qt |
| Wireshark | Network Analyzer | Qt |
| LINQPad | .NET Scratchpad | WPF |
| ILSpy | .NET Decompiler | WPF (AvalonEdit) |
| Visual Studio | IDE | WPF + native |
| Notepad++ | Text Editor | Win32 (Scintilla) |
| Windows Terminal | Terminal | WinUI 3 / DirectX |

---

*See also: [Comparison Tables](../comparisons/comparison-tables.md) | [Recommendation Matrix](../comparisons/recommendation-matrix.md) | [Best Picks](../best-picks.md)*
