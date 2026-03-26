# Migration Guide

> Paths from legacy frameworks to modern alternatives, with effort estimates and strategies.

---

## Migration Overview

```mermaid
flowchart LR
    WF[WinForms] -->|Incremental| WPF_M[WPF]
    WF -->|Modernize| WINUI_M[WinUI 3]
    WF -->|Cross-platform| AVA_M[Avalonia]

    WPF_SRC[WPF] -->|Smooth| WINUI_M2[WinUI 3]
    WPF_SRC -->|Cross-platform| AVA_M2[Avalonia]
    WPF_SRC -->|Web hybrid| BLAZOR_M[Blazor Hybrid in WPF]

    MFC_SRC[MFC] -->|Modernize UI| WPF_M2[WPF wrapper]
    MFC_SRC -->|Stay C++| QT_M[Qt]
    MFC_SRC -->|Rewrite| WINUI_M3[WinUI 3]

    EL_SRC[Electron] -->|Lighter| TAURI_M[Tauri]
    EL_SRC -->|Native| WPF_M3[WPF / WinUI 3]

    style WF fill:#F44336,color:#fff
    style WPF_SRC fill:#FF9800,color:#fff
    style MFC_SRC fill:#F44336,color:#fff
    style EL_SRC fill:#FF9800,color:#fff
```

---

## 1. Migrating from WinForms

### Why Migrate?

- GDI+ rendering is CPU-bound and can't leverage modern GPUs
- No data binding (manual UI ↔ data synchronization)
- No MVVM pattern support
- Limited styling/theming capabilities
- No hardware-accelerated animations
- Looks dated on Windows 10/11

### Migration Options

#### Option A: WinForms → WPF (Recommended for most teams)

| Aspect | Details |
|--------|---------|
| **Effort** | Medium (3-6 months for typical LOB app) |
| **Skill transfer** | C# transfers directly; XAML is new |
| **Incremental?** | Yes - ElementHost allows WPF controls inside WinForms |
| **Risk** | Low - mature, well-documented path |

**Strategy:**
1. Learn XAML + MVVM basics (2-4 weeks for the team)
2. Create new WPF shell with navigation
3. Migrate screens one at a time, using ElementHost for hybrid views during transition
4. Extract business logic into shared libraries (should work unchanged)
5. Replace WinForms data access with WPF data binding

**Key gotchas:**
- WinForms uses pixels; WPF uses device-independent units (DIPs)
- Event-driven code → MVVM requires mindset shift
- Third-party WinForms controls need WPF equivalents (most vendors offer both)

#### Option B: WinForms → WinUI 3

| Aspect | Details |
|--------|---------|
| **Effort** | Medium-High (full rewrite usually required) |
| **Skill transfer** | C# transfers; XAML is similar to WPF but different APIs |
| **Incremental?** | Limited (XAML Islands can host WinUI in Win32, but complex) |
| **Risk** | Medium - newer framework, fewer resources |

**When to choose:** Starting a major modernization initiative and want Microsoft's latest direction.

#### Option C: WinForms → Avalonia

| Aspect | Details |
|--------|---------|
| **Effort** | Medium (similar to WPF migration) |
| **Skill transfer** | C# + XAML (Avalonia's AXAML is WPF-like) |
| **Incremental?** | No (full rewrite) |
| **Risk** | Low-Medium - Avalonia is mature and growing |

**When to choose:** Need cross-platform (Windows + macOS + Linux).

---

## 2. Migrating from WPF

### Why Migrate?

- Windows-only limitation
- WPF is in maintenance mode (no major new features)
- Want modern Fluent Design appearance
- Need cross-platform support

### Migration Options

#### Option A: WPF → WinUI 3 (Smoothest path)

| Aspect | Details |
|--------|---------|
| **Effort** | Low-Medium (2-4 months for typical app) |
| **Skill transfer** | High - XAML is very similar |
| **Incremental?** | Yes (XAML Islands for hybrid) |
| **Risk** | Low - Microsoft's recommended migration path |

**What transfers:**
- XAML markup (90% compatible, some namespace changes)
- MVVM patterns and ViewModels
- Data binding concepts
- Most C# business logic

**What changes:**
- `System.Windows` → `Microsoft.UI.Xaml` namespaces
- Some controls renamed or API changes
- Deployment model (MSIX preferred)
- No `FlowDocument` / rich document support yet in WinUI 3
- No `DataGrid` built into WinUI 3 (use CommunityToolkit or third-party)

**Strategy:**
1. Audit WPF-specific APIs used (FlowDocument, PrintDialog, D3DImage, etc.)
2. Find WinUI 3 equivalents or workarounds
3. Use Microsoft's [WPF to WinUI migration guide](https://learn.microsoft.com/en-us/windows/apps/winui/winui3/wpf-comparison)
4. Migrate XAML files (mostly find-and-replace namespaces)
5. Update code-behind and view models for API differences

#### Option B: WPF → Avalonia (Cross-platform)

| Aspect | Details |
|--------|---------|
| **Effort** | Medium (3-5 months) |
| **Skill transfer** | High - AXAML is intentionally WPF-like |
| **Incremental?** | No (but can share ViewModels) |
| **Risk** | Low - Avalonia designed as WPF cross-platform |

**What transfers:**
- XAML concepts (95% similar, some syntax differences)
- MVVM pattern, ViewModels, Commands
- Data binding, value converters
- Most styles and templates (with modifications)

