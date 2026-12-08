# AutoCAD & Revit BIM Automation Tools

Open-source CAD and BIM automation scripts developed for structural detailing, geotechnical log drafting, and parametric modeling workflows in **AutoCAD (2025–2027)** and **Autodesk Revit (2025–2026)**.

This repository provides lightweight, zero-cost alternatives to proprietary plugins, tailored for architectural and civil engineering workflows compliant with Latin American construction standards (including **NEC** – *Norma Ecuatoriana de la Construcción* and **NTE INEN**).

---

## Key Tools Included

### 1. `TORRE_GEOTEC.LSP` (AutoCAD / AutoLISP)
Automates the plotting of geotechnical boring logs directly in AutoCAD from structured `.csv` datasets.
- **Automated Data Parsing:** Reads depth intervals, SPT $N_{60}$ blow counts, fines content percentages, moisture data, and SUCS soil classifications.
- **Drafting Standardization:** Automatically generates scaled borehole columns, hatch patterns per soil stratum, depth markers, and formatted technical annotations.
- **Error Reduction:** Eliminates manual transcription errors between laboratory geotechnical spreadsheets and final CAD deliverables.

### 2. Dynamo & Python Structural BIM Workflows (Revit 2025 / 2026)
Parametric graphs and Python nodes designed to automate repetitive 3D structural modeling and reinforcement tasks:
- **Concrete Compression Layers (*Capa de Compresión*):** Automatically detects structural bays bounded by beams and columns to generate slab compression layers in minimal steps.
- **Rebar Detailing & Clash-Free Geometry:** Streamlines structural framing intersections and reinforcement layout preparation.

---

## Requirements & Compatibility

- **CAD Environment:** Autodesk AutoCAD 2025 – 2027 (or compatible LISP-enabled CAD platforms such as GstarCAD).
- **BIM Environment:** Autodesk Revit 2025 / 2026 with **Dynamo** (CPython3 engine).
- **Input Data:** Standard UTF-8 `.csv` files exported from Microsoft Excel.

---

## Quick Start

### Running AutoLISP Routines (`TORRE_GEOTEC.LSP`)
1. Download the `.lsp` file from this repository.
2. Open AutoCAD and run the `APPLOAD` command.
3. Select `TORRE_GEOTEC.LSP` and click **Load**.
4. Type the routine command in the AutoCAD command line and select your geotechnical `.csv` data file when prompted.

### Running Dynamo Scripts
1. Open your structural model in Revit 2025 or 2026.
2. Launch **Dynamo** from the **Manage** tab.
3. Open the `.dyn` graph, verify the target structural floor/framing types, and click **Run**.

---

## Roadmap

- [ ] Expand `TORRE_GEOTEC.LSP` with customizable layer mapping and bilingual (EN/ES) legend templates.
- [ ] Add sample `.csv` geotechnical templates and `.dwg` block libraries.
- [ ] Publish modular Python nodes for automated rebar scheduling and NEC seismic detailing checks in Revit 2026.

---

## Contributing & License

Contributions, bug reports, and pull requests from fellow architects, civil engineers, and BIM specialists are welcome.

Licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
