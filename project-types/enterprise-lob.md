# Enterprise / Line-of-Business Applications

> Data entry forms, CRUD apps, reporting dashboards, role-based UIs, ERP/CRM clients

---

## What Defines Enterprise/LOB Apps?

Enterprise LOB applications are the workhorses of business software. They typically feature:

- Complex forms with validation, data binding, and business rules
- Data grids displaying thousands of rows with sorting, filtering, grouping
- Master-detail views, tabbed interfaces, navigation panels
- Role-based access control integrated with Active Directory / Entra ID
- Printing, PDF generation, and reporting (Crystal Reports, SSRS, FastReport)
- Database connectivity (SQL Server, Oracle, PostgreSQL)
- Long-lived applications (8+ hour work sessions, must not leak memory)

---

## Key Technical Requirements

| Requirement | Details |
|-------------|---------|
| **Data Binding** | Two-way binding, validation, error display, change tracking |
| **Data Grids** | Virtualized grids handling 100K+ rows, inline editing, export to Excel |
| **Forms Engine** | Complex layouts, dynamic fields, conditional visibility |
| **Authentication** | Windows Auth, SAML, OAuth/OIDC, Azure AD/Entra integration |
| **Printing** | Print preview, page layout, headers/footers, direct printer control |
| **Reporting** | Embedded report viewers, chart generation, PDF export |
| **Offline Support** | Local data caching, sync when online, SQLite/LiteDB |
| **Deployment** | ClickOnce, MSIX, or MSI for enterprise distribution via SCCM/Intune |

---

## Top Framework Recommendations

### 1. WPF -- The Enterprise Champion

**Why it dominates Enterprise/LOB:**
- The most mature data binding system in any desktop framework (INotifyPropertyChanged, ICollectionView, DataTemplates)
- MVVM pattern provides clean separation of concerns, testability
- Third-party control ecosystems are unmatched: DevExpress, Telerik, Syncfusion, Infragistics, ComponentOne all offer 100+ enterprise controls
- Printing subsystem (FlowDocument, FixedDocument, DocumentViewer) is built-in and production-grade
- Crystal Reports, FastReport, Stimulsoft all have WPF integrations
- 18+ years of enterprise deployment experience
- Azure AD/Entra authentication via MSAL.NET
- ClickOnce deployment still works; MSIX is modern alternative

**Limitations:** Windows-only. XAML learning curve for new developers.

### 2. WinUI 3 -- The Modern Successor

**Why it's growing in Enterprise:**
- Microsoft's recommended path for new Windows desktop apps
- Fluent Design looks modern and professional
- Same XAML skills as WPF (transferable)
- Windows App SDK provides native Windows integration
- Growing third-party control support (Syncfusion, Telerik adding WinUI controls)

**Limitations:** Younger ecosystem, fewer third-party controls than WPF. Some WPF features not yet ported. Windows 10 1809+ only.

### 3. Electron -- Cross-Platform Enterprise

**Why enterprise teams choose it:**
- Web developers can build desktop apps (largest talent pool)
- Cross-platform (Windows, macOS, Linux) from single codebase
- Rich ecosystem: AG Grid, Handsontable, PrimeReact for data grids
- Mature: Teams, Slack, 1Password all prove enterprise viability
- Easy integration with REST/GraphQL APIs

**Limitations:** 150MB+ app size. Higher memory usage. Not ideal for offline-heavy workflows.

### 4. Blazor Hybrid -- Web Skills, Desktop Power

**Why it fits Enterprise:**
- C# + HTML/CSS -- reuse web UI components in desktop app
- Access to local file system, databases, hardware (unlike Blazor Server/WASM)
- Share components with existing Blazor web applications
- Hosted in MAUI or WPF shell
- Full .NET BCL access for business logic

**Limitations:** WebView2 rendering (not native feel). Relatively new. Smaller control ecosystem than WPF.

### 5. Tauri -- Lightweight Cross-Platform

**Why it's emerging for Enterprise:**
- 10-20x smaller than Electron (3-10MB vs 150MB+)
- Rust backend for secure, performant business logic
- Web frontend (React, Vue, Angular) for familiar UI development
- Built-in auto-updater, system tray, file dialogs
- Growing adoption in enterprise tools

**Limitations:** Rust learning curve for backend. WebView rendering inconsistencies across OS versions.

---

## Frameworks to Avoid for Enterprise/LOB

| Framework | Why Not |
|-----------|---------|
| **Dear ImGui** | No forms, no data binding, no accessibility. Designed for dev tools, not business apps. |
| **Win32 API** | Development cost is 5-10x higher for forms-heavy apps. No built-in data binding. |
| **React Native Windows** | Immature for complex desktop LOB. Limited control ecosystem. |
| **Flutter** | Limited enterprise control vendors. Data grid situation is weak compared to WPF/Electron. |

---

## Enterprise Deployment Considerations

| Method | Best For | Frameworks |
|--------|----------|------------|
| **MSIX** | Modern managed deployment via Microsoft Store or Intune | WPF, WinUI 3, MAUI, Electron, Tauri |
| **ClickOnce** | Simple self-updating deployment, legacy but works | WPF, WinForms |
| **MSI/WiX** | Traditional IT-managed deployment via SCCM | All frameworks |
| **Squirrel/Velopack** | Auto-updating without admin rights | WPF, WinForms, Avalonia |
| **electron-updater** | Built-in Electron auto-update | Electron |
| **Tauri updater** | Built-in Tauri auto-update | Tauri |

---

## Real-World Enterprise Examples

| Application | Framework | Category |
|-------------|-----------|----------|
| Bloomberg Terminal (parts) | WPF | Financial |
| UBS trading platform | WPF | Financial |
| SAP GUI for Windows | WinForms / custom | ERP |
| Microsoft Teams | Electron → Edge WebView2 | Communication |
| Slack | Electron | Communication |
| 1Password | Electron | Security |
| AutoCAD (ribbon/panels) | WPF | Engineering |

---

*See also: [Comparison Tables](../comparisons/comparison-tables.md) | [Recommendation Matrix](../comparisons/recommendation-matrix.md) | [Best Picks](../best-picks.md)*
