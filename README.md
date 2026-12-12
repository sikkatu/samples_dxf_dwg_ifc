# Sample files for SikkatuCAD

Real building models (IFC) and drawings (DWG, DXF) to try [SikkatuCAD](https://github.com/sikkatu/SikkatuCAD) with: download a file and open it in the app (Files, or the folder of the local API).

Only files whose publishers allow them to be copied and passed on are here. Each folder says where its files come from, who made them, under which license they are and how to name the source. The files are exactly as published (`MANIFEST.json` has the sha256 of each and the address of the original). Every file was opened with SikkatuCAD before it went in.

[Русский](README.ru.md) · [中文](README.zh.md)

| Folder | What | Files | License |
| --- | --- | ---: | --- |
| [ifc/duplex-apartment](ifc/duplex-apartment/) | Duplex Apartment | 4 (50.9 MB) | CC BY 4.0 |
| [ifc/medical-dental-clinic](ifc/medical-dental-clinic/) | Medical-Dental Clinic | 5 (116.0 MB) | CC BY 4.0 |
| [ifc/esplan-estonia](ifc/esplan-estonia/) | Apartment building, Estonia (Esplan) | 1 (11.5 MB) | CC BY 4.0 |
| [ifc/gymzaal-amersfoort](ifc/gymzaal-amersfoort/) | Sports hall, Amersfoort (NL) | 1 (2.8 MB) | CC BY 4.0 |
| [ifc/chesapeake-bay-bridge-tunnel](ifc/chesapeake-bay-bridge-tunnel/) | Chesapeake Bay Bridge-Tunnel (IFC 4.3) | 1 (25.1 MB) | MIT |
| [ifc/simple-scene](ifc/simple-scene/) | Simple scene (IFC4) | 4 (708 KB) | CC BY 4.0 |
| [ifc/fzk-haus](ifc/fzk-haus/) | FZK-Haus (KIT) | 1 (2.5 MB) | KIT: unrestricted use, cite the source |
| [dwg-dxf/libredwg-example](dwg-dxf/libredwg-example/) | LibreDWG example drawing | 13 (5.0 MB) | GPL-3.0-or-later |
| [dwg-dxf/acadsharp](dwg-dxf/acadsharp/) | ACadSharp samples | 8 (8.3 MB) | MIT |
| [dwg-dxf/qcad](dwg-dxf/qcad/) | QCAD examples and drawing frames | 13 (1.2 MB) | GPL-3.0 |
| [dxf/librecad-library](dxf/librecad-library/) | LibreCAD parts library | 39 (1.9 MB) | GPL-2.0 |
| [dwg/freecad-library](dwg/freecad-library/) | FreeCAD parts library | 1 (1.3 MB) | CC BY 3.0 |
| [dxf/ezdxf](dxf/ezdxf/) | ezdxf examples | 5 (480 KB) | MIT |
| [dxf/dxf-viewer](dxf/dxf-viewer/) | dxf-viewer fixtures | 7 (100 KB) | MPL-2.0 |

## Previews

Pictures made by SikkatuCAD (`cadtool view`); each picture is under the license of its model.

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

## Not here, and why

- The DWG drawings of the Schependomlaan project (buildingSMART community samples): their owners allow them for scientific and academic use only.
- The IFC files of IfcOpenShell/files: the repository gives no license.
- The DXF parts of the MIT E-Vent ventilator in the FreeCAD library: the uploader is not their author; the "Batman" shelf: a protected character.
- Very old DWG (R1.4 to R12 of LibreDWG) and drawings that open empty in SikkatuCAD.

## More real DWG elsewhere

These are real drawings under free terms, but they are not hosted on GitHub; download them from their publishers:

- San Francisco basemap in DWG (74 tiles: city blocks and parcels, units in feet): https://data.sfgov.org/d/uh8r-b96p, public domain dedication (ODC PDDL) according to the data.gov catalogue.
- Vicmap building outlines of Victoria, Australia, in DWG (also DXF): https://discover.data.vic.gov.au/dataset/vicmap-features-building-polygon, CC BY 4.0, (c) The State of Victoria.

## Licenses

The texts are in `LICENSES/`; `REUSE.toml` says which license covers which file. The README files, `MANIFEST.json` and `REUSE.toml` of this repository: AGPL-3.0-or-later, as SikkatuCAD.
