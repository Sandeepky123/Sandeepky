# Blazor Hybrid

> Build native desktop and mobile apps using C#, Razor, HTML, and CSS inside a native WebView shell.

## Overview

Blazor Hybrid is Microsoft's approach to running Blazor web UI components inside a native application shell rather than in a browser. Instead of hosting Razor components on a server (Blazor Server) or in a WebAssembly sandbox (Blazor WebAssembly), Blazor Hybrid renders them locally inside a platform-native WebView control -- WebView2 on Windows, WKWebView on macOS/iOS, and Android WebView on Android. The Blazor components run as native .NET code in the same process as the host application, with full access to local system APIs.

The host shell can be a .NET MAUI application, a WPF application, or a Windows Forms application. This gives teams enormous flexibility: they can wrap an existing web-based Blazor UI in a native container and gain access to file systems, hardware, notifications, and platform APIs that a browser sandbox would block. Components written for Blazor Server or Blazor WebAssembly can often be reused with minimal modification, enabling true code sharing across web and native targets.

Blazor Hybrid is part of the official .NET platform, backed by Microsoft, and ships with Visual Studio. It targets teams that already have C# and web (HTML/CSS) skills and want to build cross-platform desktop or mobile applications without learning an entirely new UI paradigm. The trade-off is that the UI is rendered by a web engine, so it carries the memory and startup overhead of an embedded browser, and it cannot achieve pixel-perfect native look and feel without significant CSS effort.

## Key Facts

