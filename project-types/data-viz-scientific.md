# Data Visualization & Scientific Applications

> Charts, graphs, 3D plotting, scientific instruments, SCADA, data exploration, research tools

---

## What Defines Data Viz / Scientific Apps?

These applications focus on transforming data into visual insight:

- **High-volume rendering**: Millions of data points plotted in real-time
- **Interactive charts**: Zoom, pan, crosshairs, tooltips, region selection
- **Multiple chart types**: Line, scatter, heatmap, candlestick, contour, 3D surface, polar
- **Scientific computation**: FFT, signal processing, statistical analysis, curve fitting
- **Instrument integration**: Serial ports, GPIB, DAQ cards, lab equipment
- **Data import**: CSV, HDF5, FITS, TDMS, custom binary formats
- **Export**: Publication-quality images (SVG, EPS, high-DPI PNG), data export

---

## Key Technical Requirements

| Requirement | Details |
|-------------|---------|
| **Chart performance** | Render 1M+ points interactively at 30fps+ |
| **GPU-accelerated rendering** | Hardware-accelerated for large datasets |
| **Scientific chart types** | Smith charts, Bode plots, spectrograms, heatmaps |
| **3D visualization** | Surface plots, volume rendering, point clouds |
| **Real-time streaming** | Live data from instruments, sensors, feeds |
| **Computation** | Math libraries, FFT, linear algebra, statistics |
| **Precision** | Double precision throughout, scientific notation, custom axes |
| **Automation** | Scripting (Python preferred), batch processing, headless rendering |

---

## Top Framework Recommendations

### 1. WPF -- Richest Charting Ecosystem

WPF has the most mature charting ecosystem for .NET:

**Charting Libraries:**
| Library | Type | Points Performance | License |
|---------|------|-------------------|---------|
| **SciChart** | Commercial | 1B+ points (GPU) | Commercial ($$$) |
| **LiveCharts2** | Open source | 100K+ points | MIT |
| **OxyPlot** | Open source | 50K+ points | MIT |
| **Syncfusion Charts** | Commercial | 500K+ points | Free community license |
| **DevExpress Charts** | Commercial | 200K+ points | Commercial |
| **Telerik ChartView** | Commercial | 100K+ points | Commercial |
| **ScottPlot** | Open source | 1M+ points | MIT |

**3D Libraries:** HelixToolkit (3D viewport), SharpDX (DirectX interop)

**Best for:** Scientific instruments, financial data, engineering visualization, SCADA dashboards

### 2. Qt -- Scientific & Industrial Standard

Qt powers many scientific and industrial visualization tools:

**Charting Libraries:**
| Library | Type | Strength |
|---------|------|----------|
| **QCustomPlot** | Free | Fast 2D plotting, widely used in academia |
| **Qt Charts** | Qt module | Integrated, good for standard charts |
| **QwtPlot** | Open source | Scientific plotting, scales, markers |
| **VTK (via Qt)** | Open source | 3D scientific visualization (medical, CFD) |
| **ParaView** | Application | Built on VTK + Qt, gold standard for scientific viz |

**Best for:** Lab instruments, industrial SCADA, medical imaging, 3D scientific visualization

### 3. Electron / Web -- Richest Visualization Libraries

The web has the richest data visualization ecosystem:

**Libraries:**
| Library | Type | Strength |
|---------|------|----------|
| **D3.js** | Open source | Most flexible viz library in existence |
| **Plotly.js** | Open source | Publication-quality charts, Dash integration |
| **Three.js** | Open source | 3D visualization, WebGL |
| **Chart.js** | Open source | Simple, beautiful charts |
| **ECharts** | Open source (Apache) | Large dataset support, many chart types |
| **deck.gl** | Open source | GPU-accelerated, geospatial, large datasets |
| **Observable Plot** | Open source | Modern D3 successor |

**Best for:** Interactive dashboards, web-first data exploration, geospatial visualization

### 4. Dear ImGui -- Real-Time Data Plotting

For real-time streaming data visualization:
- **ImPlot**: Purpose-built plotting for Dear ImGui. Handles streaming data at 60fps.
- Extremely lightweight, no framework overhead
- Ideal for live signal monitoring, oscilloscope-style displays
- Used in many scientific instrument UIs

**Best for:** Live signal visualization, oscilloscope UIs, embedded instrument displays

### 5. Python (PyQt/PySide + Matplotlib/PyQtGraph)

Python is the lingua franca of scientific computing:

**Libraries:**
| Library | Type | Strength |
|---------|------|----------|
| **Matplotlib** | Open source | Publication standard, every chart type |
| **PyQtGraph** | Open source | Real-time plotting, fast, Qt-native |
| **Plotly Dash** | Open source | Interactive web-based dashboards |
| **VisPy** | Open source | GPU-accelerated scientific viz |
| **Mayavi** | Open source | 3D scientific visualization |

**Best for:** Research tools, data analysis GUIs, prototyping scientific instruments

---

## 3D Visualization Comparison

| Tool/Library | Framework | Strength | Use Case |
|-------------|-----------|----------|----------|
| **VTK** | Qt / Python | Medical imaging, CFD, FEA | ParaView, 3D Slicer |
| **HelixToolkit** | WPF | .NET 3D viewport | CAD viewers, molecular viz |
| **Three.js** | Electron | Web 3D, easy to learn | Interactive 3D dashboards |
| **OpenGL/Vulkan** | Qt / Win32 | Maximum performance | Custom scientific renderers |
| **Dear ImGui + ImPlot** | C++ | Real-time 3D overlays | Instrument displays |

---

## Frameworks to Avoid for Data Viz/Scientific

| Framework | Why Not |
|-----------|---------|
| **WinForms** | No GPU-accelerated charting. GDI+ too slow for large datasets. |
| **React Native Windows** | No charting ecosystem for native Windows rendering. |
| **MFC** | No modern charting libraries. |
| **.NET MAUI** | Charting ecosystem is minimal compared to WPF. |
| **Uno Platform** | Limited charting support. |

---

## Real-World Scientific/DataViz Apps

| Application | Type | Framework |
|-------------|------|-----------|
| ParaView | Scientific 3D Viz | Qt + VTK |
| 3D Slicer | Medical Imaging | Qt + VTK |
| Wireshark | Network Analysis | Qt |
| MATLAB | Scientific Computing | Java + custom (Qt for some) |
| LabVIEW | Instrument Control | Custom (NI proprietary) |
| National Instruments InstrumentStudio | Instruments | WPF |
| Grafana Desktop | Dashboards | Electron |
| Tableau | Business Analytics | Qt + custom |

---

*See also: [Real-Time Guide](real-time.md) | [Comparison Tables](../comparisons/comparison-tables.md) | [Best Picks](../best-picks.md)*
