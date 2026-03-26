# Kiosk & Embedded Windows Applications

> Point-of-sale, digital signage, self-service terminals, industrial HMIs, info kiosks, ATMs, medical devices

---

## What Defines Kiosk/Embedded Windows Apps?

These applications run on dedicated hardware with specific constraints:

- **Touch-first UI**: Large touch targets, swipe gestures, no keyboard/mouse assumed
- **Fullscreen lockdown**: No taskbar, no alt-tab, no escape to desktop
- **Unattended 24/7 operation**: Must run for days/weeks without human intervention
- **Auto-recovery**: Crash detection, auto-restart, watchdog timers
- **Limited hardware**: Often industrial PCs with weaker specs (Celeron/Atom, 4GB RAM)
- **Peripheral integration**: Receipt printers, barcode scanners, NFC/RFID readers, cash drawers
- **Offline capability**: Must function without network connectivity
- **Security**: Locked down OS (Windows IoT Enterprise), no user access to desktop

---

## Key Technical Requirements

| Requirement | Details |
|-------------|---------|
| **Touch UI** | Finger-friendly (48px+ targets), multi-touch gestures |
| **Kiosk mode** | Fullscreen, disable system keys, prevent alt-tab |
| **Auto-start** | Launch on boot, replace Windows shell |
| **Crash recovery** | Watchdog process, auto-restart on failure |
| **Peripheral I/O** | Serial ports, USB HID, POS peripherals (OPOS/JavaPOS) |
| **Offline data** | Local database (SQLite), sync when online |
| **Remote management** | OTA updates, remote monitoring, log collection |
| **Memory stability** | No memory leaks over 24/7 operation |

---

## Top Framework Recommendations

### 1. Qt -- The Embedded UI Standard

Qt dominates embedded and kiosk:
- **Qt for MCUs**: Extends to even resource-constrained devices
- **Touch handling**: Excellent multi-touch, gesture recognition
- **Kiosk mode**: QWindow::showFullScreen, disable system shortcuts
- **Industrial proven**: ATMs (Wincor Nixdorf), medical devices, automotive HMIs
- **Qt Virtual Keyboard**: On-screen keyboard built-in
- **Remote management**: Qt Remote Objects for monitoring
- **Performance**: Runs well on Intel Atom / ARM hardware

**Production examples:** ATM interfaces, gas station pumps, in-flight entertainment, car dashboards (Tesla used Qt), medical device UIs

### 2. WPF -- Windows Kiosk Standard

WPF is widely deployed in Windows kiosk scenarios:
- **Touch**: Built-in touch/stylus support, manipulation events
- **Kiosk mode**: Set TopMost, WindowStyle=None, disable Windows keys via hooks
- **MVVM**: Clean architecture for long-running applications
- **Third-party controls**: Telerik, DevExpress have touch-optimized controls
- **Windows 10/11 Kiosk Mode**: OS-level lockdown works perfectly with WPF apps
- **Memory**: Stable over long sessions when properly managed

**Production examples:** Retail POS systems, hotel check-in kiosks, museum interactive displays, hospital patient portals

### 3. WinUI 3 -- Modern Windows Kiosks

Microsoft's modern option for Windows kiosks:
- **Fluent Design**: Beautiful, modern touch UI
- **Touch-first**: Designed for touch interaction
- **Windows 10/11 Assigned Access**: Native kiosk mode support
- **Animations**: Smooth, hardware-accelerated transitions
- **Good for**: New kiosk projects targeting Windows 10/11

**Limitations:** Requires Windows 10 1809+. Not suitable for older industrial PCs.

### 4. Flutter -- Beautiful Touch Kiosks

Flutter's touch-first design makes it natural for kiosks:
- **Gesture system**: Sophisticated touch handling built into the framework
- **Animations**: Beautiful material/cupertino animations
- **Custom rendering**: Every pixel under your control
- **Cross-platform**: Same kiosk app on different OS/hardware
- **Hot reload**: Fast development iteration

**Best for:** Consumer-facing kiosks where visual appeal matters (retail, hospitality)

### 5. Electron / Tauri -- Web-Based Kiosks

Web technology for kiosk displays:
- **Electron**: Chromium kiosk mode, full web capabilities, easy content updates
- **Tauri**: Lighter alternative, WebView2 fullscreen mode
- **Web skills**: Large talent pool for UI development
- **Content flexibility**: HTML/CSS for easy layout changes

**Best for:** Digital signage, info kiosks, menu boards, content-heavy displays

---

## Kiosk Mode Implementation Comparison

| Feature | Qt | WPF | WinUI 3 | Flutter | Electron |
|---------|-----|-----|---------|---------|----------|
| **Fullscreen** | showFullScreen() | WindowState.Maximized | AppWindow.SetPresenter | SystemChrome.setEnabledSystemUIMode | BrowserWindow fullscreen |
| **Disable Alt-Tab** | Low-level key hook | Low-level key hook | Assigned Access | Platform channel | globalShortcut.register |
| **On-screen keyboard** | Qt Virtual Keyboard | TabTip.exe / custom | Touch Keyboard | Custom / platform | Virtual keyboard libs |
| **Auto-restart** | QProcess watchdog | Windows Service watchdog | Same | Same | Same |
| **Touch gestures** | QGestureRecognizer | ManipulationDelta | PointerRoutedEvents | GestureDetector | hammer.js |
| **Peripheral access** | QSerialPort | System.IO.Ports | Limited | Platform channels | serialport npm |

---

## Hardware Considerations

| Hardware Tier | Typical Specs | Recommended Frameworks |
|--------------|--------------|----------------------|
| **Low-end industrial** | Atom/Celeron, 2-4GB RAM, eMMC | Qt, Win32, WinForms |
| **Mid-range kiosk** | i3/i5, 8GB RAM, SSD | Qt, WPF, Flutter, Tauri |
| **High-end retail** | i5/i7, 16GB RAM, SSD | Any framework works |
| **ARM-based** | ARM64, 4GB RAM | Qt, Flutter (if Windows ARM) |

---

## Frameworks to Avoid for Kiosk/Embedded

| Framework | Why Not |
|-----------|---------|
| **Dear ImGui** | No touch support, no accessibility, wrong paradigm |
| **React Native Windows** | Immature, poor touch handling on Windows |
| **MFC** | Dated UI, poor touch support |
| **.NET MAUI** | Overhead for single-platform kiosk, limited peripheral access |
| **GTK** | Windows touch support is poor |

---

## Windows Kiosk Deployment Tips

1. **Use Windows IoT Enterprise LTSC** for maximum stability (10-year support)
2. **Assigned Access** (Settings → Accounts → Kiosk) locks to single app
3. **Shell Launcher v2** replaces explorer.exe with your app
4. **Group Policy** to disable Ctrl+Alt+Del, Task Manager, etc.
5. **Watchdog service** to monitor and restart your app on crash
6. **Unified Write Filter (UWF)** protects disk from corruption on power loss
7. **Windows Update for Business** for controlled update rollouts

---

*See also: [Real-Time Guide](real-time.md) | [Comparison Tables](../comparisons/comparison-tables.md) | [Best Picks](../best-picks.md)*
