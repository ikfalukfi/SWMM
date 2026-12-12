# SWMM Studio

A desktop drainage-design front-end for the **EPA SWMM 5.2.4** solver. Draw or import a channel network, run the simulation,
check the results, and send the network to BIM (IFC) — in a Revit-style interface.

![SWMM Studio main window](docs/screenshot-main.png)

> **Disclaimer.** SWMM Studio is a design *aid*. Results depend on the data you enter; a qualified engineer must verify every
> model and drawing before it is used for design or construction. No warranty (see [LICENSE](LICENSE)).

## Features

- **Draw without CAD** – junctions, outfalls, reservoirs, channels, catchments; move, delete, group edit, undo/redo, new model.
- **Properties palette & Project Browser** – edit invert/bed, depth, section, Manning *n*, offsets directly; browse every element.
- **Reservoirs** with *bed elevation*, *design top water level (TWL)*, area → depth and volume computed automatically.
- **CAD import** (DXF, DWG via ODA) – channels, nodes, catchments, road centerlines, elevations from text or Z. See [CAD input guide](docs/PANDUAN_CAD_INPUT.md).
- **Simulation** with the official SWMM 5.2.4 engine; map colouring by Q/Qfull, velocity, depth, overflow.
- **EPA-SWMM-style menus & reports** – time series, scatter, profile, tables, statistics, run status, print.
- **Automatic design tools** – channel sizing, slope/step design, inlet sizing, model audit (`Analyze → Check model`).
- **2D map** with AutoCAD-like scale, coordinates, snap (node / endpoint / midpoint / intersection / nearest), measure, DXF backdrop.
- **Scaled DXF export** – channels drawn at true section width, labels, typical sections.
- **BIM (IFC4)** – export to Revit / Navisworks, read edited parameters back, IFC footprints as backdrop, JSON and CSV for Dynamo/Excel.
- **MCP server** so an AI assistant can drive the same operations (`python -m swmmstudio.mcp_server`).

![BIM tab](docs/screenshot-bim.png)

## Install

### Windows (no Python needed)
Download `SWMMStudio-windows.zip` from the latest **Actions** run (artifact) or **Releases**, extract, run `SWMMStudio.exe`.
See [Building the Windows exe](#building-the-windows-exe) to produce it yourself.

### From source
```bash
pip install -r requirements.txt
python -m swmmstudio            # or: python run_swmmstudio.py
```
`lib/` must contain the SWMM engine for your OS (`swmm5.dll` for Windows is included; on Linux/macOS build
`libswmm5.so` / `libswmm5.dylib` from the [EPA source](https://github.com/USEPA/Stormwater-Management-Model)).
Python 3.10+ is recommended.

## Quick start

1. **File → New** (Ctrl+N), then on the *2D Network* tab pick **+ Channel** and click points; **+ Outfall** at the downstream end.
2. Double-click a node or channel (or use the Properties palette) to set invert, depth and section.
3. **Project → Design Rainfall** (e.g. 200 mm/h for 60 min), then **Run Simulation** (F5).
4. **Analyze → Check model** for problems; **Report → Graph → Profile / Time Series** for results.
5. **BIM → IFC4 model** to export for Revit.

Shortcuts: F5 run · Ctrl+Z/Y undo/redo · F3 snap · Ctrl+K check model · Ctrl+I import CAD · Ctrl+E export DXF.
The classic menu bar is hidden in the Revit-style layout; turn it on with **View → Classic menus**.

## BIM / Revit workflow

| Step | Where |
|---|---|
| Export the network as IFC4 (chambers, tanks, pipe segments with true 3D slope; property sets `SWMMStudio_*`) | BIM → IFC4 model |
| Open in Revit: *Insert → Link IFC* (or *File → Open → IFC*) | Revit |
| Edit `SWMMStudio_*` values in the BIM tool, export IFC again | Revit / other |
| Apply the edited values back (undoable) | BIM → Read IFC parameters |
| Use an architectural/structural IFC as a 2D backdrop | Insert/BIM → IFC footprints |
| Data for Dynamo scripts or Excel | BIM → JSON / Schedules (CSV) |

This is file exchange (IFC), not a live link to the Revit API. Coordinates are shifted close to the origin on export
and the shift is stored in `IfcMapConversion`. Requires `ifcopenshell`.

## Building the Windows exe

1. Push this repository to GitHub.
2. **Actions → Build Windows (SWMM Studio) → Run workflow** (or push a tag like `v0.1` to also create a Release).
3. Download the `SWMMStudio-windows` artifact.

The workflow uses the bundled official `swmm5.dll`, installs `requirements.txt`, and packages with PyInstaller.

## Repository layout

```
swmmstudio/core/   solver wrapper, .inp model, editing, CAD import, design tools, audit, BIM/IFC, DXF export
swmmstudio/ui/     Qt interface (ribbon, browser, palette, map, dialogs, reports)
swmmstudio/mcp_server.py   MCP tools
lib/  help/        SWMM engine DLLs and EPA help files
docs/              guides (Indonesian guide, CAD input rules, screenshots)
contoh_kawasan.*   small sample model and DXF
```

## Documentation

- [Panduan lengkap (Bahasa Indonesia)](docs/PANDUAN_ID.md)
- [CAD input rules](docs/PANDUAN_CAD_INPUT.md)
- EPA SWMM manuals: *Help → Help Topics* (bundled `UserGuide.chm`)

## Contributing

Issues and pull requests are welcome. Please keep new UI text in English and include a small sample (`.inp` or `.dxf`)
that reproduces a bug. Do not commit real client or project data.

## License

[MIT](LICENSE). Third-party components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
The EPA SWMM engine and help files are public domain (U.S. EPA).

---

### Ringkasan (Bahasa Indonesia)
SWMM Studio adalah aplikasi desktop desain drainase di atas solver EPA SWMM 5.2.4 dengan tampilan ala Revit: gambar/impor
jaringan saluran, simulasi, cek model, laporan, dan ekspor ke BIM (IFC). Panduan lengkap: [docs/PANDUAN_ID.md](docs/PANDUAN_ID.md).
Cara build `.exe`: tab **Actions → Build Windows → Run workflow**.
