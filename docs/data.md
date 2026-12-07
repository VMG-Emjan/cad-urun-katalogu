[← Back to README](../README.md)

## About the data

This repository contains **code only**.

- Technical drawings (DWG), the manufacturer catalog PDF, the company drawing format and internal decision / question notes are not in the repository.
- The 182 drawing previews (SVG) under `onizleme/` have been **deleted** because they were outputs generated from real drawings;
  they are regenerated from your own drawings when `cizim_isle.py` and `cizim_cevir.py` are run.
- The drawing inventory and catalog data are not in the repository; the application must be run with your own drawings.
- Product / type codes, product page names and site addresses have been replaced with generic examples (e.g. PNL-C1005, TRC-90, LMB-102). Dimension values
  are typical market dimensions; the PDF coordinate tables in `pdf_*.py` are small fictitious samples, not taken from a real catalog.
- Brand names in the code have been anonymized as "Tedarikçi A", "Tedarikçi B" … (Supplier A, Supplier B …); drawing file paths are examples accordingly.
