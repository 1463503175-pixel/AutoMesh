<div align="center">

<br>

<img src="docs/media/icon.png" width="104" alt="AutoMesh">

<h1>AutoMesh</h1>

<p><strong>让每一次网格优化，都有据可循。</strong></p>
<p>面向 ANSYS Meshing 的网格质量诊断与局部优化工作台。连接已有工程，定位异常单元，审核尺寸控制，以真实质量数据衡量每一次改进。</p>

<a href="https://github.com/1463503175-pixel/AutoMesh/releases/download/R8.1.2/AutoMesh.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download%20for%20Windows-2677D9?style=for-the-badge&amp;logo=windows&amp;logoColor=white"></a>
<a href="docs/GETTING_STARTED.md"><img alt="Quick start" src="https://img.shields.io/badge/Quick%20start-24292F?style=for-the-badge"></a>

<br>

<a href="https://github.com/1463503175-pixel/AutoMesh/releases/tag/R8.1.2">R8.1.2 · Release</a> &nbsp;·&nbsp; <a href="#what-you-can-do">功能</a> &nbsp;·&nbsp; <a href="#explore-the-project">源码</a> &nbsp;·&nbsp; <a href="https://github.com/1463503175-pixel/AutoMesh/issues">问题反馈</a>

<sub>Windows x64 · ANSYS 2024 R2 · Native desktop</sub>

<br><br>

</div>

<img src="docs/media/brand.svg" width="100%" alt="Precision begins with the mesh.">

## One engineering suite

三个独立产品，同一工程理念。按当前任务选择对应工具；需要网格与流场集中分析时，使用 MF。

<table>
<tr>
<td width="33%" valign="top" align="center">
<a href="https://github.com/1463503175-pixel/AutoMesh"><img src="docs/media/icon.png" width="64" alt="AutoMesh"></a><br>
<strong><a href="https://github.com/1463503175-pixel/AutoMesh">AutoMesh</a></strong><br>
<sub>MESH · R8.1.2 · 当前产品</sub><br>
网格诊断与细化
</td>
<td width="33%" valign="top" align="center">
<a href="https://github.com/1463503175-pixel/AutoFluent"><img src="https://github.com/1463503175-pixel/AutoFluent/raw/main/assets/AutoFluent_icon_512.png" width="64" alt="AutoFluent"></a><br>
<strong><a href="https://github.com/1463503175-pixel/AutoFluent">AutoFluent</a></strong><br>
<sub>FLOW · 2.3</sub><br>
流场分析与诊断
</td>
<td width="33%" valign="top" align="center">
<a href="https://github.com/1463503175-pixel/MF"><img src="https://github.com/1463503175-pixel/MF/raw/main/source/assets/MF.png" width="64" alt="MF"></a><br>
<strong><a href="https://github.com/1463503175-pixel/MF">MF</a></strong><br>
<sub>MESH + FLOW · v1.0.0</sub><br>
网格 + 流场一体化
</td>
</tr>
</table>

## What you can do

<table>
<tr>
<td width="50%" valign="top">
<h3>01 &nbsp; Quality intelligence</h3>
<b>读懂真实网格质量</b>
<p>采集可取得的 Skewness、Element Quality 与正交质量，按范围筛选和标记异常单元。</p>
</td>
<td width="50%" valign="top">
<h3>02 &nbsp; Spatial refinement</h3>
<b>让细化聚焦问题区域</b>
<p>依据命名几何及异常单元空间分簇生成局部 Sizing 候选，核对作用域、覆盖与冲突。</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>03 &nbsp; Controlled publishing</h3>
<b>每一步调整均可审核</b>
<p>区分预览和发布；显式确认后写入尺寸控制，不把发布 Sizing 当作重新划分网格。</p>
</td>
<td width="50%" valign="top">
<h3>04 &nbsp; Quality analytics</h3>
<b>用数据衡量改进</b>
<p>记录质量分布、单元数量、历史快照及前后对照，保留报告和任务证据。</p>
</td>
</tr>
</table>

## Engineering workflow

| Stage | 工作内容 |
|:--|:--|
| **01 — Connect** | 连接已有 Workbench 与目标 Meshing。 |
| **02 — Inspect** | 读取实际网格质量并定位异常。 |
| **03 — Refine** | 生成、审核并发布局部尺寸控制。 |
| **04 — Verify** | 用户重新划分网格后，读取新质量快照。 |
| **05 — Compare** | 比较质量变化，确定下一轮优化。 |

## What's new · R8.1.2

- 自动连接：修复 Workbench 脚本服务启动与原生可访问性识别，验证真实网格系统。
- 大规模异常处理：支持分批预览与覆盖检查；11,671 个异常单元为合成回归案例。
- 会话稳定性：托盘恢复、单实例窗口恢复及生命周期记录。
- 安全升级：保护用户自定义脚本和未结束任务。

[查看原始发布版本](https://github.com/1463503175-pixel/AutoMesh/releases/tag/R8.1.2) · [核验记录](docs/release_inventory.json)

## Get started

先打开已有 Workbench 工程和目标 Meshing，再运行 AutoMesh。程序优先复用已有脚本服务；仅在唯一识别既有 Workbench 时尝试启动服务。

**[下载 AutoMesh.exe](https://github.com/1463503175-pixel/AutoMesh/releases/download/R8.1.2/AutoMesh.exe)** &nbsp;·&nbsp; [完整使用指南](docs/GETTING_STARTED.md) &nbsp;·&nbsp; [完整源码包](https://github.com/1463503175-pixel/AutoMesh/releases/download/R8.1.2/AutoMesh_R8_1_BatchHotspot_20261110_Full.zip)

## Explore the project

| Module | 入口 |
|:--|:--|
| 桌面程序 | [查看](app/) |
| Go / Python 源码 | [查看](source/) |
| Windows 构建入口 | [查看](source/build_windows_gui.py) |
| 原版发布说明 | [查看](source/发布说明/R8.1.2_自动开启Workbench服务与连接.md) |
| 文档与校验 | [快速开始](docs/GETTING_STARTED.md) · [SHA-256](SHA256SUMS.txt) · [发布核验清单](docs/release_inventory.json) |

<details>
<summary><strong>Release integrity &amp; engineering scope</strong></summary>

当前仓库以 2026-11-22 上传的 R8.1.2 RC 完整包为基准，恢复 179 个项目文件，原包 178 项校验一致。原版发布记录为 Python 275 项通过、Go 223 项通过及 3 项跳过，并在当时单一 Workbench 2024 R2 会话验证连接。本轮仅统一展示与文档，不重新运行 ANSYS 或验证不同网格方法。

本项目为 ANSYS 辅助工程工具，并非 ANSYS 官方产品。保留原始数据来源和安全确认，不以静态检查代替物理验证。

</details>

---

<div align="center">

<strong>MF Engineering Suite</strong>

<sub><a href="https://github.com/1463503175-pixel/AutoMesh">AutoMesh</a> &nbsp; / &nbsp; <a href="https://github.com/1463503175-pixel/AutoFluent">AutoFluent</a> &nbsp; / &nbsp; <a href="https://github.com/1463503175-pixel/MF">MF</a></sub>

<sub>Mesh precision. Flow intelligence. Engineering evidence.</sub>

</div>
