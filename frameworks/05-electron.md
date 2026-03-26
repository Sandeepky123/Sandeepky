# Electron

> Build cross-platform desktop apps with JavaScript, HTML, and CSS using the full power of the web platform.

## Overview

Electron is a framework for building desktop applications using web technologies. Created by GitHub (now Microsoft) in 2013 as the foundation for the Atom text editor, Electron bundles Chromium and Node.js into a single runtime, allowing developers to build desktop apps with the same technologies they use for the web. This approach has made it the most widely adopted cross-platform desktop framework by a significant margin.

The architecture is straightforward: each Electron app ships with its own copy of the Chromium rendering engine and Node.js runtime. The main process runs Node.js and manages application lifecycle, while renderer processes handle the UI through Chromium. Inter-process communication (IPC) bridges these two worlds. This design gives developers unrestricted access to both the DOM and native system APIs simultaneously.

Electron's dominance in the desktop app space is undeniable. Visual Studio Code, Slack, Discord, Figma, Notion, Obsidian, 1Password, GitHub Desktop, Twitch, Microsoft Teams, and hundreds of other production applications rely on it. Its success stems from a simple value proposition: any web developer can become a desktop developer with minimal friction, and any web library works out of the box.

## Key Facts

| Attribute | Value |
|-----------|-------|
| Primary Language(s) | JavaScript, TypeScript |
| Markup/UI Language | HTML, CSS (any web framework) |
| Rendering Model | Chromium (Blink engine, multi-process) |
| First Stable Release | 2014 (as Atom Shell), Electron 1.0 in May 2016 |
| Current Stable Version | ~33.x (2025) |
| License | MIT |
| Corporate Backing | OpenJS Foundation / Microsoft (via GitHub) |
| Platform Support | Windows, macOS, Linux |
| GitHub Stars | ~115,000 |
| Package Ecosystem | npm (2M+ packages), Electron Forge, electron-builder |

## Architecture & Rendering

Electron employs a multi-process architecture inherited from Chromium. The **main process** is a Node.js process responsible for creating and managing BrowserWindow instances, handling system-level events, managing the app lifecycle, and accessing native APIs. Each **renderer process** runs a Chromium web page in isolation, similar to a browser tab.

Communication between processes happens through IPC channels using `ipcMain` and `ipcRenderer` modules, or more recently through the `contextBridge` API which provides a safer way to expose functionality to renderer processes. Electron also supports **utility processes** for CPU-intensive tasks and **preload scripts** that run in a sandboxed context with access to both Node.js and DOM APIs.

Rendering is handled entirely by Chromium's Blink engine and V8 JavaScript runtime. This means every CSS feature, every Web API, and every rendering optimization available in Chrome is available in Electron apps. GPU acceleration, WebGL, WebGPU, Canvas, and hardware video decoding all work natively.

## Performance Profile

Performance is Electron's most frequently criticized aspect, and the criticism is not unfounded. Each Electron app ships a full Chromium instance, resulting in a baseline memory footprint of 80-150MB even for trivial applications. Complex apps like Slack or Teams routinely consume 300MB-1GB+ of RAM. The bundled Chromium also means app packages start at roughly 150MB uncompressed.

Startup time is another concern. Cold-starting an Electron app involves initializing Chromium, which is inherently slower than launching a native application. Techniques like V8 snapshots, lazy loading, and code splitting can help but cannot eliminate the fundamental overhead.

That said, well-optimized Electron apps can deliver acceptable performance. VS Code demonstrates that a complex IDE can run smoothly in Electron with careful attention to rendering performance, process management, and memory allocation. The key challenge is that achieving good performance requires deliberate effort, whereas native frameworks often deliver it by default.

## Developer Experience

Electron's developer experience is its strongest selling point. Web developers can immediately start building desktop apps without learning a new language or UI paradigm. The entire npm ecosystem is available, along with React, Vue, Svelte, Angular, or any other web framework. Chrome DevTools are built in for debugging.

Tooling has matured significantly. **Electron Forge** provides scaffolding, building, and publishing workflows. **electron-builder** handles packaging and auto-updates. **electron-vite** and other bundler integrations offer modern build setups. Hot module replacement works naturally since the renderer is just a web page.

The main friction points are IPC complexity for non-trivial apps, security considerations around Node.js integration in renderers (contextIsolation and sandboxing), and auto-update configuration. The security model has evolved considerably, with modern Electron strongly encouraging sandboxed renderers and context isolation by default.

## Ecosystem & Community

Electron has the largest ecosystem of any desktop framework. The npm registry provides over two million packages, and almost any JavaScript library works without modification. Community resources are abundant: extensive documentation, thousands of tutorials, Stack Overflow answers, and dedicated Discord servers.

