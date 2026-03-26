# Decision Flowcharts

> Interactive decision trees to help you choose the right framework.
> These diagrams use [Mermaid](https://mermaid.js.org/) syntax and render in GitHub, VS Code, and most modern markdown viewers.

---

## 1. Primary Decision Tree: "Which Framework Should I Choose?"

```mermaid
flowchart TD
    START([What type of app are you building?]) --> RT{Real-Time / Low Latency?}
    START --> ENTERPRISE{Enterprise / LOB?}
    START --> CREATIVE{Creative / Media?}
    START --> DEVTOOL{Developer Tool?}
    START --> UTILITY{Utility / System Tool?}
    START --> KIOSK{Kiosk / Embedded?}
    START --> DATAVIZ{Data Viz / Scientific?}

    RT --> RT_LANG{Your team's language?}
    RT_LANG -->|C++| RT_CPP{Need full app framework?}
    RT_CPP -->|Yes| QT_RT[Qt]
    RT_CPP -->|No / Tool UI only| IMGUI_RT[Dear ImGui]
    RT_LANG -->|C# / .NET| RT_XPLAT{Cross-platform needed?}
    RT_XPLAT -->|Yes| AVALONIA_RT[Avalonia]
    RT_XPLAT -->|No| WPF_RT[WPF]
    RT_LANG -->|JS / TS| TAURI_RT[Tauri with WebGL]

    ENTERPRISE --> ENT_LANG{Your team's language?}
    ENT_LANG -->|C# / .NET| ENT_MODERN{Modern UI or proven stability?}
    ENT_MODERN -->|Proven| WPF_ENT[WPF]
    ENT_MODERN -->|Modern| WINUI_ENT[WinUI 3]
    ENT_LANG -->|JS / TS| ENT_SIZE{App size matters?}
    ENT_SIZE -->|No| ELECTRON_ENT[Electron]
    ENT_SIZE -->|Yes| TAURI_ENT[Tauri]
    ENT_LANG -->|C# + Web skills| BLAZOR_ENT[Blazor Hybrid]

    CREATIVE --> CR_LANG{Your team's language?}
    CR_LANG -->|C++| QT_CR[Qt]
    CR_LANG -->|C# / .NET| WPF_CR[WPF or Avalonia]
    CR_LANG -->|Game engine embedded| IMGUI_CR[Dear ImGui]

    DEVTOOL --> DT_XPLAT{Cross-platform needed?}
    DT_XPLAT -->|Yes| DT_TYPE{Type of dev tool?}
    DT_TYPE -->|IDE / Editor| ELECTRON_DT[Electron + Monaco]
    DT_TYPE -->|Profiler / Debugger| IMGUI_DT[Dear ImGui]
    DT_TYPE -->|Lightweight tool| TAURI_DT[Tauri]
    DT_XPLAT -->|No / Windows only| WPF_DT[WPF]

    UTILITY --> UT_SIZE{Footprint priority?}
    UT_SIZE -->|Absolute minimum| WIN32_UT[Win32 API]
    UT_SIZE -->|Small + fast dev| WINFORMS_UT[WinForms]
    UT_SIZE -->|Cross-platform| UT_XPLAT{Web UI ok?}
    UT_XPLAT -->|Yes| TAURI_UT[Tauri]
    UT_XPLAT -->|No| QT_UT[Qt]

    KIOSK --> K_HW{Hardware constraints?}
    K_HW -->|Low-end / Industrial| QT_K[Qt]
    K_HW -->|Standard Windows PC| K_UI{UI complexity?}
    K_UI -->|Rich / Animated| FLUTTER_K[Flutter or WPF]
    K_UI -->|Web content / Signage| ELECTRON_K[Electron or Tauri]

    DATAVIZ --> DV_LANG{Your team's language?}
    DV_LANG -->|C# / .NET| WPF_DV[WPF + SciChart/LiveCharts]
    DV_LANG -->|C++ / Python| QT_DV[Qt + PyQtGraph/VTK]
    DV_LANG -->|JS / TS| ELECTRON_DV[Electron + D3/Plotly]
    DV_LANG -->|Real-time streaming| IMGUI_DV[Dear ImGui + ImPlot]

    style QT_RT fill:#4CAF50,color:#fff
    style QT_CR fill:#4CAF50,color:#fff
    style QT_K fill:#4CAF50,color:#fff
    style QT_UT fill:#4CAF50,color:#fff
    style QT_DV fill:#4CAF50,color:#fff
    style WPF_RT fill:#2196F3,color:#fff
    style WPF_ENT fill:#2196F3,color:#fff
    style WPF_CR fill:#2196F3,color:#fff
    style WPF_DT fill:#2196F3,color:#fff
    style WPF_DV fill:#2196F3,color:#fff
    style ELECTRON_ENT fill:#FF9800,color:#fff
    style ELECTRON_DT fill:#FF9800,color:#fff
    style ELECTRON_DV fill:#FF9800,color:#fff
    style ELECTRON_K fill:#FF9800,color:#fff
    style TAURI_RT fill:#9C27B0,color:#fff
    style TAURI_ENT fill:#9C27B0,color:#fff
    style TAURI_DT fill:#9C27B0,color:#fff
    style TAURI_UT fill:#9C27B0,color:#fff
    style IMGUI_RT fill:#F44336,color:#fff
    style IMGUI_CR fill:#F44336,color:#fff
    style IMGUI_DT fill:#F44336,color:#fff
    style IMGUI_DV fill:#F44336,color:#fff
```

---

## 2. Real-Time Specific Decision Tree

```mermaid
flowchart TD
    START([What's your RT latency requirement?]) --> BUDGET{Frame budget?}

    BUDGET -->|"< 8ms (120fps+)"| ULTRA[Ultra-low latency]
    BUDGET -->|"8-16ms (60fps)"| SMOOTH[Smooth real-time]
    BUDGET -->|"16-100ms (10-60fps)"| MODERATE[Moderate real-time]
    BUDGET -->|"> 100ms (1-10fps)"| RELAXED[Relaxed / Dashboard]

    ULTRA --> ULTRA_GC{Can avoid GC?}
    ULTRA_GC -->|Yes - C++| ULTRA_TYPE{Application type?}
    ULTRA_TYPE -->|Full app| QT_U[Qt C++ / QML]
    ULTRA_TYPE -->|Tool overlay| IMGUI_U[Dear ImGui]
    ULTRA_TYPE -->|Maximum control| WIN32_U[Win32 + DirectX]
    ULTRA_GC -->|No - must use managed| ULTRA_WARN[⚠ GC pauses will occur - consider C++]

    SMOOTH --> SMOOTH_LANG{Language preference?}
    SMOOTH_LANG -->|C++| QT_S[Qt]
    SMOOTH_LANG -->|C#| SMOOTH_XPLAT{Cross-platform?}
    SMOOTH_XPLAT -->|Yes| AVALONIA_S[Avalonia]
    SMOOTH_XPLAT -->|No| WPF_S[WPF with composition thread]
    SMOOTH_LANG -->|Dart| FLUTTER_S[Flutter]

    MODERATE --> MOD_LANG{Language preference?}
    MOD_LANG -->|C#| WPF_M[WPF or WinUI 3]
    MOD_LANG -->|C++| QT_M[Qt]
    MOD_LANG -->|JS/TS| TAURI_M[Tauri]
    MOD_LANG -->|Dart| FLUTTER_M[Flutter]

    RELAXED --> REL_LANG{Language preference?}
    REL_LANG -->|Any .NET| WPF_R[WPF or Blazor Hybrid]
    REL_LANG -->|JS/TS| ELECTRON_R[Electron]
    REL_LANG -->|Any| ANY_R[Almost any framework works at this tier]

    style ULTRA fill:#F44336,color:#fff
    style SMOOTH fill:#FF9800,color:#fff
    style MODERATE fill:#FFC107,color:#000
    style RELAXED fill:#4CAF50,color:#fff
    style ULTRA_WARN fill:#F44336,color:#fff
```

---

## 3. Enterprise/LOB Decision Tree

```mermaid
flowchart TD
    START([Enterprise / LOB Application]) --> EXISTING{Existing codebase?}

    EXISTING -->|New project| NEW_TEAM{Team's primary skills?}
    EXISTING -->|Migrating from WinForms| MIG_WF[See Migration Guide]
    EXISTING -->|Migrating from WPF| MIG_WPF[See Migration Guide]
    EXISTING -->|Migrating from Web app| MIG_WEB{Want desktop features?}
    MIG_WEB -->|Local file/DB access| BLAZOR_E[Blazor Hybrid]
    MIG_WEB -->|Full desktop app| ELECTRON_E[Electron or Tauri]

    NEW_TEAM -->|C# / .NET| DOTNET_PATH{Priority?}
    DOTNET_PATH -->|Maximum ecosystem / proven| WPF_E[WPF]
    DOTNET_PATH -->|Modern UI / new Microsoft direction| WINUI_E[WinUI 3]
    DOTNET_PATH -->|Cross-platform needed| XPLAT_DOTNET{Platforms?}
    XPLAT_DOTNET -->|Windows + macOS + Linux| AVALONIA_E[Avalonia]
    XPLAT_DOTNET -->|Windows + Mobile| MAUI_E[.NET MAUI]

    NEW_TEAM -->|JavaScript / TypeScript| JS_PATH{Deployment size concern?}
    JS_PATH -->|No - ecosystem matters more| ELECTRON_E2[Electron]
    JS_PATH -->|Yes - want lightweight| TAURI_E2[Tauri]

    NEW_TEAM -->|C++| QT_E[Qt]
    NEW_TEAM -->|Python| PYQT_E[PyQt / PySide]

    style WPF_E fill:#2196F3,color:#fff
    style WINUI_E fill:#2196F3,color:#fff
    style ELECTRON_E fill:#FF9800,color:#fff
    style ELECTRON_E2 fill:#FF9800,color:#fff
    style BLAZOR_E fill:#673AB7,color:#fff
```

---

## 4. Cross-Platform vs Windows-Only Decision Tree

```mermaid
flowchart TD
    START([Do you need cross-platform?]) --> XPLAT{Target platforms?}

    XPLAT -->|Windows only| WIN_ONLY{Framework preference?}
    WIN_ONLY -->|.NET modern| WINUI[WinUI 3]
    WIN_ONLY -->|.NET mature| WPF[WPF]
    WIN_ONLY -->|.NET simple| WINFORMS[WinForms]
    WIN_ONLY -->|C++ performance| WIN32[Win32/Qt]

    XPLAT -->|"Windows + macOS + Linux"| DESKTOP_ALL{Language?}
    DESKTOP_ALL -->|C#| AVA[Avalonia]
    DESKTOP_ALL -->|C++| QT[Qt]
    DESKTOP_ALL -->|JS/TS - rich ecosystem| ELECTRON[Electron]
    DESKTOP_ALL -->|JS/TS - lightweight| TAURI[Tauri]
    DESKTOP_ALL -->|Dart| FLUTTER[Flutter]

    XPLAT -->|"Desktop + Mobile"| MOBILE_TOO{Language?}
    MOBILE_TOO -->|C#| MOBILE_CS{Priority?}
    MOBILE_CS -->|Microsoft ecosystem| MAUI[.NET MAUI]
    MOBILE_CS -->|Maximum reach + Web| UNO[Uno Platform]
    MOBILE_TOO -->|JS/TS| RN[React Native + RN Windows]
    MOBILE_TOO -->|Dart| FLUTTER2[Flutter]
    MOBILE_TOO -->|C++| QT2[Qt]

    XPLAT -->|"Desktop + Web"| WEB_TOO{Language?}
    WEB_TOO -->|C#| UNO2[Uno Platform WASM]
    WEB_TOO -->|JS/TS| ELECTRON2[Electron desktop + Web app]
    WEB_TOO -->|Dart| FLUTTER3[Flutter Web + Desktop]

    style WPF fill:#2196F3,color:#fff
    style WINUI fill:#2196F3,color:#fff
    style AVA fill:#2196F3,color:#fff
    style QT fill:#4CAF50,color:#fff
    style ELECTRON fill:#FF9800,color:#fff
    style TAURI fill:#9C27B0,color:#fff
    style FLUTTER fill:#03A9F4,color:#fff
    style FLUTTER2 fill:#03A9F4,color:#fff
```

---

## 5. Team Language Background Decision Tree

```mermaid
flowchart TD
    START([What does your team know best?]) --> LANG{Primary language?}

    LANG -->|C# / .NET| CS{What kind of app?}
    CS -->|Enterprise / Forms| CS_ENT{Modern or proven?}
    CS_ENT -->|Proven, maximum ecosystem| WPF[WPF ✓]
    CS_ENT -->|Modern, Microsoft direction| WINUI[WinUI 3]
    CS -->|Cross-platform desktop| AVA[Avalonia ✓]
    CS -->|Desktop + Mobile| MAUI[.NET MAUI]
    CS -->|Quick utility| WINFORMS[WinForms ✓]
    CS -->|Web skills + desktop| BLAZOR[Blazor Hybrid]

    LANG -->|C++| CPP{What kind of app?}
    CPP -->|Full featured app| QT[Qt ✓]
    CPP -->|Tool / debug UI| IMGUI[Dear ImGui ✓]
    CPP -->|System-level / minimal| WIN32[Win32 API]
    CPP -->|Legacy maintenance| MFC[MFC]

    LANG -->|JavaScript / TypeScript| JS{Priority?}
    JS -->|Maximum ecosystem| ELECTRON[Electron ✓]
    JS -->|Lightweight / modern| TAURI[Tauri ✓]
    JS -->|Native controls| RNW[React Native Windows]

    LANG -->|Dart| DART[Flutter ✓]

    LANG -->|Python| PY{What kind of app?}
    PY -->|Scientific / Data| PYQT_SCI[PyQt + Matplotlib/PyQtGraph]
    PY -->|General desktop| PYQT[PyQt / PySide ✓]
    PY -->|Quick prototype| TKINTER[Tkinter for prototype → Qt for production]

    LANG -->|Rust| RUST[Tauri ✓]

    style WPF fill:#2196F3,color:#fff
    style QT fill:#4CAF50,color:#fff
    style ELECTRON fill:#FF9800,color:#fff
    style TAURI fill:#9C27B0,color:#fff
    style DART fill:#03A9F4,color:#fff
    style IMGUI fill:#F44336,color:#fff
    style AVA fill:#2196F3,color:#fff
```

---

## How to Read These Flowcharts

1. **Start at the top** with your primary constraint (app type, platform needs, or team skills)
2. **Follow the branches** answering each question honestly
3. **The leaf nodes** (colored boxes) are your recommended frameworks
4. **Color coding**:
   - 🔵 Blue = .NET ecosystem (WPF, WinUI, Avalonia)
   - 🟢 Green = Qt / C++
   - 🟠 Orange = Electron
   - 🟣 Purple = Tauri
   - 🔴 Red = Dear ImGui
   - 🔵 Light Blue = Flutter

5. **Cross-reference** your result with the [Recommendation Matrix](../comparisons/recommendation-matrix.md) and the relevant [Project-Type Guide](../project-types/) for detailed analysis.

---

*See also: [Migration Guide](migration-guide.md) | [Best Picks](../best-picks.md) | [Comparison Tables](../comparisons/comparison-tables.md)*
