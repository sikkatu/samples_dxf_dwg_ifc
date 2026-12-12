# Примеры файлов для SikkatuCAD

Реальные модели зданий (IFC) и чертежи (DWG, DXF), чтобы попробовать [SikkatuCAD](https://github.com/sikkatu/SikkatuCAD): скачайте файл и откройте в приложении («Файлы» или папка локального API).

Здесь только файлы, которые их издатели разрешают копировать и распространять. В каждой папке написано, откуда файлы, кто их сделал, по какой они лицензии и как указывать источник. Файлы точно такие, как опубликованы (в `MANIFEST.json` — sha256 каждого и адрес оригинала). Каждый файл перед добавлением открыт в SikkatuCAD.

[English](README.md) · [中文](README.zh.md)

| Папка | Что | Файлов | Лицензия |
| --- | --- | ---: | --- |
| [ifc/duplex-apartment](ifc/duplex-apartment/) | Дуплекс (дом на две семьи) | 4 (50.9 MB) | CC BY 4.0 |
| [ifc/medical-dental-clinic](ifc/medical-dental-clinic/) | Медицинская и стоматологическая клиника | 5 (116.0 MB) | CC BY 4.0 |
| [ifc/esplan-estonia](ifc/esplan-estonia/) | Многоэтажный дом, Эстония (Esplan) | 1 (11.5 MB) | CC BY 4.0 |
| [ifc/gymzaal-amersfoort](ifc/gymzaal-amersfoort/) | Спортзал, Амерсфорт (Нидерланды) | 1 (2.8 MB) | CC BY 4.0 |
| [ifc/chesapeake-bay-bridge-tunnel](ifc/chesapeake-bay-bridge-tunnel/) | Мост-тоннель через Чесапикский залив (IFC 4.3) | 1 (25.1 MB) | MIT |
| [ifc/simple-scene](ifc/simple-scene/) | Простая сцена (IFC4) | 4 (708 KB) | CC BY 4.0 |
| [ifc/fzk-haus](ifc/fzk-haus/) | Дом FZK-Haus (KIT) | 1 (2.5 MB) | KIT: неограниченное использование, со ссылкой на источник |
| [dwg-dxf/libredwg-example](dwg-dxf/libredwg-example/) | Пример чертежа LibreDWG | 13 (5.0 MB) | GPL-3.0-or-later |
| [dwg-dxf/acadsharp](dwg-dxf/acadsharp/) | Примеры ACadSharp | 8 (8.3 MB) | MIT |
| [dwg-dxf/qcad](dwg-dxf/qcad/) | Примеры и рамки чертежей QCAD | 13 (1.2 MB) | GPL-3.0 |
| [dxf/librecad-library](dxf/librecad-library/) | Библиотека элементов LibreCAD | 39 (1.9 MB) | GPL-2.0 |
| [dwg/freecad-library](dwg/freecad-library/) | Библиотека деталей FreeCAD | 1 (1.3 MB) | CC BY 3.0 |
| [dxf/ezdxf](dxf/ezdxf/) | Примеры ezdxf | 5 (480 KB) | MIT |
| [dxf/dxf-viewer](dxf/dxf-viewer/) | Тестовые DXF dxf-viewer | 7 (100 KB) | MPL-2.0 |

## Как они выглядят

Картинки сделаны SikkatuCAD (`cadtool view`); каждая — по лицензии своей модели.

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

## Чего здесь нет и почему

- DWG проекта Schependomlaan (примеры сообщества buildingSMART): владельцы разрешают их только для научного и учебного использования.
- IFC из IfcOpenShell/files: у репозитория нет лицензии.
- DXF деталей аппарата ИВЛ MIT E-Vent из библиотеки FreeCAD: загрузивший не их автор; полка «Бэтмен»: охраняемый персонаж.
- Очень старые DWG (R1.4–R12 из LibreDWG) и чертежи, которые в SikkatuCAD открываются пустыми.

## Ещё реальные DWG в других местах

Это реальные чертежи на свободных условиях, но они лежат не на GitHub; скачивайте у издателей:

- Базовая карта Сан-Франциско в DWG (74 листа: кварталы и участки, единицы — футы): https://data.sfgov.org/d/uh8r-b96p, по данным каталога data.gov — общественное достояние (ODC PDDL).
- Контуры зданий штата Виктория (Австралия, Vicmap) в DWG (и DXF): https://discover.data.vic.gov.au/dataset/vicmap-features-building-polygon, CC BY 4.0, (c) The State of Victoria.

## Лицензии

Тексты — в `LICENSES/`; в `REUSE.toml` указано, какая лицензия у какого файла. README, `MANIFEST.json` и `REUSE.toml` этого репозитория — AGPL-3.0-or-later, как SikkatuCAD.
