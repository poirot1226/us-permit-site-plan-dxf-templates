# US Residential Permit Site Plan AutoCAD DXF Templates (1"=20' · AIA/NCS v6 Layers)

Open-source, ready-to-open AutoCAD DXF site plan templates structured in **1:1 Imperial Feet (`$INSUNITS=2`, `$MEASUREMENT=0`)** with a standardized **10-layer AIA / US National CAD Standard (NCS v6)** layer architecture for US residential building and zoning permits (sheds, fences, decks, pools, and ADUs).

Maintained by [ParcelDraw](https://parceldraw.com/examples/autocad-dxf-site-plan) — a self-serve browser site plan creator for US homeowners and outdoor contractors.

> **Scope & Non-Surveyor Boundary**: These templates are conceptual drafting layouts for user-authored residential permit and zoning submittals. They do not constitute a certified land survey and do not replace a licensed Professional Land Surveyor (PLS) or Professional Engineer (PE) stamp where required by local jurisdiction.

---

## Included Templates

| File | CAD Version | Lot & Structures Included | Recommended Sheet |
| :--- | :---: | :--- | :--- |
| [`templates/shed-12x16-60x120-r2010.dxf`](./templates/shed-12x16-60x120-r2010.dxf) | **AutoCAD R2010 (`AC1024`)** | 60'×120' suburban lot, existing house, driveway, proposed 12'×16' backyard shed, perpendicular setbacks, ANSI31 hatch, title block | ANSI A (`8.5"×11"`) @ `1"=20'` |
| [`templates/shed-12x16-60x120-r12.dxf`](./templates/shed-12x16-60x120-r12.dxf) | **Legacy R12 (`AC1009`)** | Same suburban shed layout using pure `LINE`/`CIRCLE`/`TEXT` entities for older CAD, CNC, LibreCAD, and QCAD viewers | ANSI A (`8.5"×11"`) @ `1"=20'` |
| [`templates/corner-lot-pool-fence-r2010.dxf`](./templates/corner-lot-pool-fence-r2010.dxf) | **AutoCAD R2010 (`AC1024`)** | 85'×125' corner lot (Front + Side Street R.O.W.), 10' rear PUE easement, existing house, rear deck, circular swimming pool, 6' perimeter fence with 2 walk gates | Tabloid (`11"×17"`) @ `1"=20'` |
| [`templates/corner-lot-pool-fence-r12.dxf`](./templates/corner-lot-pool-fence-r12.dxf) | **Legacy R12 (`AC1009`)** | Same corner-lot pool, deck & fence packet in R12 compatibility format | Tabloid (`11"×17"`) @ `1"=20'` |

Full machine-readable layer mapping is included in [`standards/ncs-layer-crosswalk.csv`](./standards/ncs-layer-crosswalk.csv).

---

## 10-Layer AIA / NCS v6 Standard

Every template separates site geometry cleanly so structural engineers, permit expediters, and CAD drafters can XREF or plot sheets without manual cleanup:

| Layer Name | Discipline / Purpose | Geometry |
| :--- | :--- | :--- |
| `C-PROP-LINE` | Closed parcel boundary ring & lot corners | Closed `LWPOLYLINE` (R2010) / `LINE` (R12) |
| `C-PROP-SETB` | Required front, side, rear, and street-side setback lines | Dashed setback indicators |
| `C-PROP-ESMT` | Recorded utility, drainage, or access easements (PUE) | Closed polygon + callout |
| `C-ROAD-PROP` | Front street and corner side-street Right-of-Way (R.O.W.) | Street alignment lines & labels |
| `C-BLDG-OTLN-E` | Existing primary residence, garage, and driveway outlines | Closed footprints |
| `C-BLDG-OTLN-N` | Proposed structures (shed, deck, pool, ADU) + ANSI31 hatch | Closed footprints + `CIRCLE` + `HATCH` |
| `C-SITE-FENC-N` | Open perimeter fence polylines & swing walk/drive gates | Open `LWPOLYLINE` + gate swings |
| `C-ANNO-DIMS` | Perpendicular Imperial-feet setback dimensions | Associative aligned `DIMENSION` (R2010) |
| `C-ANNO-TEXT` | Lot bearings, square footage, coverage math & permit notes | Clean ASCII `TEXT` |
| `G-ANNO-TTLB` | General sheet border, north arrow, bar scale & title block | Title block frame & metadata |

---

## Opening & Plotting at Exact Civil Scale

1. Open any `.dxf` file in **AutoCAD**, **AutoCAD LT**, **Civil 3D**, **BricsCAD**, **QCAD**, **LibreCAD**, or online in **ShareCAD**.
2. Confirm model-space units are **Imperial Feet** (`UNITS` → `Decimal`, Insertion scale = `Feet`; header variables `$INSUNITS=2`, `$MEASUREMENT=0`).
3. When plotting to PDF or paper, set viewport scale to **`1" = 20'`** (scale factor `1:240`) and print at **100% Actual Size** (never "Fit to Page") so the graphic bar scale measures exactly `1.00"` with a civil scale ruler.

---

## Need to Generate Custom Lot DXF/PDF Sheets Automatically?

Instead of drafting manually from scratch, you can generate calibrated, custom-dimensioned PDF and AutoCAD DXF site plans in the browser:

- **Interactive Workbench (Two-Point Survey Calibration + Live Setback Audit)**: [https://parceldraw.com/app](https://parceldraw.com/app)
- **Verified PDF & AutoCAD DXF R2010 Case Studies**: [https://parceldraw.com/examples/autocad-dxf-site-plan](https://parceldraw.com/examples/autocad-dxf-site-plan)
- **US Public County GIS Parcel Coverage Checker**: [https://parceldraw.com/parcel-data-coverage](https://parceldraw.com/parcel-data-coverage)
- **Complete US Building Permit Site Plan Guide**: [https://parceldraw.com/site-plan](https://parceldraw.com/site-plan)

---

## License

MIT License — free to download, adapt, and use for personal or commercial residential permit drafting.
