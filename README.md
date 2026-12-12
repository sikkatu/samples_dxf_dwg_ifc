# SikkatuCAD sample files

Real building models (IFC) and drawings (DWG, DXF) to try [SikkatuCAD](https://github.com/sikkatu/SikkatuCAD) with: download a file and open it in the app (Files, or the folder of the local API).

Only files whose publishers allow them to be copied and passed on are here. Each folder says where its files come from, who made them, under which license they are, and how to name the source. The files are exactly as published (`MANIFEST.json` has the sha256 of each and the address of the original).

[Русский](README.ru.md)

| Folder | What | Files | License |
| --- | --- | ---: | --- |
| [ifc/duplex-apartment](ifc/duplex-apartment/) | Duplex Apartment | 4 (50.9 MB) | CC BY 4.0 |
| [ifc/medical-dental-clinic](ifc/medical-dental-clinic/) | Medical-Dental Clinic | 4 (62.7 MB) | CC BY 4.0 |
| [ifc/simple-scene](ifc/simple-scene/) | Simple scene (IFC4) | 4 (708 KB) | CC BY 4.0 |
| [ifc/fzk-haus](ifc/fzk-haus/) | FZK-Haus (KIT) | 1 (2.5 MB) | KIT: unrestricted use, cite the source |
| [dwg-dxf/libredwg-example](dwg-dxf/libredwg-example/) | LibreDWG example drawing | 5 (2.9 MB) | GPL-3.0-or-later |
| [dxf/ezdxf](dxf/ezdxf/) | ezdxf examples | 5 (480 KB) | MIT |
| [dxf/dxf-viewer](dxf/dxf-viewer/) | dxf-viewer fixtures | 7 (100 KB) | MPL-2.0 |

## Previews

Pictures made by SikkatuCAD (`cadtool view`); each picture is under the license of its model.

![AC20-FZK-Haus.ifc](previews/AC20-FZK-Haus.png)

![Duplex_A_20110907.ifc](previews/Duplex_A_20110907.png)

![Clinic_Architectural.ifc](previews/Clinic_Architectural.png)

![Clinic_HVAC.ifc](previews/Clinic_HVAC.png)

![example_2018.dwg](previews/example_2018.png)

## Not here, and why

- The DWG drawings of the Schependomlaan project (buildingSMART community samples): their owners allow them for scientific and academic use only.
- The IFC files of IfcOpenShell/files: the repository gives no license.
- Clinic_Plumbing.ifc (56 MB): allowed, left out for its size.

## Licenses

The texts are in `LICENSES/`; `REUSE.toml` says which license covers which file. The README files, `MANIFEST.json` and `REUSE.toml` of this repository: AGPL-3.0-or-later, as SikkatuCAD.