Notable ecosystem tools include `electron-store` for persistent settings, `electron-updater` for auto-updates, `electron-log` for logging, and `electron-is-dev` for environment detection. The Electron Fiddle tool lets developers prototype and experiment with Electron APIs interactively.

Corporate investment remains strong. Microsoft uses Electron for VS Code and Teams. Slack, Discord, Notion, Figma, and many other companies maintain Electron expertise. This creates a healthy job market and ensures the framework will remain supported for the foreseeable future.

## Distribution & Deployment

Electron apps are distributed as standalone executables. On Windows, this typically means an `.exe` installer (NSIS, Squirrel, or MSI). On macOS, a `.dmg` or `.pkg`. On Linux, `.deb`, `.rpm`, `.AppImage`, or Snap/Flatpak packages.

The major distribution challenge is bundle size. A minimal Electron app is approximately 150-200MB. Techniques like ASAR archiving and compression help somewhat, but the Chromium runtime constitutes the bulk of the size. Delta updates can mitigate the pain of frequent updates.

Auto-update support is built in through `electron-updater` or the native `autoUpdater` module. Code signing is straightforward on both Windows and macOS. Distribution through the Mac App Store and Microsoft Store is possible, though both impose certain restrictions. Flatpak and Snap packaging simplify Linux distribution.

## Strengths

- Unmatched web ecosystem access: any npm package, any CSS framework, any JavaScript library works out of the box
- Largest developer pool of any desktop framework; any web developer can build desktop apps immediately
- Battle-tested at massive scale by VS Code, Slack, Discord, Figma, and hundreds of production applications
- Excellent tooling for debugging (Chrome DevTools), building, packaging, and auto-updating
- Consistent rendering across all platforms since the app ships its own browser engine
- Strong corporate backing from Microsoft/GitHub and broad industry adoption
- Extensive documentation, tutorials, and community support
- Rapid iteration speed; hot-reload and familiar web development workflows

## Weaknesses

- Very high memory consumption: 80-150MB baseline per app, often much more in practice
- Large bundle size (~150-200MB minimum) due to shipping full Chromium and Node.js
- Slow cold startup compared to native frameworks
- Security surface area is large; misconfigured Node.js integration can expose OS-level access to web content
- Multiple Electron apps running simultaneously multiply the resource cost (each has its own Chromium)
- Not suitable for resource-constrained environments, embedded systems, or kiosk deployments with limited hardware
- Can feel sluggish or non-native in UI interactions if developers do not carefully optimize
- No mobile support whatsoever; desktop only

## Notable Applications

- **Visual Studio Code** -- the most successful Electron app, a full-featured code editor and IDE
- **Slack** -- enterprise messaging and collaboration platform
- **Discord** -- voice, video, and text communication for gaming and communities
- **Figma** -- collaborative design and prototyping tool (desktop companion app)
- **Notion** -- note-taking and project management workspace
- **Obsidian** -- knowledge management and Markdown note-taking
- **1Password** -- password manager (desktop client, migrated to Electron in v8)
- **GitHub Desktop** -- Git GUI client
- **Microsoft Teams** -- enterprise collaboration platform (versions built on Electron)
- **Twitch Studio** -- streaming software for Twitch

## Best Suited For

| Category | Suitability | Notes |
|----------|-------------|-------|
| Real-Time Apps | Good | WebRTC, WebSocket well supported; memory overhead is the concern |
| Enterprise/LOB | Excellent | Dominant in enterprise; VS Code and Teams prove viability at scale |
| Creative/Media | Good | Figma proves it works; GPU-intensive tasks may strain resources |
| Dev Tools | Excellent | VS Code is the gold standard; full web stack ideal for developer UIs |
| Data Visualization | Good | D3.js, Plotly, Three.js, and every web viz library available |
| Utility/System | Poor | Overkill for simple utilities; 150MB for a tray app is hard to justify |
| Kiosk | Fair | Works but resource-heavy for dedicated hardware scenarios |

## Verdict

Electron remains the default choice for cross-platform desktop development when team expertise is web-focused and resource constraints are not a primary concern. Its dominance comes not from technical superiority but from unmatched ecosystem breadth and developer accessibility. The tradeoff is clear: you gain access to the entire web platform and its millions of packages at the cost of significant memory, disk space, and startup overhead. For content-rich applications, collaboration tools, and developer-facing software, this tradeoff is often worth it. For lightweight utilities, system tools, or resource-sensitive environments, leaner alternatives like Tauri or native frameworks are more appropriate. Electron is not the best at anything except ecosystem size, but that single advantage has made it the most widely used desktop framework in the world.
