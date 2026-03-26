# Uno Platform

> Write WinUI/XAML once, run everywhere -- Windows, macOS, Linux, Web, iOS, and Android from a single C# codebase.

## Overview

Uno Platform is an open-source cross-platform UI framework that extends the WinUI 3 and UWP XAML API surface to non-Windows platforms. Developers write C# and XAML using the same APIs they would use for a native WinUI 3 application on Windows, and Uno renders that UI on macOS, Linux, iOS, Android, and WebAssembly. On Windows itself, Uno applications run as native WinUI 3 apps, meaning they use the actual Windows App SDK with no abstraction penalty.

The framework is developed and maintained by nventive, a Canadian software consultancy that has been building Uno since 2013 (initially as an internal tool before open-sourcing it in 2018). Uno's core philosophy is API compatibility with Microsoft's XAML stack: the goal is that code written against WinUI APIs compiles and runs on all target platforms. On non-Windows platforms, Uno provides its own implementation of the WinUI control set, rendered via SkiaSharp (Skia-based) or platform-native controls depending on the rendering mode chosen.

Uno Platform occupies a unique niche. It is not trying to invent a new UI paradigm; instead, it is trying to make Microsoft's existing XAML paradigm portable. For organizations with significant WinUI or UWP investment, Uno provides a migration path to cross-platform without learning a new framework. For teams starting fresh, Uno offers the depth and maturity of the XAML layout system with multi-platform reach. The trade-off is that Uno inherits both the power and the complexity of XAML.

## Key Facts

| Attribute | Value |
|-----------|-------|
| Primary Language(s) | C# (.NET) |
| Markup/UI Language | XAML (WinUI 3 / UWP compatible) |
| Rendering Model | Native WinUI on Windows; Skia-based rendering on other platforms (Uno.Skia.Gtk, Uno.Skia.Linux.Framebuffer, Uno.Skia.WPF); HTML/CSS via WebAssembly for web |
| First Stable Release | Open-sourced 2018; Uno 5.x era (2024-2026) |
| Current Stable Version | ~5.5.x (as of early 2026) |
| License | Apache License 2.0 |
| Corporate Backing | nventive |
| Platform Support | Windows (native WinUI 3), macOS, Linux, iOS, Android, WebAssembly |
| GitHub Stars | ~9,500+ |
| Package Ecosystem | NuGet (.NET ecosystem) |

## Architecture & Rendering

Uno Platform's architecture differs by target platform, which is both its strength and its complexity. On **Windows**, Uno does nothing special -- the app compiles directly against WinUI 3 / Windows App SDK, producing a standard native application. There is no Uno runtime overhead on Windows.

On **non-Windows desktop platforms** (macOS, Linux), Uno uses SkiaSharp to render the entire UI. The XAML visual tree is processed by Uno's layout engine (which reimplements the WinUI measure/arrange system) and painted to a Skia canvas. This Skia surface is hosted in a native window created via GTK (on Linux) or AppKit (on macOS). This means non-Windows desktop apps are custom-rendered, similar to Flutter's approach.

On **WebAssembly**, Uno takes a different approach: it maps XAML elements to HTML DOM elements styled with CSS, running the C# code via .NET's WASM runtime (either Mono or the newer .NET WASM workload). This means the web target renders using the browser's layout engine rather than Skia, which has implications for both performance and visual fidelity.

The framework also supports a **Skia-based rendering mode for web** (Uno.Skia.WebAssembly), which renders to a canvas element for pixel-perfect consistency at the cost of accessibility and SEO.

## Performance Profile

On Windows, Uno applications perform identically to native WinUI 3 apps because they are native WinUI 3 apps. There is no abstraction layer, no translation step, and no runtime overhead. This is Uno's strongest selling point for Windows-first development teams.

On other desktop platforms, performance depends on the Skia rendering backend. SkiaSharp is GPU-accelerated and handles typical business application UIs without difficulty. Startup times are moderate (300-700ms for a simple app), and memory consumption is comparable to other .NET-based frameworks (60-120MB baseline). Complex UIs with heavy data binding, large list virtualization, or frequent visual updates can stress the Skia rendering path, especially on lower-end hardware.

On WebAssembly, performance has improved significantly with each Uno release and with .NET's improving WASM runtime, but it remains slower than native web frameworks (React, Angular). Initial load times for WASM can be 2-5 seconds as the .NET runtime and application assemblies download and initialize. Once loaded, interaction performance is acceptable for business applications but may struggle with highly dynamic, data-heavy UIs.

## Developer Experience

For developers already proficient in WinUI, UWP, or WPF, Uno Platform has a remarkably low learning curve. The XAML syntax, data binding system, dependency property model, and control library are all familiar. Visual Studio on Windows provides the best experience with full XAML designer support, IntelliSense, and hot reload. VS Code with the Uno extension is also supported but offers a lighter experience.

Uno provides project templates via the `dotnet new` CLI and a web-based project wizard (Uno.Check) that configures the solution for selected target platforms. A single solution can contain head projects for each platform alongside shared code in a class library. The Uno Hot Reload feature supports XAML and C# changes on most platforms.

Debugging on Windows is straightforward (standard Visual Studio debugging). Debugging on other platforms requires the appropriate emulators, simulators, or device connections. WASM debugging is done through browser developer tools with source map support.

