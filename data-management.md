# Data Management — DEN Economic Lab

---

## The Core Principle

**Raw data is sacred. It is never modified, ever.**

All cleaning, reshaping, and processing happens in code. The raw data stays
exactly as it was received. This means any error in our processing can be
found and corrected without losing the original source.

---

## Folder Structure

```
data/
├── README.md          ← Document every dataset here (see template below)
├── raw/               ← Original files, never touched after download
│   ├── source1.dta
│   └── source2.csv
└── processed/         ← Outputs of your cleaning scripts only
    └── panel_clean.dta
```

---

## What Goes in GitHub vs Elsewhere

GitHub is for **code**, not data. Large or licensed datasets should not be
committed to repositories.

| Data type | Where to store |
|-----------|----------------|
| Small public datasets (<10MB) | `data/raw/` in GitHub |
| Large datasets (>10MB) | Harvard Dataverse or Zenodo — link in README |
| Licensed / restricted data | Do NOT upload — document access instructions |
| Processed/intermediate data | `data/processed/` — include if small, link if large |

### How to share large data via Zenodo

1. Go to [zenodo.org](https://zenodo.org) and log in with your GitHub account
2. Upload the dataset
3. Add metadata (title, authors, description, license)
4. Publish — you receive a DOI
5. Add the DOI to your `data/README.md` and your paper

---

## data/README.md Template

Every project must have a `data/README.md` that documents all datasets:

```markdown
# Data Documentation — [Project Name]

## Dataset 1: [Name]

| Field | Details |
|-------|---------|
| **Source** | BPS (Badan Pusat Statistik) |
| **URL** | https://bps.go.id/... |
| **Variable** | GRDP by province (PDRB), constant 2010 prices |
| **Coverage** | 34 provinces, 2010–2023, annual |
| **Format** | .xlsx downloaded, converted to .dta |
| **Raw file** | `data/raw/bps_pdrb_province_2010_2023.dta` |
| **License** | Public domain (BPS open data) |
| **Downloaded** | 2025-11-15 |
| **Notes** | 2022-2023 are preliminary figures, subject to revision |

## Dataset 2: [Name]

...

## Restricted Data

[If any dataset requires registration or approval to access, explain here
exactly how a replicating researcher can obtain it.]
```

---

## Sensitive Data Policy

DEN Economic Lab does **not** publish analysis based on data that:
- Identifies individual persons or households without consent
- Is under a non-disclosure agreement with a government agency
- Contains security-sensitive information

If a project uses restricted microdata, the repository should contain:
- All code (which can be reviewed for methodology)
- Synthetic or anonymised data sufficient to run the pipeline
- Clear documentation that full replication requires access to the restricted source
- Instructions for how to apply for access

---

## Variable Naming Conventions in Datasets

| Convention | Example |
|------------|---------|
| Lowercase only | `ln_pdrb` not `LN_PDRB` |
| Underscores, not spaces | `gdp_growth` not `gdp growth` |
| Units in name if ambiguous | `pdrb_idr_billion`, `ntl_viirs_dn` |
| Log prefix `ln_` | `ln_pdrb`, `ln_ntl` |
| Growth suffix `_g` | `pdrb_g` (growth rate) |
| Per capita suffix `_pc` | `pdrb_pc` |
| ID variables explicit | `prov_id`, `year`, `kabupaten_id` |

Always label every variable and the dataset itself:

```stata
label variable ln_pdrb  "Log GRDP, constant 2010 IDR (BPS)"
label variable ln_ntl   "Log NTL intensity, VIIRS (NASA)"
label variable prov_id  "Province code (BPS 2-digit)"
label variable year     "Year"
label data "Province-level GRDP and NTL panel, 34 provinces 2012-2023"
notes: Data cleaned by [Name] on [date]. Source: BPS and NASA VIIRS.
```

---

## Data Versioning

If a data source is revised after you have published:
1. Keep the original raw file with a date suffix: `bps_pdrb_2010_2023_v1.dta`
2. Add the revised file: `bps_pdrb_2010_2024_v2.dta`
3. Document the revision in `data/README.md`
4. Open an Issue in the repository to decide whether to update the analysis

---

*DEN Economic Lab Standards — Data Management | Version 1.0 | February 2026*
