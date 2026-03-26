# Utility & System Tools

> System tray apps, file managers, clipboard managers, disk tools, shell extensions, admin tools, launchers

---

## What Defines Utility/System Tools?

Utilities are small, focused applications that enhance or manage the operating system:

- **Minimal footprint**: Should use <50MB RAM, ideally <20MB
- **Fast startup**: Instant or near-instant launch (<500ms)
- **System integration**: System tray, shell context menus, hotkeys, startup registration
- **Elevated privileges**: Some require admin rights (disk tools, service managers)
- **Background operation**: Run silently, activate on demand
- **Single-purpose**: Do one thing well
- **Portable option**: Run without installation (from USB, no registry)

---

## Key Technical Requirements

| Requirement | Details |
|-------------|---------|
| **System tray** | NotifyIcon with context menu, balloon notifications |
| **Global hotkeys** | Register system-wide keyboard shortcuts |
| **Shell integration** | Context menu entries, file associations |
| **Auto-start** | Registry run key or startup folder |
| **Single instance** | Mutex-based single instance enforcement |
| **Admin elevation** | UAC manifest, running as admin when needed |
| **Minimal dependencies** | Ideally no runtime requirements |
| **Portable mode** | Settings in app directory, no installation needed |

---

## Top Framework Recommendations

### 1. Win32 API (C/C++) -- Absolute Minimum Overhead

For utilities where every byte and millisecond counts:
- **App size**: 50KB-2MB (native, no dependencies)
- **Memory**: 2-10MB
- **Startup**: Instant
- **System tray**: Native Shell_NotifyIcon API
- **Shell integration**: Native COM shell extensions
- **PowerToys**: Microsoft's own utilities use Win32/C++

**Best for:** System-level utilities, shell extensions, driver UIs, background services with UI

### 2. WinForms -- Quick & Simple

The simplest .NET option for utilities:
- **NotifyIcon**: Built-in system tray component, drag-and-drop in designer
- **App size**: 3-10MB (framework-dependent) or 50-70MB (self-contained)
- **Startup**: 0.5-1s
- **Development speed**: Fastest time-to-working-app of any .NET framework
- **Single-file publish**: Package as single .exe
- **Examples**: Many internal IT tools, simple config editors

**Best for:** Quick internal utilities, IT admin tools, simple tray apps

### 3. Qt -- Cross-Platform Utilities

When your utility needs to work on Windows, macOS, and Linux:
- **QSystemTrayIcon**: Cross-platform system tray
- **App size**: 15-40MB (with Qt DLLs)
- **QHotkey**: Global hotkey registration
- **Examples**: Flameshot (screenshot tool), KeePassXC (password manager)

**Best for:** Cross-platform utilities, password managers, screenshot tools

### 4. Tauri -- Modern Lightweight Utilities

Lightweight web-based utilities:
- **System tray**: Built-in tray support
- **App size**: 3-10MB
- **Auto-updater**: Built-in
- **Web UI**: Modern-looking UIs with web tech
- **Rust backend**: Fast file operations, system integration

**Best for:** Modern-looking utilities with web UI, cross-platform small tools

### 5. WPF -- When Utilities Need Rich UI

For utilities that need more than basic forms:
- **System tray**: Via Hardcodet.NotifyIcon.Wpf package
- **Rich UI**: When your utility needs animations, custom controls, data visualization
- **Examples**: Snipping Tool (Windows 11), various settings panels

**Best for:** Settings panels, dashboards, utilities with complex UI needs

---

## System Integration Comparison

| Feature | Win32 | WinForms | WPF | Qt | Tauri | Electron |
|---------|-------|----------|-----|-----|-------|----------|
| **System tray** | Native | Built-in | NuGet pkg | Built-in | Built-in | NuGet (tray) |
| **Global hotkeys** | Native | P/Invoke | P/Invoke | QHotkey | Built-in | globalShortcut |
| **Shell context menu** | Native COM | Manual reg | Manual reg | Manual | No | No |
| **Auto-start** | Registry | Registry | Registry | Registry | Built-in | Auto-launch |
| **Admin elevation** | Manifest | Manifest | Manifest | Manifest | No | No |
| **File associations** | Native | Registry | Registry | Registry | No | electron-builder |
| **Single instance** | Mutex | Mutex | Mutex | QLockFile | Built-in | app.requestSingleInstanceLock |
| **Portable mode** | Easy | Easy | Easy | Easy | Config | Complex |
| **Min app size** | ~50KB | ~3MB FDD | ~5MB FDD | ~15MB | ~3MB | ~150MB |
| **Min RAM** | ~2MB | ~25MB | ~50MB | ~20MB | ~30MB | ~150MB |

---

## Frameworks to Avoid for Utilities

| Framework | Why Not |
|-----------|---------|
| **Electron** | 150MB+ for a tray app is absurd. 150MB+ RAM baseline. |
| **.NET MAUI** | No system tray support. Overkill for simple utilities. |
| **Uno Platform** | Too heavy for system utilities. |
| **React Native Windows** | No system integration features. |
| **Flutter** | No system tray support (without plugins). Heavy for utilities. |
| **Blazor Hybrid** | WebView2 overhead for a tray app is wasteful. |

---

## Real-World Utility Apps by Framework

| Application | Type | Framework | Size |
|-------------|------|-----------|------|
| PowerToys | System Utilities | Win32 / WPF | ~100MB |
| 7-Zip | File Archiver | Win32 | ~1MB |
| Notepad++ | Text Editor | Win32 (Scintilla) | ~4MB |
| WinRAR | File Archiver | Win32 | ~3MB |
| ShareX | Screenshot/Upload | WinForms | ~10MB |
| Greenshot | Screenshot | WinForms | ~5MB |
| KeePassXC | Password Manager | Qt | ~30MB |
| Flameshot | Screenshot | Qt | ~20MB |
| Files App | File Manager | WinUI 3 | ~50MB |
| EarTrumpet | Volume Control | WPF | ~15MB |
| QuickLook | File Preview | WPF | ~20MB |

---

*See also: [Comparison Tables](../comparisons/comparison-tables.md) | [Recommendation Matrix](../comparisons/recommendation-matrix.md) | [Best Picks](../best-picks.md)*