One challenge is API coverage. While Uno implements a large portion of the WinUI API surface, not every API is available on every platform. Developers must consult the Uno API reference to verify cross-platform support for specific controls and features. Missing APIs are typically documented, and the Uno team is responsive to gap-filling requests.

## Ecosystem & Community

Uno Platform leverages the broader .NET and NuGet ecosystem. Many .NET libraries (networking, serialization, database access, business logic) work out of the box across all Uno targets. UI-specific NuGet packages may or may not work depending on their platform dependencies.

The Uno community is engaged but smaller than Flutter or React Native communities. The Uno Platform Discord server, GitHub Discussions, and Stack Overflow tag are the primary community venues. nventive provides commercial support and consulting for enterprise customers.

Uno maintains a **Toolkit** (Uno.Toolkit.UI) that provides additional controls and helpers beyond the core WinUI API surface, including Material Design and Cupertino-styled controls for apps that want a platform-native look on mobile. The **Uno.Extensions** library adds opinionated patterns for navigation, dependency injection, and state management.

Documentation is thorough and improving, though it can be challenging to distinguish between WinUI documentation (which applies on Windows) and Uno-specific behavior on other platforms. The Uno team publishes regular blog posts, webinars, and conference talks.

## Distribution & Deployment

On Windows, Uno apps are distributed as standard WinUI 3 / Windows App SDK applications via MSIX, sideloading, or the Microsoft Store. There is no additional runtime requirement beyond the Windows App SDK runtime (which can be self-contained or framework-dependent).

On macOS, apps are packaged as .app bundles. On Linux, distribution follows typical patterns (AppImage, Flatpak, deb/rpm) depending on the Skia hosting backend. The web target produces static files deployable to any web server or CDN.

Application size varies by platform. On Windows, a minimal app is similar in size to any WinUI app (10-20MB). On other platforms, the .NET runtime, SkiaSharp, and Uno framework add to the footprint, with minimal apps in the 30-60MB range. WASM bundles can be 10-30MB for initial download, though aggressive trimming and compression reduce this.

## Strengths

- On Windows, apps are truly native WinUI 3 with zero abstraction overhead
- WinUI API compatibility means minimal learning curve for existing Microsoft XAML developers
- Broadest platform reach of any XAML framework (six platforms including WebAssembly)
- Apache 2.0 license with active corporate backing and commercial support available
- Leverages the mature .NET ecosystem and NuGet package manager
- Uno Toolkit provides Material Design and platform-adaptive styles
- Single codebase can share 90%+ of code across platforms in well-architected apps
- Strong integration with Visual Studio tooling on Windows

## Weaknesses

- Community is small compared to Flutter, React Native, or Electron
- Non-Windows platforms use custom rendering (Skia), losing native look and feel
- WebAssembly target has significant initial load time and performance limitations
- Not every WinUI API is implemented on every platform; coverage gaps require workarounds
- XAML's verbosity and complexity is inherited wholesale (steep curve for XAML newcomers)
- Linux desktop support is functional but receives less attention than Windows, mobile, or web
- Documentation sometimes conflates WinUI behavior with Uno cross-platform behavior
- nventive is a smaller company than Google or Microsoft, raising long-term sustainability questions for some evaluators

## Notable Applications

- **Legit Security** (enterprise security platform using Uno for cross-platform desktop and web)
- **Procore** (construction management, uses Uno for parts of their multi-platform strategy)
- **BPCE (Banque Populaire)** (French banking group, Uno for internal tools)
- **Andres Manufacturing** (industrial application built on Uno)
- Various nventive client projects (financial services, healthcare, logistics)
- Uno Gallery and Uno Calculator (official showcase/demo apps)

## Best Suited For

| Category | Rating | Notes |
|----------|--------|-------|
| Real-Time | Moderate | Standard UI framework; not optimized for high-frequency real-time rendering |
| Enterprise/LOB | Excellent | XAML data binding, WinUI native on Windows, and cross-platform reach align perfectly |
| Creative/Media | Moderate | Skia rendering is capable but framework is optimized for business UIs |
| Dev Tools | Moderate | Possible but not a common use case for Uno |
| Data Viz | Good | XAML layout plus Skia rendering provide decent charting/visualization options |
| Utility/System | Poor | Heavy runtime for small utilities; native WinUI would be better for Windows-only |
| Kiosk | Good | Cross-platform Skia rendering with consistent appearance works well for kiosk |

## Verdict

Uno Platform is the strongest option for teams that want to write WinUI/XAML code on Windows and extend that same codebase to other platforms. Its zero-overhead native rendering on Windows means there is no penalty for choosing Uno over raw WinUI for Windows-only deployments, while gaining the option to target additional platforms in the future. The framework is particularly well-suited for enterprise and line-of-business applications where data binding, form layouts, and business logic reuse matter more than pixel-perfect custom visuals. The main caveats are the smaller community compared to heavyweight cross-platform frameworks, the inherent complexity of XAML for newcomers, and the fact that non-Windows rendering (via Skia) means sacrificing native platform look and feel. For .NET shops with XAML expertise, Uno is a natural and low-risk choice. For teams without that background, the learning curve of XAML may outweigh the cross-platform benefits compared to alternatives like Flutter or MAUI.
