<p align="center">
  <img src="https://raw.githubusercontent.com/DataLab-Platform/DataLab/main/doc/images/DataLab-Overview.png" alt="DataLab Overview"/>
</p>

**DataLab** is an open-source scientific platform for 1D signal and 2D image processing and visualization, designed to support advanced analysis workflows in research and industry.  
Built on top of proven Python libraries (NumPy, SciPy, scikit-image, OpenCV) and a Qt-based interface (PlotPyStack), DataLab provides a powerful yet extensible environment for interactive and automated data processing.

For more information, please visit the [official website](https://datalab-platform.com/).

---

## Events and Talks

### <img src="https://pierreraybaut.github.io/_images/002-scipy2024-00-logo.png" alt="SciPy logo" height="25"/> DataLab at SciPy 2024

- Talk: [From Spyder to DataLab: 15 years of scientific software crafting in Python](https://cfp.scipy.org/2024/talk/G3MC9L/)
- [Video](https://www.youtube.com/watch?v=MKPUuV1LEqk)
- Poster: [DataLab: Bridging Scientific and Industrial Worlds for Advanced Signal and Image Processing (PDF)](https://github.com/user-attachments/files/16123893/DataLab-Poster_SciPy2024-V6.pdf)

### <img src="https://pydata.org/wp-content/uploads/2019/06/pydata-logo-final.png" alt="PyData logo" height="25"/> DataLab at PyData Paris 2024

- Talk: [DataLab: Bridging Scientific and Industrial Worlds for Advanced Signal and Image Processing](https://pretalx.com/pydata-paris-2024/talk/WTDVCC/)
- [Video](https://pretalx.com/redirect/?url=https%3A//www.youtube.com/watch%3Fv%3Dyn1bR-BVfn8%26list%3DPLGVZCDnMOq0pKya8gksd00ennKuyoH7v7%26index%3D37%3Aab8U3tel_eE85L2xyjVCf11WB7kT9102kgY0FlQmSuY)

### <img src="https://euroscipy.org/static/euroscipy.webp" alt="EuroSciPy logo" height="25"/> DataLab at EuroSciPy 2026

- Talk: [Automatic Reconstruction of X-ray Scenes with Python and DataLab](https://pretalx.com/euroscipy-2026/talk/E3X9EX/)
- [Slides](https://github.com/DataLab-Platform/DataLab/wiki/DataLab-Talk_EuroSciPy2026-static.pdf)

---

## DataLab Core Architecture Redesign (DCAR)

### DCAR Project Overview

The main goal of the project is to refactor and decouple DataLab's core data model and computational functions from its utilities and user interface. This will result in a modular library named `Sigima`, which will serve as the computational backbone for the application layer. The refactoring will support scalability, improved integration into external workflows, and set the stage for long-term sustainability and feature growth (e.g., web-based frontends).

<table>
  <tr>
    <td><img src="https://nlnet.nl/logo/banner.svg" alt="NLnet logo" height="30"/></td>
    <td>This is called the <b>DataLab Core Architecture Redesign (DCAR)</b> project, and it is funded by the NLnet Foundation as part of the NGI0 Commons Fund.</td>
  </tr>
</table>

### DCAR Project Status: Completed ✅

This work aims to:

- Improve modularity and maintainability of the codebase,
- Enable usage of DataLab's computational features without the GUI,
- Prepare the ground for future extensions (e.g. web frontend).

For details on deliverables, see the following reports:

| Report | Date | Description |
| ------- | ---- | ----------- |
| 📄 [DCAR Report #1](https://github.com/DataLab-Platform/DataLab/wiki/DCAR-Report-%231-%E2%80%90-2025%E2%80%9006%E2%80%9026) | 2025-06-26 | Initial report on the core architecture redesign project. |
| 📄 [DCAR Report #2](https://github.com/DataLab-Platform/DataLab/wiki/DCAR-Report-%232-%E2%80%90-2025%E2%80%9007%E2%80%9029) | 2025-07-29 | Progress report on the core architecture redesign project. |
| 📄 [DCAR Report #3](https://github.com/DataLab-Platform/DataLab/wiki/DCAR-Report-%233-%E2%80%90-2025%E2%80%9012%E2%80%9015) | 2025-12-15 | Final report on the core architecture redesign project. |

> ℹ️ The DCAR project has been successfully completed with the release of Sigima V1.0.0 and DataLab V1.0.0 in late 2025.

---

## DataLab Experimental Web Interface (DEW)

### DEW Project Overview

The DEW project delivers a **browser-native reimplementation** of DataLab. The full application — signals, images, ROIs, processings, fits, plugins, macros, notebooks, HDF5 I/O — runs locally inside the browser tab through [Pyodide](https://pyodide.org/) (CPython compiled to WebAssembly), with [Sigima](https://github.com/DataLab-Platform/Sigima) as the computation engine and a custom React + TypeScript UI modelled on the desktop Qt application. No install, no account, no upload: data never leaves the user's machine.

The project is structured around three tasks:

1. **Web Frontend Prototype** — feature-rich browser-native DataLab. ✅ *Completed (Report #2, 2026-06-26)*
2. **Local-First Scientific Workspace Exchange** (formerly *Snapshot Sync Server*) — shared provenance in DataLab Desktop and DataLab-Web, open workspace capsules (RO-Crate), the independent DataLab-Capsule toolkit and an optional registry. ✅ *Completed (Report #3, 2026-10-20)*
3. **Accessibility and Security** — WCAG-driven accessibility improvements and a security hardening pass.

<table>
  <tr>
    <td><img src="https://nlnet.nl/logo/banner.svg" alt="NLnet logo" height="30"/></td>
    <td>The <b>DataLab Experimental Web Interface (DEW)</b> project is funded by the NLnet Foundation as part of the NGI0 Commons Fund.</td>
  </tr>
</table>

### DEW Project Status: In progress 🚧

- 🚀 Live demo: <https://datalab-platform.com/web/>
- 💻 Repository: <https://github.com/DataLab-Platform/web>
- 📦 DataLab-Capsule: <https://github.com/DataLab-Platform/DataLab-Capsule>
- 📐 Capsule profile 0.1: <https://datalab-platform.com/capsule/0.1/>

For details on deliverables, see the following reports and decision records:

| Document | Date | Description |
| -------- | ---- | ----------- |
| 📄 [DEW Report #1](https://github.com/DataLab-Platform/DataLab/wiki/DEW-Report-%231-%E2%80%90-2026%E2%80%9005%E2%80%9014) | 2026-05-14 | First progress report — Task 1 milestones 1a–1g delivered. |
| 📄 [DEW Report #2](https://github.com/DataLab-Platform/DataLab/wiki/DEW-Report-%232-%E2%80%90-2026%E2%80%9006%E2%80%9026) | 2026-06-26 | Second progress report — milestones 1h (performance, off-thread runtime, interruptible batch processing) and 1i (internationalisation + French) delivered; Task 1 fully complete. |
| 📄 [DEW Report #3](https://github.com/DataLab-Platform/DataLab/wiki/DEW-Report-%233-%E2%80%90-2026%E2%80%9010%E2%80%9020) | 2026-10-20 | Final report on Task 2 — shared provenance and bounded replay in both editions, capsule profile 0.1, DataLab-Capsule 0.1.0, optional registry, DataLab-Web 0.10.0 exchange interface and final validation with the published packages; Task 2 fully complete. |
| 📐 [DEW-ADR-001 — Browser-Native Frontend Architecture](https://github.com/DataLab-Platform/DataLab/wiki/DEW-ADR-001-%E2%80%90-Browser-Native-Frontend-Architecture) | 2026-05-14 | Architecture Decision Record consolidating the React + TS / Pyodide / Sigima stack and comparing the alternatives considered (JupyterLite, Panel/Dash/Solara, server-connected SPA). |
| 📐 [DEW-ADR-002 — Off-Thread Runtime and On-Disk Storage](https://github.com/DataLab-Platform/DataLab/wiki/DEW-ADR-002-%E2%80%90-Off-Thread-Runtime-and-On-Disk-Storage) | 2026-06-07 | Architecture Decision Record adopting a worker-hosted runtime (the **default** since Report #2) behind a `RuntimeApi` façade, with OPFS on-disk array spill to lift the ~2 GB wasm32 memory ceiling, and batch-level cooperative cancellation as the static-hosting-safe interruptibility model. |
