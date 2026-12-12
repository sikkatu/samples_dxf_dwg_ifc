# SikkatuCAD 示例文件

用于试用 [SikkatuCAD](https://github.com/sikkatu/SikkatuCAD) 的真实建筑模型（IFC）和图纸（DWG、DXF）：下载文件后在应用中打开（“文件”或本地 API 文件夹）。

这里只收录发布者允许复制和传播的文件。每个文件夹都写明了文件来源、作者、许可证以及注明来源的方式。文件与发布时完全一致（`MANIFEST.json` 中有每个文件的 sha256 和原始地址）。每个文件在收录前都已用 SikkatuCAD 打开验证。

[English](README.md) · [Русский](README.ru.md)

| 文件夹 | 内容 | 文件数 | 许可证 |
| --- | --- | ---: | --- |
| [ifc/duplex-apartment](ifc/duplex-apartment/) | 双拼公寓 | 4 (50.9 MB) | CC BY 4.0 |
| [ifc/medical-dental-clinic](ifc/medical-dental-clinic/) | 医疗牙科诊所 | 5 (116.0 MB) | CC BY 4.0 |
| [ifc/esplan-estonia](ifc/esplan-estonia/) | 爱沙尼亚多层住宅（Esplan） | 1 (11.5 MB) | CC BY 4.0 |
| [ifc/gymzaal-amersfoort](ifc/gymzaal-amersfoort/) | 体育馆，阿默斯福特（荷兰） | 1 (2.8 MB) | CC BY 4.0 |
| [ifc/chesapeake-bay-bridge-tunnel](ifc/chesapeake-bay-bridge-tunnel/) | 切萨皮克湾跨海大桥隧道（IFC 4.3） | 1 (25.1 MB) | MIT |
| [ifc/simple-scene](ifc/simple-scene/) | 简单场景（IFC4） | 4 (708 KB) | CC BY 4.0 |
| [ifc/fzk-haus](ifc/fzk-haus/) | FZK 住宅（KIT） | 1 (2.5 MB) | KIT：可不受限制地使用，须注明来源 |
| [dwg-dxf/libredwg-example](dwg-dxf/libredwg-example/) | LibreDWG 示例图纸 | 13 (5.0 MB) | GPL-3.0-or-later |
| [dwg-dxf/acadsharp](dwg-dxf/acadsharp/) | ACadSharp 示例 | 8 (8.3 MB) | MIT |
| [dwg-dxf/qcad](dwg-dxf/qcad/) | QCAD 示例和图框 | 13 (1.2 MB) | GPL-3.0 |
| [dxf/librecad-library](dxf/librecad-library/) | LibreCAD 图块库 | 39 (1.9 MB) | GPL-2.0 |
| [dwg/freecad-library](dwg/freecad-library/) | FreeCAD 零件库 | 1 (1.3 MB) | CC BY 3.0 |
| [dxf/ezdxf](dxf/ezdxf/) | ezdxf 示例 | 5 (480 KB) | MIT |
| [dxf/dxf-viewer](dxf/dxf-viewer/) | dxf-viewer 测试文件 | 7 (100 KB) | MPL-2.0 |

## 预览

图片由 SikkatuCAD（`cadtool view`）生成；每张图片采用其模型的许可证。

![AC20-FZK-Haus](previews/AC20-FZK-Haus.png)

![1807_EP_AR_v18](previews/1807_EP_AR_v18.png)

![example_project_location](previews/example_project_location.png)

![Duplex_A_20110907](previews/Duplex_A_20110907.png)

![Clinic_HVAC](previews/Clinic_HVAC.png)

![Clinic_Plumbing](previews/Clinic_Plumbing.png)

![flange](previews/flange.png)

![bracket](previews/bracket.png)

![surgical_mask_strap](previews/surgical_mask_strap.png)

![example_2018](previews/example_2018.png)

## 未收录的内容及原因

- Schependomlaan 项目的 DWG 图纸（buildingSMART 社区示例）：所有者只允许用于科研和教学。
- IfcOpenShell/files 中的 IFC 文件：该仓库没有许可证。
- FreeCAD 零件库中 MIT E-Vent 呼吸机的 DXF 零件：上传者并非作者；“蝙蝠侠”书架：受保护的角色。
- 很旧的 DWG（LibreDWG 中的 R1.4 至 R12）以及在 SikkatuCAD 中打开为空的图纸。

## 其他地方的更多真实 DWG

以下是以自由条款发布的真实图纸，但不在 GitHub 上，请从发布者处下载：

- 旧金山 DWG 底图（74 个图幅：街区和地块，单位为英尺）：https://data.sfgov.org/d/uh8r-b96p，据 data.gov 目录为公有领域贡献（ODC PDDL）。
- 澳大利亚维多利亚州 Vicmap 建筑轮廓 DWG（另有 DXF）：https://discover.data.vic.gov.au/dataset/vicmap-features-building-polygon，CC BY 4.0，(c) The State of Victoria。

## 许可证

许可证文本位于 `LICENSES/`；`REUSE.toml` 说明了每个文件的许可证。本仓库的 README 文件、`MANIFEST.json` 和 `REUSE.toml` 采用 AGPL-3.0-or-later，与 SikkatuCAD 相同。
