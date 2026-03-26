# MFC (Microsoft Foundation Classes)

> Microsoft's venerable C++ framework wrapping Win32 -- legacy but still maintained for existing codebases.

## Overview

Microsoft Foundation Classes (MFC) is a C++ class library that wraps the Win32 API into an object-oriented framework. Released in 1992 with Visual C++ 1.0, MFC was the dominant Windows desktop development framework throughout the 1990s and early 2000s. It introduced the Document/View architecture pattern and provided C++ wrappers for windows, dialogs, controls, GDI graphics, and more.

MFC is still shipped with Visual Studio and receives maintenance updates, but no significant new features have been added in years. Microsoft's focus has shifted to .NET frameworks (WPF, WinUI 3) and web technologies. MFC exists today primarily for maintaining the millions of lines of legacy MFC code still running in enterprise and industrial settings.

New projects should not use MFC unless they must integrate deeply with an existing MFC codebase.

## Key Facts

| Attribute | Value |
|-----------|-------|
| Primary Language(s) | C++ |
| Markup/UI Language | Resource scripts (.rc) / MFC classes |
| Rendering Model | GDI/GDI+ (Win32 wrapped) |
| First Stable Release | 1992 |
| Current Stable Version | 14.x (Visual Studio 2022) |
| License | Visual Studio license (ships with VS) |
| Corporate Backing | Microsoft (maintenance only) |
| Platform Support | Windows only |
| GitHub Stars | N/A (proprietary, ships with VS) |
| Package Ecosystem | vcpkg (limited MFC-specific packages) |

## Architecture & Rendering

MFC uses a Document/View architecture:

1. **CWinApp**: Application class, owns the message loop
2. **CDocument**: Data model (the "document")
3. **CView**: Renders the document to screen
4. **CFrameWnd**: Window frame (SDI) or CMDIFrameWnd (MDI)
5. **Message maps**: Macro-based message routing (MFC's alternative to virtual functions)

Rendering uses GDI via CDC (Device Context) wrappers. While Direct2D can be used manually, MFC provides no built-in GPU acceleration.

The architecture was innovative in 1992 but feels dated compared to modern patterns like MVVM, reactive programming, or component-based architectures.

## Performance Profile

- **Cold startup**: ~0.3-0.8 seconds (fast, native C++)
- **Memory baseline**: ~10-25 MB (less than .NET frameworks)
- **Frame rate**: Limited by GDI (CPU-rendered); Direct2D possible with custom work
- **Threading**: CWinThread, AfxBeginThread, worker threads
- **No GC**: Manual memory management (no garbage collection pauses)

MFC apps are fast to start and light on memory, but the GDI rendering is CPU-bound and cannot match modern GPU-accelerated frameworks.

## Developer Experience

- **IDE**: Visual Studio (only option with full MFC support)
- **Hot Reload**: None
- **Visual Designer**: Resource Editor in Visual Studio (dialogs, menus, toolbars)
- **Learning Curve**: High (4/5) -- MFC macros (MESSAGE_MAP, DECLARE_DYNAMIC, etc.) are cryptic
- **Documentation**: Adequate but dated (MSDN archives); few modern tutorials
- **Debugging**: Visual Studio's excellent C++ debugger

MFC's macro-based message handling (BEGIN_MESSAGE_MAP, ON_COMMAND, etc.) was clever in 1992 but produces cryptic errors and is difficult for modern developers to learn. The "MFC wizard" in Visual Studio generates boilerplate code.

## Ecosystem & Community

- **Third-party controls**: BCGControlBar, Codejock (commercial MFC control suites)
- **Feature Packs**: MFC Feature Pack added ribbon, docking, visual themes (VS 2008+)
- **Community**: Shrinking; mostly maintenance-focused developers
- **Stack Overflow**: Legacy questions; few new questions being asked
- **CodeProject**: Historic repository of MFC articles and samples

## Distribution & Deployment

- **App size**: 2-10 MB (with MFC DLLs) or ~5 MB (static link)
- **Packaging**: MSI, standalone .exe
- **Self-contained**: Yes (static linking removes DLL dependency)
- **Auto-update**: None built-in
- **Portable**: Yes (static linked)
- **MFC runtime**: Can use shared MFC DLLs or static linking

## Strengths

- Fast startup and low memory usage (native C++)
- Ships with Visual Studio (no additional cost)
- Document/View pattern provides structure for document-centric apps
- Feature Pack adds modern ribbon UI, docking panels, visual themes
- Enormous existing codebase (millions of LOC in production)
- Static linking produces self-contained executables
- Visual Studio Resource Editor for dialog design
- BCGControlBar/Codejock provide professional control suites

## Weaknesses

- Legacy technology (1992) -- not recommended for new projects
- No GPU acceleration (GDI-based rendering)
- Cryptic macro-based message handling
- No data binding, no MVVM, no modern patterns
- Shrinking developer community and talent pool
- No cross-platform support
- Modern UI (Fluent Design, animations) is extremely difficult
- Documentation is dated; few modern learning resources
- No accessibility framework (screen reader support is manual)
- Memory leaks common without careful management
- Debugging message map issues can be painful

## Notable Applications

MFC was used extensively in the 1990s-2000s. Many legacy applications still run MFC:

| Application | Type | Status |
|-------------|------|--------|
| **Visual Studio** (pre-2010) | IDE | Migrated to WPF |
| **Microsoft Office** (pre-ribbon) | Office suite | Migrated to custom frameworks |
| **Many SCADA/HMI systems** | Industrial control | Still in production |
| **CAD/CAM applications** | Engineering | Some still MFC-based |
| **Financial trading platforms** | Trading | Migrating to WPF/Qt |
| **Medical device software** | Healthcare | Regulated, slow to migrate |

## Best Suited For

| Category | Rating | Notes |
|----------|--------|-------|
| Real-Time | Fair | Fast native code, but GDI rendering limits frame rate |
| Enterprise/LOB | Fair | Document/View works, but development is slow vs modern frameworks |
| Creative/Media | Poor | GDI is inadequate for modern creative tools |
| Dev Tools | Fair | Can embed Scintilla, but dated overall |
| Data Viz/Scientific | Fair | No modern charting; custom GDI drawing possible |
| Utility/System | Good | Low footprint, native integration |
| Kiosk/Embedded | Fair | Works but touch support is manual |

## Verdict

MFC is a legacy framework that should only be used for maintaining existing MFC applications. For new projects, use Qt (if staying in C++) or WPF/WinUI 3 (if willing to use C#). If you have a large MFC codebase, consider incremental migration to Qt or WPF via embedding (see [Migration Guide](../decision-guides/migration-guide.md)). MFC's continued maintenance in Visual Studio ensures existing apps will keep working, but investing in new MFC development is not advisable.
