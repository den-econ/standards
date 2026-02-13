# Repository Structure & Naming Conventions — DEN Economic Lab

---

## Repository Naming

All repositories follow a prefix system so they are grouped and identifiable
at a glance on the organization page.

| Prefix | Type | Example |
|--------|------|---------|
| `WP-` | Working Papers | `WP-003-night-light-forecasting` |
| `REPORT-` | Policy Reports | `REPORT-inflation-2026-q1` |
| `DATA-` | Standalone Datasets | `DATA-ntl-indonesia-province` |
| `TOOL-` | Reusable Tools / Packages | `TOOL-panel-ardl-helper` |
| `DASH-` | Dashboards / Apps | `DASH-grdp-tracker` |

Rules:
- All lowercase
- Hyphens between words, not underscores
- No spaces, no special characters
- Working paper numbers are zero-padded to 3 digits: `WP-003`, not `WP-3`

---

## Standard Repository Structure

Every repository created from `template-repo` has this structure.
Do not reorganise it — consistency is the point.

```
repository-name/
│
├── README.md                  ← Required. See README template below.
├── LICENSE                    ← Required. CC-BY 4.0 for all public repos.
├── CITATION.cff               ← Required. Machine-readable citation.
├── .gitignore                 ← Required. Use lab template.
│
├── data/
│   ├── README.md              ← Document all data sources here.
│   ├── raw/                   ← Original data. NEVER modified.
│   │   └── .gitkeep
│   └── processed/             ← Cleaned, analysis-ready data.
│       └── .gitkeep
│
├── code/
│   ├── master.do              ← Runs everything. Start here.
│   ├── 00_setup.do            ← Installs packages.
│   ├── 01_clean.do
│   ├── 02_analysis.do
│   └── 03_output.do
│
├── output/
│   ├── tables/                ← .tex, .csv exported tables
│   ├── figures/               ← .png, .pdf figures
│   └── .gitkeep
│
├── paper/                     ← LaTeX / Quarto source for the paper
│   └── .gitkeep
│
└── docs/                      ← Additional documentation if needed
    └── .gitkeep
```

---

## README Template

Every repository README must answer these five questions clearly:

```markdown
# [Title of Analysis]

[One paragraph: what this repository contains, what question it addresses,
and what the main finding is.]

## Data

- **Source**: [Where the data comes from, URL if available]
- **Coverage**: [Time period, geographic scope]
- **Access**: [Public / Restricted — if restricted, how to obtain it]
- **Raw data location**: `data/raw/` [or Dataverse/Zenodo DOI link]

## How to Reproduce

Requirements:
- Stata 17 or later (or R 4.x, Python 3.x)
- Internet connection (first run installs packages via `00_setup.do`)

Steps:
1. Clone this repository: `git clone https://github.com/den-econ/[repo-name]`
2. Open Stata and set working directory to the repository root
3. Run `do master.do`
4. All outputs will appear in `/output`

## How to Cite

[Author(s)]. ([Year]). "[Title]." *DEN Working Paper No. X.*
GitHub: https://github.com/den-econ/[repo-name]  
DOI: [Zenodo DOI once minted]

## Contact

For errors or replication issues, please open an
[Issue](https://github.com/den-econ/[repo-name]/issues).  
For methodology questions, use
[Discussions](https://github.com/orgs/den-econ/discussions).
```

---

## Branch Naming

| Branch | Purpose |
|--------|---------|
| `main` | Clean, published or submission-ready version only |
| `dev` | Active development — default working branch |
| `feature/description` | New feature or analysis section |
| `fix/description` | Bug or data correction |
| `draft/section-name` | Paper draft sections |

Examples:
```
feature/add-robustness-heteroskedasticity
fix/correct-cpi-base-year-2010
draft/introduction-revision
```

---

## File Naming Inside Repositories

### Data files
```
raw/bps_pdrb_province_2010_2023.dta     ← source_variable_scope_years
raw/viirs_ntl_indonesia_2012_2023.csv
processed/panel_pdrb_ntl_clean.dta
```

### Output files
```
output/tables/table1_summary_statistics.tex
output/tables/table3_pmg_mg_dfe.tex
output/figures/fig1_ntl_map_2023.png
output/figures/fig2_coefplot_lr.png
```

### Rules
- All lowercase
- Underscores between words (not hyphens — hyphens are for repo names)
- Descriptive: the filename should tell you what is inside without opening it
- Include year or version where relevant

---

## Commit Message Convention

Format: `type: short description (max 72 chars)`

| Type | When to use |
|------|-------------|
| `add` | New file, new analysis, new section |
| `fix` | Correcting an error |
| `update` | Updating existing content |
| `remove` | Deleting files |
| `docs` | Documentation only changes |
| `refactor` | Restructuring code without changing results |

Examples:
```
add: KPSS unit root tests for ln_pdrb and ln_ntl
fix: CPI deflator corrected from base 2000 to base 2010
update: extend panel to include 2023 data
docs: add data sources to data/README.md
```

---

*DEN Economic Lab Standards — Structure & Naming | Version 1.0 | February 2026*