**What changes:**
- `xmlns` declarations differ
- Some control names differ (e.g., `StackPanel` → works but some property names change)
- Avalonia uses Skia rendering (visual differences from WPF's DirectX)
- Third-party controls need Avalonia versions

#### Option C: WPF + Blazor Hybrid (Add web UI gradually)

| Aspect | Details |
|--------|---------|
| **Effort** | Low (add incrementally) |
| **Skill transfer** | Adds HTML/CSS/Razor to existing C# skills |
| **Incremental?** | Yes - embed BlazorWebView in WPF |
| **Risk** | Very Low - additive, not destructive |

**Strategy:** Keep WPF shell, add `BlazorWebView` control for new screens. Share Razor components with web app. Gradual migration without full rewrite.

---

## 3. Migrating from MFC

### Why Migrate?

- MFC is legacy (1992) with no modern UI capabilities
- Talent shortage (fewer C++/MFC developers available)
- No GPU acceleration, no modern theming
- Difficult to add accessibility compliance
- Windows-only with dated look and feel

### Migration Options

#### Option A: MFC → Qt (Stay in C++)

| Aspect | Details |
|--------|---------|
| **Effort** | High (6-12 months for complex app) |
| **Skill transfer** | C++ transfers; Qt has different paradigms (signals/slots, QML) |
| **Incremental?** | Limited (can embed Qt widgets in MFC dialog) |
| **Risk** | Medium - significant learning curve but proven result |

**When to choose:** C++ business logic is critical (performance, existing libraries), and team wants to stay in C++.

**Strategy:**
1. Separate business logic from UI (if not already done)
2. Build new Qt UI shell
3. Link existing C++ business logic libraries
4. Migrate dialogs one at a time
5. Use QML for modern UI where applicable

#### Option B: MFC → WPF (with C++/CLI bridge)

| Aspect | Details |
|--------|---------|
| **Effort** | High (6-12 months) |
| **Skill transfer** | Team must learn C# and XAML |
| **Incremental?** | Yes - HwndHost can embed MFC views in WPF |
| **Risk** | Medium - language shift is significant |

**Strategy:**
1. Wrap critical C++ code in C++/CLI or P/Invoke layer
2. Build WPF shell
3. Embed existing MFC views via HwndHost during transition
4. Gradually rewrite MFC views as WPF UserControls
5. Eventually remove MFC dependency

#### Option C: MFC → WinUI 3 (Full rewrite)

| Aspect | Details |
|--------|---------|
| **Effort** | Very High (rewrite) |
| **Skill transfer** | Minimal (different language, different paradigm) |
| **Incremental?** | No |
| **Risk** | High - big bang rewrite risks |

**When to choose:** Only if starting a multi-year modernization project with full management support.

---

## 4. Migrating from Electron

### Why Migrate?

- High memory usage (150-300MB+ per app)
- Large app size (150MB+)
- Slow startup
- Want native performance
- Security concerns (shipping full Chromium)

### Migration Options

#### Option A: Electron → Tauri (Easiest)

| Aspect | Details |
|--------|---------|
| **Effort** | Low-Medium (1-3 months) |
| **Skill transfer** | Frontend JS/TS transfers entirely |
| **Incremental?** | No (new shell, same frontend code) |
| **Risk** | Low - frontend code is reusable |

**What transfers:**
- All frontend code (React, Vue, Svelte, etc.)
- HTML/CSS/JS
- Most npm packages (that don't require Node.js APIs)

**What changes:**
- Node.js backend → Rust backend
- `ipcMain`/`ipcRenderer` → Tauri's `invoke` API
- `electron-store` → Tauri's file system or `tauri-plugin-store`
- `electron-updater` → Tauri's built-in updater
- Need to rewrite any Node.js native modules in Rust

**Results:**
- App size: 150MB+ → 3-10MB
- Memory: 150-300MB → 30-80MB
- Startup: 2-5s → 0.5-1.5s

#### Option B: Electron → WPF/WinUI 3 (Full native)

| Aspect | Details |
|--------|---------|
| **Effort** | Very High (full rewrite, new language) |
| **Skill transfer** | Minimal (JS → C#, HTML → XAML) |
| **Incremental?** | No |
| **Risk** | High |

**When to choose:** Only if you're abandoning cross-platform and want maximum Windows integration.

---

## Effort Estimation Guide

| Migration Path | Small App (<20 screens) | Medium App (20-100 screens) | Large App (100+ screens) |
|---------------|------------------------|----------------------------|-------------------------|
| WinForms → WPF | 1-2 months | 3-6 months | 6-12 months |
| WinForms → WinUI 3 | 2-3 months | 4-8 months | 8-18 months |
| WPF → WinUI 3 | 1-2 months | 2-4 months | 4-8 months |
| WPF → Avalonia | 1-3 months | 3-5 months | 6-12 months |
| MFC → Qt | 3-6 months | 6-12 months | 12-24 months |
| MFC → WPF | 3-6 months | 6-12 months | 12-24 months |
| Electron → Tauri | 1-2 months | 1-3 months | 2-4 months |
| Electron → Native | 3-6 months | 6-12 months | 12-24 months |

*Estimates assume dedicated migration team. Actual time depends on code quality, test coverage, and business logic separation.*

---

## General Migration Best Practices

1. **Separate business logic from UI first** -- makes any migration dramatically easier
2. **Keep the old app running** -- don't stop maintenance while migrating
3. **Migrate screen by screen** -- avoid big-bang rewrites
4. **Use hybrid approaches** where possible (ElementHost, HwndHost, BlazorWebView)
5. **Write tests for business logic** before migrating -- they validate the migration
6. **Budget 30% extra** for unexpected complications
7. **Train the team early** -- language/framework training before migration starts
8. **Don't "improve" during migration** -- migrate first, enhance later

---

*See also: [Decision Flowcharts](decision-flowcharts.md) | [Framework Profiles](../frameworks/) | [Best Picks](../best-picks.md)*
