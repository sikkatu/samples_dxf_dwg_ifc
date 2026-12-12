# Примеры файлов для SikkatuCAD

Реальные модели зданий (IFC) и чертежи (DWG, DXF), чтобы попробовать [SikkatuCAD](https://github.com/sikkatu/SikkatuCAD): скачайте файл и откройте в приложении («Файлы» или папка локального API).

Здесь только файлы, которые их издатели разрешают копировать и распространять. В каждой папке написано, откуда файлы, кто их сделал, по какой они лицензии и как указывать источник. Файлы точно такие, как опубликованы (в `MANIFEST.json` — sha256 каждого и адрес оригинала).

[English](README.md)

| Папка | Что | Файлов | Лицензия |
| --- | --- | ---: | --- |
| [ifc/duplex-apartment](ifc/duplex-apartment/) | Дуплекс (жилой дом на две семьи) | 4 (50.9 MB) | CC BY 4.0 |
| [ifc/medical-dental-clinic](ifc/medical-dental-clinic/) | Медицинская и стоматологическая клиника | 4 (62.7 MB) | CC BY 4.0 |
| [ifc/simple-scene](ifc/simple-scene/) | Простая сцена (IFC4) | 4 (708 KB) | CC BY 4.0 |
| [ifc/fzk-haus](ifc/fzk-haus/) | Дом FZK-Haus (KIT) | 1 (2.5 MB) | KIT: неограниченное использование, со ссылкой на источник |
| [dwg-dxf/libredwg-example](dwg-dxf/libredwg-example/) | Пример чертежа LibreDWG | 5 (2.9 MB) | GPL-3.0-or-later |
| [dxf/ezdxf](dxf/ezdxf/) | Примеры ezdxf | 5 (480 KB) | MIT |
| [dxf/dxf-viewer](dxf/dxf-viewer/) | Тестовые DXF dxf-viewer | 7 (100 KB) | MPL-2.0 |

## Как они выглядят

Картинки сделаны SikkatuCAD (`cadtool view`); каждая — по лицензии своей модели.

![AC20-FZK-Haus.ifc](previews/AC20-FZK-Haus.png)

![Duplex_A_20110907.ifc](previews/Duplex_A_20110907.png)

![Clinic_Architectural.ifc](previews/Clinic_Architectural.png)

![Clinic_HVAC.ifc](previews/Clinic_HVAC.png)

![example_2018.dwg](previews/example_2018.png)

## Чего здесь нет и почему

- DWG проекта Schependomlaan (примеры сообщества buildingSMART): владельцы разрешают их только для научного и учебного использования.
- IFC из IfcOpenShell/files: у репозитория нет лицензии.
- Clinic_Plumbing.ifc (56 МБ): разрешён, не включён из-за размера.

## Лицензии

Тексты — в `LICENSES/`; в `REUSE.toml` указано, какая лицензия у какого файла. README, `MANIFEST.json` и `REUSE.toml` этого репозитория — AGPL-3.0-or-later, как SikkatuCAD.