| Attribute | Value |
|-----------|-------|
| Primary Language(s) | C# |
| Markup/UI Language | Razor (HTML/CSS with C# expressions) |
| Rendering Model | Web rendering via native WebView control |
| First Stable Release | 2022 (.NET 6) |
| Current Stable Version | .NET 9 (2025) |
| License | MIT (.NET and ASP.NET Core) |
| Corporate Backing | Microsoft |
| Platform Support | Windows, macOS, iOS, Android (via MAUI); Windows only via WPF/WinForms hosts |
| GitHub Stars | Part of aspnetcore repo (~36,000+) and maui repo (~22,000+) |
| Package Ecosystem | NuGet |

## Architecture & Rendering

Blazor Hybrid uses a BlazorWebView control embedded in a native host. The Razor components execute as compiled .NET code in the host process -- there is no JavaScript interop layer for the component logic itself. The components produce HTML, which is rendered by the platform's WebView engine. CSS styles the output just as it would in a browser.

Communication between the native shell and the Blazor content happens through .NET channels, not JavaScript bridges. This means Blazor Hybrid components can call native APIs directly via dependency injection, access the file system, invoke platform services through MAUI abstractions, or call into WPF/WinForms code without crossing a process boundary.

The rendering pipeline is: C# component logic produces a render tree diff, the diff is serialized and sent to the WebView, and the WebView applies DOM updates. This is similar to Blazor Server's model, but the communication is in-process rather than over a SignalR connection. The result is low-latency UI updates with none of the network-dependent behavior of Blazor Server.

JavaScript interop is still available when needed. Existing JavaScript libraries can be loaded into the WebView and called from C#, and JavaScript can call back into .NET. This allows teams to leverage the vast npm ecosystem for specialized UI components (charts, maps, rich text editors) alongside their Razor components.

## Performance Profile

Startup time is moderate. The application must initialize the .NET runtime, load assemblies, and spin up the WebView control. On Windows, WebView2 (Chromium-based) adds noticeable cold-start time -- typically 1-3 seconds for a simple app. Subsequent navigation within the app is fast because the runtime is already loaded.

Memory consumption is higher than a pure native framework because of the embedded web engine. A minimal Blazor Hybrid app on Windows consumes roughly 80-150 MB of RAM, with the WebView2 process accounting for a significant portion. Complex applications with many components and JavaScript libraries can easily exceed 300 MB.

Runtime performance for UI interactions is generally good. DOM diffing is efficient, and because the component logic runs as compiled .NET code (not interpreted WebAssembly), computation-heavy operations execute at near-native speed. However, the UI thread is still bound by WebView rendering performance, which means extremely complex DOM trees or heavy CSS animations may stutter.

## Developer Experience

For teams with existing Blazor or ASP.NET experience, the onboarding curve is gentle. Razor syntax is familiar, C# is the only required language, and the component model is identical to Blazor Server/WebAssembly. Visual Studio provides full IntelliSense, debugging (including breakpoints in Razor files), hot reload, and MAUI project templates.

The ability to share components between a Blazor web app and a Blazor Hybrid native app is a significant productivity advantage. A company can maintain a single component library and target the browser, desktop, and mobile from the same codebase with thin platform-specific shells.

Testing follows standard ASP.NET patterns. bUnit provides component-level unit testing, and integration tests can exercise the full render pipeline. Platform-specific behavior (file access, notifications) can be mocked via dependency injection.

The pain points are mostly around the MAUI host. MAUI itself is still maturing, and developers report rough edges in build tooling, platform-specific quirks on macOS and Android, and occasional WebView rendering inconsistencies across platforms. CSS that looks correct in Chrome may render slightly differently in WKWebView or Android WebView.

## Ecosystem & Community

Blazor Hybrid inherits the full Blazor ecosystem: component libraries like MudBlazor, Radzen, Telerik UI for Blazor, and Syncfusion all work inside a Hybrid shell. The NuGet package ecosystem provides thousands of .NET libraries for data access, authentication, logging, and business logic.

Community activity is strong within the Microsoft/.NET developer community. Microsoft publishes regular updates with each .NET release, and the ASP.NET Core and MAUI teams actively respond to GitHub issues. Blazor-focused conferences, podcasts, and tutorial sites have proliferated since 2020.

Third-party tooling includes DevExpress and Telerik commercial component suites that specifically target Blazor Hybrid, as well as open-source libraries for navigation, state management (Fluxor), and platform integration.

## Distribution & Deployment

On Windows, Blazor Hybrid apps hosted in MAUI or WPF can be distributed via MSIX packages, ClickOnce, or traditional MSI installers. The WebView2 runtime is pre-installed on Windows 10/11 but may need to be bundled for enterprise environments with restricted update policies.

On macOS, MAUI-hosted apps are packaged as .app bundles and can be distributed via the Mac App Store or direct download. iOS deployment goes through the App Store with standard provisioning profiles. Android deployment follows the standard APK/AAB workflow via Google Play or sideloading.

Application size varies. A minimal Windows app is roughly 20-40 MB (excluding the WebView2 runtime). MAUI adds framework dependencies that inflate the bundle, particularly on mobile platforms. Trimming and AOT compilation can reduce size but require careful testing to avoid reflection-related runtime failures.

## Strengths

- Reuses existing Blazor/Razor components across web, desktop, and mobile
- Full access to native platform APIs through the host shell
- Familiar technology stack for teams with C# and HTML/CSS skills
- Rich ecosystem of Blazor component libraries (MudBlazor, Radzen, Telerik)
- Component logic runs as compiled .NET -- no WebAssembly interpretation overhead
- Strong tooling in Visual Studio with hot reload and debugging support
- Microsoft-backed with long-term support tied to .NET release cadence
- JavaScript interop allows use of existing web libraries when needed

## Weaknesses

- Embedded WebView adds significant memory overhead (80-150 MB baseline)
- Cold startup is slower than pure native frameworks due to WebView initialization
- UI does not use native platform controls -- everything is HTML/CSS rendered in a browser engine
- Cross-platform rendering inconsistencies between WebView implementations
- MAUI host layer is still maturing with occasional build and platform quirks
- Not suitable for resource-constrained environments or system-level tools
- Requires WebView2 runtime on Windows (usually pre-installed but can be a deployment concern)
- No native look and feel without substantial CSS theming effort

## Notable Applications

- Microsoft's own internal tooling prototypes
- Enterprise line-of-business applications migrating from Blazor Server to desktop
- Healthcare and field-service apps that need offline capability with web UI familiarity
- Cross-platform admin dashboards with native file system access
- Hybrid apps that share component libraries with existing Blazor WebAssembly frontends

## Best Suited For

| Use Case | Rating |
|----------|--------|
| Real-Time / Game Engine Tools | Poor |
| Enterprise / LOB | Very Good |
| Creative / Media Tools | Fair |
| Developer Tools | Fair |
| Data Visualization | Good |
| Utility / System Tools | Poor |
| Kiosk / Embedded | Fair |

## Verdict

Blazor Hybrid occupies a pragmatic middle ground: it lets teams leverage their existing C# and web skills to build native desktop and mobile applications without learning a completely new UI framework. The ability to share Razor components across web and native targets is its strongest selling point, making it particularly attractive for organizations that already invest heavily in the .NET ecosystem. The trade-offs are real, though -- WebView-based rendering means higher memory usage, slower cold starts, and no true native look and feel. For enterprise LOB applications where developer productivity and code reuse outweigh raw performance, Blazor Hybrid is a compelling choice. For performance-critical, resource-sensitive, or platform-polished consumer apps, a native framework remains the better path.
