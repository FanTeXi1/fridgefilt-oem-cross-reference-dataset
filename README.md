# Compatible Refrigerator & Ice Maker Water Filter OEM Cross-Reference Dataset (2026)

[![Dataset DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24767888.svg)](https://doi.org/10.5281/zenodo.24767888)
[![Whitepaper DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24773275.svg)](https://doi.org/10.5281/zenodo.24773275)
[![Data License: CC BY 4.0](https://img.shields.io/badge/Data%20License-CC%20BY%204.0-blue.svg)](./LICENSE)
[![SKUs](https://img.shields.io/badge/SKUs-27-0f766e.svg)](https://www.fridgefilt.com/products/)
[![Appliance Mappings](https://img.shields.io/badge/OEM%20%26%20Appliance%20Mappings-343-155e9f.svg)](https://www.fridgefilt.com/data/cross-reference-matrix/)

Open, machine-readable engineering cross-reference dataset & **2026 B2B Engineering Whitepaper PDF** ([`docs/FridgeFilt-2026-B2B-Refrigerator-Water-Filter-Engineering-Whitepaper.pdf`](./docs/FridgeFilt-2026-B2B-Refrigerator-Water-Filter-Engineering-Whitepaper.pdf)) maintained by **Huizhou Qingheng Technology Co., Ltd. ([FridgeFilt](https://www.fridgefilt.com/))** — an ISO 9001-certified OEM & wholesale manufacturer of compatible refrigerator drinking-water filters, fresh-air carbon cassettes, and commercial ice maker cartridges in Huizhou, Guangdong, China.

**Cross-Platform Mirrors, Technical Publications & Entity Profiles:**
- **Interactive GitHub Pages Data Portal**: https://fantexi1.github.io/fridgefilt-oem-cross-reference-dataset/
- **Open-Source JS/TS Validator & CBM CLI (`oem-water-filter-validator`)**: https://github.com/FanTeXi1/oem-water-filter-validator (Live Demo: https://fantexi1.github.io/oem-water-filter-validator/)
- **CERN Zenodo Dataset DOI**: https://doi.org/10.5281/zenodo.24767888
- **CERN Zenodo 2026 Whitepaper PDF DOI**: https://doi.org/10.5281/zenodo.24773275
- **Hugging Face Dataset**: https://huggingface.co/datasets/fridgefilt/refrigerator-water-filter-oem-cross-reference
- **Kaggle Dataset**: https://www.kaggle.com/datasets/fridgefiltqingheng/fridge-water-filter-oem-cross-reference-2026
- **DEV Community Architecture Article**: https://dev.to/fridgefilt/building-a-343-model-appliance-filter-cross-reference-dataset-accept-textmarkdown-negotiation-306h
- **Substack Engineering Briefs**: https://fridgefilt.substack.com/ ([2026 EU Sourcing Brief](https://fridgefilt.substack.com/p/2026-european-refrigerator-water) | [Why 42% of Aftermarket Returns Happen Early](https://fridgefilt.substack.com/p/why-42-of-aftermarket-refrigerator))
- **Crunchbase Profile**: https://www.crunchbase.com/organization/fridgefilt
- **YouTube Engineering Channel**: https://www.youtube.com/@fridgefilt

Designed for **appliance-parts importers, ERP catalog normalization, private-label OEM sourcing teams, and AI procurement/search agents**.

- **Interactive Web Matrix (EN)**: https://www.fridgefilt.com/data/cross-reference-matrix/
- **Private Label OEM Manufacturing Hub**: https://www.fridgefilt.com/private-label-refrigerator-water-filters/
- **Un-Gated Technical Downloads Hub**: https://www.fridgefilt.com/technical-downloads/
- **Spanish Matrix & Hubs (ES)**: https://www.fridgefilt.com/es/datos/matriz-referencias/ | [Marca Propia](https://www.fridgefilt.com/es/filtros-refrigerador-marca-propia/) | [Descargas Técnicas](https://www.fridgefilt.com/es/descargas-tecnicas/)
- **German DACH Matrix (DE)**: https://www.fridgefilt.com/de/daten/referenzmatrix/
- **French Matrix (FR)**: https://www.fridgefilt.com/fr/donnees/matrice-correspondance/
- **5-Stage QC & Return-Risk Engineering Report**: https://www.fridgefilt.com/data/qc-return-risk-report/
- **AI/Agent Index (`llms.txt`)**: https://www.fridgefilt.com/llms.txt | [Full Catalog (`llms-full.txt`)](https://www.fridgefilt.com/llms-full.txt)

---

## Files Included

| File | Format | Records | Description |
| :--- | :--- | :---: | :--- |
| [`data/fridgefilt-cross-reference-2026.csv`](./data/fridgefilt-cross-reference-2026.csv) | CSV | 27 SKUs | Complete dimensions (mm/in), weights, rated capacity, flow rate (GPM / L/min), pressure limits, RFID flags, MOQ, FOB USD reference tiers, carton packing geometry, and OEM alias strings. |
| [`data/fridgefilt-cross-reference-2026.json`](./data/fridgefilt-cross-reference-2026.json) | JSON | 27 SKUs | Structured JSON mirror of the cross-reference table with multilingual catalog & Markdown spec URLs. |
| [`data/filter-finder-index.json`](./data/filter-finder-index.json) | JSON | 343 Models | Search index mapping 343 GE, Samsung, LG, Whirlpool/EveryDrop, Frigidaire, Bosch/Siemens/Neff, Haier, Kenmore & secondary aftermarket part codes to verified replacement SKUs. |
| [`downloads/FridgeFilt-Private-Label-Box-Dieline-Spec-2026.svg`](./downloads/FridgeFilt-Private-Label-Box-Dieline-Spec-2026.svg) | SVG | 1:1 Spec | Pre-press private-label carton dieline reference (3 mm bleed, 5 mm safe zone, 38×25 mm matte barcode window, EU GPSR & EC 1935/2004 compliance blocks). |
| [`downloads/FridgeFilt-Incoming-Sample-QC-Checklist-2026.csv`](./downloads/FridgeFilt-Incoming-Sample-QC-Checklist-2026.csv) | CSV | 18 Gates | ISO 2859-1 Level II incoming lot & Golden Sample AQL inspection checklist covering caliper, Shore A durometer, ≥300 PSI burst, RFID, and barcode verification. |
| [`downloads/FridgeFilt-Master-Carton-Container-Loading-2026.csv`](./downloads/FridgeFilt-Master-Carton-Container-Loading-2026.csv) | CSV | 27 SKUs | Master carton L×W×H, gross weight, CBM, Euro/US pallet counts, and 20GP/40GP/40HQ container loading planning sheet (HS `8421.21`). |

---

## 27 Published Aftermarket SKUs (Quick Reference)

> **Trademark & Application Notice**: All SKUs below are compatible aftermarket replacement parts manufactured by Huizhou Qingheng Technology Co., Ltd. (FridgeFilt), not OEM-branded originals. Always verify physical connector geometry and RFID requirements before bulk ordering.

| SKU ID | Model | Brand Group | Application | RFID | Dimensions | Capacity | Flow Rate | Carton (pcs) |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- | :--- | :---: |
| `GE-MWF` | GE MWF | GE | Refrigerator Water | No | 132 × 84 mm | 300 gal (1,135 L) | 0.5 GPM | 80 |
| `GE-RPWFE` | GE-RPWFE | GE | Refrigerator Water | **Yes** | 248 × 51 mm | 300 gal (1,135 L) | 0.5 GPM | 80 |
| `GE-XWFE` | GE-XWFE | GE | Refrigerator Water | **Yes** | 163 × 51 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `GE-FQK2J` | GE FQK2J | GE | Under-Sink Dual-Stage | No | 254 × 66 mm | 300 gal / set | 0.5 GPM | 80 |
| `SAMSUNG-DA29-10105J` | DA29-10105J | Samsung (EU External) | External 1/4" Inline Water | No | 254 × 52 mm | 500 gal (2,000 L) | 0.5 GPM | 80 |
| `DA97-17376B` | DA97-17376B | Samsung | Refrigerator Water | No | 225 × 54 mm | 300 gal (1,135 L) | 0.66 GPM | 80 |
| `DA29-20B` | DA29-20B | Samsung | Refrigerator Water | No | 226 × 53 mm | 300 gal (1,135 L) | 0.5 GPM | 80 |
| `SAMSUNG-DA29-00003G` | DA29-00003G | Samsung | Refrigerator Water | No | 150 × 89 mm | 300 gal (1,135 L) | 0.5 GPM | 60 |
| `LG-BL9808` | BL9808 | LG (EU External) | External 1/4" Inline Water | No | 255 × 53 mm | 500 gal (2,000 L) | 0.5 GPM | 80 |
| `LG-LT1000P` | LT-1000P | LG | Refrigerator Water | No | 178 × 45 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `LG-LT700P` | LT-700P | LG | Refrigerator Water | No | 142 × 51 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `LG-LT800P` | LT-800P | LG | Refrigerator Water | No | 175 × 43 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `LG-LT120F` | LT120F | LG | Fresh Air Carbon Cassette | No | 81 × 81 × 9 mm | Cabin odor / VOC | Passive airflow | 200 |
| `BOSCH-644845` | Bosch 644845 | Bosch / Siemens / Haier | Refrigerator Water (UltraClarity) | No | 225 × 55 mm | 200 gal (757 L) | 0.5 GPM | 60 |
| `BOSCH-ULTRACLARITY` | BORPLFTR50 | Bosch / Siemens | Refrigerator Water (UltraClarity Pro) | No | 208 × 54 mm | 250 gal (946 L) | 0.55 GPM | 60 |
| `EVERYDROP-1` | EveryDrop 1 | Whirlpool / EveryDrop | Refrigerator Water | No | 185 × 51 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `WHIRLPOOL-FILTER-1` | Filter 1 | Whirlpool / EveryDrop | Refrigerator Water | No | 185 × 51 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `EVERYDROP-2` | EveryDrop 2 | Whirlpool / EveryDrop | Refrigerator Water | No | 183 × 51 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `EVERYDROP-3` | EveryDrop 3 | Whirlpool / EveryDrop | Refrigerator Water | No | 254 × 55 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `EVERYDROP-4` | EveryDrop 4 | Whirlpool / EveryDrop | Refrigerator Water | No | 204 × 56 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `EVERYDROP-5` | EveryDrop 5 | Whirlpool / EveryDrop | Refrigerator Water | No | 267 × 53 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `WHIRLPOOL-ICE2` | ICE2 | Whirlpool / KitchenAid | Commercial Ice Maker Water | No | 206 × 55 mm | 2,000 gal (7,570 L) | 0.75 GPM | 60 |
| `EPT` | EPT (EPTWFU01) | Frigidaire | Refrigerator Water | No | 229 × 55 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `FRIGIDAIRE-FPPWFU01` | FPPWFU01 | Frigidaire | Refrigerator Water | No | 225 × 56 mm | 200 gal (757 L) | 0.65 GPM | 80 |
| `ULTRAWF` | ULTRAWF | Frigidaire | Refrigerator Water | No | 264 × 55 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `WF3CB` | WF3CB | Frigidaire | Refrigerator Water | No | 228 × 55 mm | 200 gal (757 L) | 0.5 GPM | 80 |
| `FRIGIDAIRE-PAULTRA2` | PAULTRA2 | Frigidaire | Fresh Air Carbon Cassette | No | 96 × 45 × 9 mm | Cabin odor / ethylene | Passive airflow | 200 |

---

## Critical Connector & Non-Interchangeability Boundaries

High-frequency return drivers verified across our 343-model mapping:

1. **Bosch `644845` (UltraClarity, 225 × 55 mm) ≠ `BORPLFTR50` (UltraClarity Pro, 208 × 54 mm)** — different bayonet keying collars; physically non-interchangeable.
2. **GE `MWF` (non-RFID) ≠ `RPWFE` / `XWFE` (RFID-chipped)** — RFID-gated GE French-door refrigerators lock out water dispensing unless a pre-paired chip is present.
3. **Samsung External `DA29-10105J` (1/4" inline hose) ≠ Internal `DA29-00020B` / `DA97-17376B`** — external tube-mounted cartridges cannot replace internal twist-lock housings.
4. **LG External `BL9808` (1/4" push-fit inline) ≠ Internal `LT1000P` / `LT700P` / `LT800P`** — check whether the filter sits behind the fridge on the 1/4" water supply line or inside the cabinet.

---

## 5-Stage Factory QC Engineering Benchmarks

| QC Parameter | Reference Protocol | Target Benchmark | Inspection Rate |
| :--- | :--- | :--- | :--- |
| Hydrostatic Burst Pressure | NSF/ANSI 42 Structural (Static Hold) | ≥ 300–350 PSI (20.7–24.1 bar) without rupture | Type / Mold Qualification & Lot Sampling |
| Water-Hammer Impulse Fatigue | NSF/ANSI 42 Cyclic Pressure (0–100 PSI) | ≥ 100,000 cycles with zero housing/weld leaks | Type Qualification & Periodic Audit |
| Inline Pressure-Decay Leak Test | Automated Factory Air/Hydrostatic Bench | 0.0 leak at 80–120 PSI (5.5–8.3 bar) | **100% Inline (Every Cartridge)** |
| Free Available Chlorine Reduction | NSF/ANSI 42 Carbon-Block Media Benchmark | ≥ 97% reduction across rated life (200–300 gal) | Carbon Media Batch COA |
| Nominal Pore Structure | Sintered Coconut Shell Carbon Block | 0.5 micron nominal | Incoming Carbon Batch Inspection |
| Rated Operating Flow Rate | Bench Flow Test at 60 PSI (4.1 bar) | 0.50–0.66 GPM (1.89–2.50 L/min; ICE2 0.75 GPM) | Lot Sampling (AQL 1.0) |
| Food-Contact Polymer & Seals | FDA 21 CFR / EU (EC) 1935/2004 / RoHS | Virgin BPA-free PP + food-grade EPDM O-rings | Material Declaration per Batch |
| RFID Authentication Read Check | GE RPWFE / XWFE Reader Jig | 100% chip read/write & dispenser recognition | **100% Inline on RFID SKUs** |

---

## Compliance Scope & Transparency

- **Factory QMS**: ISO 9001 quality management at Huizhou Qingheng Technology Co., Ltd.
- **NSF/ANSI 42, 53 & 372**: Component-level documentation covers the sintered coconut-shell activated carbon block media; FridgeFilt clearly distinguishes media/component documentation from finished-cartridge certification.
- **Export & Customs**: HS Code `8421.21` (EU `KN 8421 21 00`); FDA 21 CFR, EU (EC) 1935/2004 material reports, and SGS RoHS reports available for B2B sample evaluation.

---

## Citation

If you use this dataset in engineering research, ERP mapping, or supply-chain analysis, please cite it via [`CITATION.cff`](./CITATION.cff) or:

> Huizhou Qingheng Technology Co., Ltd. (FridgeFilt). (2026). *Compatible Refrigerator & Ice Maker Water Filter OEM Cross-Reference Dataset (27 SKUs, 343 Appliance Mappings)*. https://www.fridgefilt.com/data/cross-reference-matrix/

## B2B Contact

- **Manufacturer**: Huizhou Qingheng Technology Co., Ltd. (`FridgeFilt`)
- **Location**: Huizhou, Guangdong Province, China
- **Website**: https://www.fridgefilt.com
- **Export Inquiries / Samples**: `sales@fridgefilt.com` | https://www.fridgefilt.com/contact/#rfq
