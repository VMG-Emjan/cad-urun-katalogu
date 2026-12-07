[← Back to README](../README.md)

## What it does

- **Drawing processing** (`cizim_isle.py`): Converts the DWGs in the technical drawing folder to DXF on a temporary copy using the AutoCAD console (accoreconsole),
  reads text and dimensions, and generates PNG / SVG previews. It does not write to the original files.
- **Format conversion** (`cizim_cevir.py`): Converts manufacturer drawings to the company drawing format (layer, color, lineweight); it does not touch the geometry.
- **Section extraction from PDF** (`pdf_cikar.py`, `pdf_panel.py`, `pdf_zincir.py`, `pdf_detay.py`, `pdf_aksesuar.py`): For products without a drawing,
  extracts the section from the vectors in the manufacturer's catalog PDF, scales it using the dimension line and checks it against known values.
- **Wizard** (`motor.py`, `tanimlar.py`, `katalog_kur.py`): Finds the right drawing via category › subcategory › brand › product › type › thickness questions.
- **Template generation** (`sablon.py`, `pano.py`): For the selected panel / trapezoidal sheet, generates a dimensioned DWG template or an opening deduction (hatched area) and
  puts it on the Windows clipboard; it is pasted into AutoCAD with Ctrl+V.
- **Server + UI** (`sunucu.py`, `arayuz/`): A screen that runs locally only, at `http://127.0.0.1:8797`.
- `_calisma/`: tests (`motor_testi.py`, `sablon_testi.py`, `olcu_testi.py`), packaging and package testing.
