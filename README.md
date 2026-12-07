<div align="center">

<img src="docs/assets/logo.svg" alt="AutoCAD Product Catalogue logo" width="120">

# AutoCAD Ürün Kataloğu

**Answer a few questions, get the right roof or facade drawing into AutoCAD.**

A local web application that finds technical drawings (DWG) of roof / facade products through a question-and-answer wizard<br />
and transfers them to AutoCAD as a dimensioned template or an opening deduction, without touching the original files.

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776ab?style=flat-square&logo=python&logoColor=white)](docs/setup.md)
[![AutoCAD](https://img.shields.io/badge/AutoCAD-accoreconsole-e51050?style=flat-square)](docs/setup.md)
[![Local only](https://img.shields.io/badge/server-127.0.0.1%20only-f4c430?style=flat-square)](docs/modules.md)
[![Code only](https://img.shields.io/badge/data-code%20only-24292f?style=flat-square)](docs/data.md)

<sub>**English** · [Türkçe sürüm (Releases)](https://github.com/VMG-Emjan/cad-urun-katalogu/releases/tag/turkce)</sub>

<a href="#get-started"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="docs/modules.md"><img alt="Modules" src="https://img.shields.io/badge/Modules-24292f?style=for-the-badge" height="40"></a> <a href="docs/data.md"><img alt="About the data" src="https://img.shields.io/badge/About%20the%20data-24292f?style=for-the-badge" height="40"></a>

<br />

<img src="docs/assets/hero.svg" alt="Your DWG folder is read on copies, a catalogue is built, the wizard asks category to thickness, and the result goes to AutoCAD through the clipboard." width="1000" />

<sub>Drawings in, questions answered, a template pasted into AutoCAD with Ctrl+V.</sub>

<img src="docs/assets/readme/screen-result.jpg" alt="The wizard result for TRC-90 roof trapezoidal sheet: drawing found, project transfer form and template preview." width="1000" />

<sub>Real screen, local dry-run server (<code>--kuru</code>) with the repo's fictitious product definitions; drawing previews are absent because no DWGs ship with the repo.</sub>

</div>

## What AutoCAD Ürün Kataloğu does

A roof and facade team keeps hundreds of manufacturer drawings in folders nobody can search. This tool reads them once
(on temporary copies), builds a catalogue, and lets the drafter find the right one by answering
category › subcategory › brand › product › type › thickness questions. The answer becomes a dimensioned DWG template or a
hatched opening deduction on the Windows clipboard, ready for Ctrl+V in AutoCAD.

| Part | What it does |
|---|---|
| `cizim_isle.py` | DWG → DXF on a temporary copy with accoreconsole, reads text and dimensions, makes PNG / SVG previews |
| `cizim_cevir.py` | Converts manufacturer drawings to the company layer / colour / lineweight format; geometry untouched |
| `pdf_*.py` | Extracts sections from catalogue PDF vectors for products without a drawing, scaled by the dimension line |
| `motor.py`, `tanimlar.py`, `katalog_kur.py` | The wizard engine and the catalogue build |
| `sablon.py`, `pano.py` | Dimensioned template or opening deduction, put on the clipboard |
| `sunucu.py`, `arayuz/` | The local screen at `http://127.0.0.1:8797` |

Full module list: [modules](docs/modules.md).

## Get started

You need Windows, AutoCAD (for accoreconsole), Python 3.11+ and `ezdxf`, `pymupdf`, `pillow`.
Set `cizim_kok`, `accoreconsole` and `tedarikci_pdf` in `ayar.json`, then:

```
python -X utf8 cizim_isle.py        # process drawings
python -X utf8 katalog_kur.py       # uretilen/katalog.json
python -X utf8 sunucu.py --ac       # or baslat.bat
```

`python -X utf8 sunucu.py --port <port> --kuru` starts a dry-run server: "Panoya kopyala" does not write to the clipboard
and nothing is opened in AutoCAD. Details: [setup](docs/setup.md).

## Showcases

### Find the right drawing by answering questions

<img src="docs/assets/readme/wizard.svg" alt="Wizard steps from category Trapezler to type TRC-90, ending with 'Çizim bulundu'." width="800" />

<img src="docs/assets/readme/screen-wizard.jpg" alt="Wizard step 'Alt kategori?' listing Taşıyıcı Profiller, Çatı Trapezi, Cephe Trapezi, Metal Kiremit and Kompozit Döşeme with drawing counts." width="800" />

<sub>Real screen, dry-run server, fictitious product definitions from <code>tanimlar.py</code>.</sub>

### Opening deduction as a hatched area

<img src="docs/assets/readme/dusum.svg" alt="A 1000 x 2200 mm rectangular opening with ANSI31 hatch and a 2.2 m² area." width="800" />

<img src="docs/assets/readme/screen-dusum.jpg" alt="The Düşüm tab: rectangle 1000 x 2200 mm, ANSI31 hatch, area 2,200 m², preview with red frame and yellow hatch." width="800" />

<sub>Real screen, dry-run server: the clipboard is not written.</sub>

## How it works

1. `cizim_isle.py` copies each DWG to a temporary folder, converts it to DXF with accoreconsole and reads it with `ezdxf`.
2. `katalog_kur.py` joins the inventory with the hand-written definitions in `tanimlar.py`; an undefined drawing lands under "Sınıflandırılmamış" instead of disappearing.
3. `motor.py` asks only questions that still narrow the result; a typed-in missing value is remembered.
4. `sablon.py` / `pano.py` build the DWG and put it on the clipboard; the original drawing is never opened for writing.

## Quality

- Test scripts live in `_calisma/` (`motor_testi.py`, `sablon_testi.py`, `olcu_testi.py`). They expect your own drawings and AutoCAD;
  they were not run for this README.
- The dry-run mode (`--kuru`) was used for every screenshot above.

## Known limitations

- Windows and AutoCAD only; templates go through the Windows clipboard.
- The repository holds code only: without your own drawings, previews are empty and the drawing tests cannot pass.
- PDF section extraction relies on small fictitious coordinate tables in this copy.

## Documentation

| Page | Contents |
|---|---|
| [Modules](docs/modules.md) | Every script and what it does |
| [Setup](docs/setup.md) | Running, `ayar.json`, requirements |
| [About the data](docs/data.md) | What was removed and anonymized |
