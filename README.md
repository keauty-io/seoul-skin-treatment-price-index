# Seoul Skin & Aesthetic Treatment Price Index (2026)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Snapshot](https://img.shields.io/badge/Snapshot-2026--12--06-blue.svg)](https://keauty.io/en/seoul-skin-treatment-prices/)
[![Coverage](https://img.shields.io/badge/Coverage-67_Treatments_%7C_110_Doses_%7C_322_Clinics-green.svg)](https://keauty.io/en/seoul-skin-treatment-prices/)

An open, standardized dataset of **2026 Seoul dermatology and aesthetic skin clinic menu prices** across **67 treatments (110 standardized dose tiers)** compiled from **322 Seoul clinics** by [**Keauty**](https://keauty.io/).

- **Interactive Benchmark & Live VAT Toggle**:
  - English: https://keauty.io/en/seoul-skin-treatment-prices/
  - 简体中文: https://keauty.io/cn/seoul-skin-treatment-prices/
  - 繁體中文（台灣）: https://keauty.io/tw/seoul-skin-treatment-prices/
  - 繁體中文（香港）: https://keauty.io/hk/seoul-skin-treatment-prices/
- **2026 Korea Cosmetic VAT Refund Note**: South Korea's temporary 10% tourist VAT refund for cosmetic dermatology and plastic surgery **expired on December 31, 2025**. From January 1, 2026 onward, international visitors pay the full **10% VAT** with no medical tax refund (retail tax-free shopping remains unaffected). Full breakdown: [Did Korea's Cosmetic VAT Refund End in 2026?](https://keauty.io/en/blog/korea-cosmetic-vat-refund-ended/)

---

## Key 2026 Seoul Price Benchmarks (Selected Top 15 Procedures)

All prices reflect regular listed Seoul clinic menu prices (excluding first-visit promotions, packages, and multi-session courses). `P25–P75` is the middle half of clinics; `Inc. 10% VAT` reflects the actual checkout amount payable in 2026.

| Treatment & Standardized Dose | Clinics (n) | P25–P75 (ex. VAT) | Median (ex. VAT) | Median (inc. 10% VAT / USD*) |
|---|---:|---:|---:|---:|
| [Thermage FLX, 600 shots](https://keauty.io/en/treatments/thermage/) | 92 | ₩1,900,000–₩2,260,000 | **₩2,100,000** | **₩2,310,000** (~$1,739) |
| [Ultherapy, 300 shots](https://keauty.io/en/treatments/ultherapy/) | 90 | ₩970,000–₩1,200,000 | **₩1,090,000** | **₩1,199,000** (~$903) |
| [Oligio, 300 shots](https://keauty.io/en/treatments/oligio/) | 41 | ₩370,000–₩450,000 | **₩400,000** | **₩440,000** (~$331) |
| [Volnewmer, 300 shots](https://keauty.io/en/treatments/volnewmer/) | 15 | ₩370,000–₩490,000 | **₩400,000** | **₩440,000** (~$331) |
| [Shurink, 300 shots](https://keauty.io/en/treatments/shurink/) | 56 | ₩90,000–₩150,000 | **₩110,000** | **₩121,000** (~$91) |
| [InMode FX, 1 area](https://keauty.io/en/treatments/inmode-fx/) | 18 | ₩39,000–₩80,000 | **₩50,000** | **₩55,000** (~$41) |
| [Onda (Face), 60 kJ](https://keauty.io/en/treatments/onda-face/) | 51 | ₩360,000–₩580,000 | **₩480,000** | **₩528,000** (~$398) |
| [Rejuran Healer, 2 cc](https://keauty.io/en/treatments/rejuran/) | 91 | ₩200,000–₩280,000 | **₩250,000** | **₩275,000** (~$207) |
| [Rejuran HB Plus, 1 cc](https://keauty.io/en/treatments/rejuran-hb-plus/) | 57 | ₩160,000–₩250,000 | **₩200,000** | **₩220,000** (~$166) |
| [Juvelook Skin, 2 cc](https://keauty.io/en/treatments/juvelook/) | 34 | ₩150,000–₩250,000 | **₩190,000** | **₩209,000** (~$157) |
| [Juvelook Volume, 1 vial](https://keauty.io/en/treatments/juvelook-volume/) | 27 | ₩450,000–₩690,000 | **₩550,000** | **₩605,000** (~$456) |
| [Masseter toxin, 50 units](https://keauty.io/en/treatments/botulinum-toxin/) | 50 | ₩29,000–₩50,000 | **₩39,000** | **₩42,900** (~$32) |
| [Hyaluronic acid filler, 1 cc](https://keauty.io/en/treatments/hyaluronic-acid-filler/) | 101 | ₩100,000–₩200,000 | **₩150,000** | **₩165,000** (~$124) |
| [RF microneedling (Potenza / Sylfirm), 1 session](https://keauty.io/en/treatments/rf-microneedling/) | 59 | ₩100,000–₩290,000 | **₩170,000** | **₩187,000** (~$141) |
| [Pico laser toning, 1 session](https://keauty.io/en/treatments/pico-toning/) | 40 | ₩49,000–₩150,000 | **₩80,000** | **₩88,000** (~$66) |

*Note: USD conversions use reference KRW→USD rate `0.0007529` (captured 2026-12-03). All 67 treatments and 110 dose tiers (including TWD, HKD, CNY conversions) are in [`data/seoul-skin-treatment-prices-2026-12.csv`](data/seoul-skin-treatment-prices-2026-12.csv).*

---

## Files Included

| File | Description |
|---|---|
| [`data/seoul-skin-treatment-prices-2026-12.csv`](data/seoul-skin-treatment-prices-2026-12.csv) | Clean RFC-4180 CSV with 110 rows (67 treatments × standardized dose tiers), 4-language labels (`en`, `zh-Hans`, `zh-Hant-TW`, `zh-Hant-HK`), KRW ex-VAT & inc-VAT percentiles, and USD/TWD/HKD/CNY medians |
| [`data/seoul-skin-treatment-prices-2026-12.json`](data/seoul-skin-treatment-prices-2026-12.json) | Structured JSON with full methodology metadata, FX rates, VAT policy notes, and all 110 records |
| [`data/datapackage.json`](data/datapackage.json) | [Frictionless Data](https://specs.frictionlessdata.io/) schema descriptor for automated ingestion |
| [`CITATION.cff`](CITATION.cff) | Standard citation file (GitHub "Cite this repository" compatible) |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International (CC BY 4.0) |

---

## Methodology

- **Geographic Scope**: Seoul dermatology and aesthetic clinics only (pool size: **322 clinics**).
- **Eligibility**: Regular published clinic menu prices only. First-visit introductory offers, promotional bundles, packages, and multi-session courses are excluded.
- **Deduplication**: Each clinic contributes at most **one price** (its lowest matching regular listed price) per standardized dose tier.
- **Minimum Sample Threshold**: Only tiers with at least 8 contributing clinics are included.
- **Aggregation**: Only aggregated distribution statistics (`clinic_count`, `p25`, `median`, `p75`) are published; individual clinic raw rows are not included in this release.
- **VAT Basis**: Korean clinic menus traditionally list pre-tax prices. Both pre-VAT (`*_ex_vat`) and 10% VAT-inclusive (`*_inc_vat`) columns are provided so researchers and travelers can budget accurately post-2025.

---

## Quickstart

### Python (`pandas`)

```python
import pandas as pd

url = "https://raw.githubusercontent.com/keauty-io/seoul-skin-treatment-price-index/main/data/seoul-skin-treatment-prices-2026-12.csv"
df = pd.read_csv(url)

# Top lifting treatments by median checkout price (including 10% VAT)
lifting = df[(df["category"] == "lifting") & (df["is_primary_tier"])]
print(lifting[["label_en", "clinic_count", "median_krw_inc_vat", "median_usd_inc_vat"]].sort_values("median_krw_inc_vat", ascending=False))
```

### JavaScript / Node.js

```javascript
const res = await fetch(
  "https://raw.githubusercontent.com/keauty-io/seoul-skin-treatment-price-index/main/data/seoul-skin-treatment-prices-2026-12.json"
);
const { metadata, records } = await res.json();
console.log(metadata.title, records.length);
```

---

## How to Cite

This dataset is released under **CC BY 4.0**. If you cite these numbers in journalism, blog posts, travel guides, research, or applications, please link back to the canonical interactive benchmark:

> **Source**: Keauty, *Seoul Skin & Aesthetic Treatment Price Index (2026)*, https://keauty.io/en/seoul-skin-treatment-prices/

```bibtex
@dataset{keauty_seoul_skin_prices_2026,
  author       = {{Keauty Global Inc.} and Lee, Taek},
  title        = {Seoul Skin \& Aesthetic Treatment Price Index (2026)},
  year         = {2026},
  month        = dec,
  version      = {2026.12},
  publisher    = {Keauty Global Inc.},
  url          = {https://keauty.io/en/seoul-skin-treatment-prices/}
}
```

---

## About Keauty

[**Keauty**](https://keauty.io/en/about/) (Keauty Global Inc.) is a doctor-led K-Beauty concierge and government-registered international patient facilitator in South Korea (Gyeonggi Province registration no. `A-2026-08-01-07225`; Wikidata [`Q142380173`](https://www.wikidata.org/wiki/Q142380173)). Keauty is not an individual medical clinic; its clinical guides and price benchmarks are overseen by a 5-physician Korean medical editorial board to help international patients compare treatments and verified clinics transparently.

- Related guides:
  - [Korea vs. US, Taiwan & Hong Kong Skin Treatment Prices (2026)](https://keauty.io/en/guide/skin-treatment-prices-korea-vs-us-tw-hk/)
  - [Seoul Skin Clinic Hidden Costs Guide](https://keauty.io/en/guide/seoul-clinic-hidden-costs-guide/)
  - [Seoul Skin Clinics Directory (Gangnam, Cheongdam, Myeongdong, Hongdae)](https://keauty.io/en/clinics/)
