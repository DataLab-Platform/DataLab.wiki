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

---

## DataLab Core Architecture Redesign (DCAR)

### Project Overview

The main goal of the project is to refactor and decouple DataLab's core data model and computational functions from its utilities and user interface. This will result in a modular library named `Sigima`, which will serve as the computational backbone for the application layer. The refactoring will support scalability, improved integration into external workflows, and set the stage for long-term sustainability and feature growth (e.g., web-based frontends).

<table>
  <tr>
    <td><img src="https://nlnet.nl/logo/banner.svg" alt="NLnet logo" height="30" width="140"/></td>
    <td>This is called the <b>DataLab Core Architecture Redesign (DCAR)</b> project, and it is funded by the NLnet Foundation as part of the NGI0 Commons Fund.</td>
  </tr>
</table>

### Project Status: Completed ✅

This work aims to:

- Improve modularity and maintainability of the codebase,
- Enable usage of DataLab's computational features without the GUI,
- Prepare the ground for future extensions (e.g. web frontend).

For details on deliverables, see the following reports:

| Report | Date | Description |
| ------- | ---- | ----------- |
| 📄 [DCAR Report #1](https://github.com/DataLab-Platform/DataLab/wiki/DCAR-Report-%231-%E2%80%90-2025%E2%80%9006%E2%80%9026) | 2025-06-26 | Initial report on the core architecture redesign project. |
| 📄 [DCAR Report #2](https://github.com/DataLab-Platform/DataLab/wiki/DCAR-Report-%232-%E2%80%90-2025%E2%80%9007%E2%80%9029) | 2025-07-29 | Progress report on the core architecture redesign project. |
| 📄 [DCAR Report #3](DCAR-Report-%233---2025-12-15.md) | 2025-12-15 | Final report on the core architecture redesign project. |

> ℹ️ The DCAR project has been successfully completed with the release of Sigima V1.0.0 and DataLab V1.0.0 in late 2025.