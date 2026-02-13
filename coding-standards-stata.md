# Stata Coding Standards — DEN Economic Lab

All Stata do-files produced by DEN Economic Lab must follow these conventions.
The goal is that any researcher can run our code on a clean machine and
reproduce our results exactly.

---

## 1. File Header Block

Every do-file must begin with a standard header:

```stata
/*===========================================================================
  Project   : [Working Paper / Report Title]
  File      : [filename.do]
  Author(s) : [Name], DEN Economic Lab
  Created   : [YYYY-MM-DD]
  Modified  : [YYYY-MM-DD]
  Purpose   : [One sentence describing what this file does]
  Inputs    : [List input files]
  Outputs   : [List output files]
===========================================================================*/
```

---

## 2. Master Do-File (`master.do`)

Every project must have a `master.do` that:
- Clears the environment
- Sets all global macros (paths, parameters)
- Calls all other do-files in order
- Requires **zero manual intervention** to run end-to-end

```stata
/*===========================================================================
  Master Do-File — [Project Name]
  Run this file to reproduce all results from scratch.
===========================================================================*/

clear all
set more off
set matsize 10000
version 17                        // Set to your Stata version

* ── Paths ──────────────────────────────────────────────────────────────────
* IMPORTANT: All paths are relative. Do not use absolute paths.
global root    "."
global data    "$root/data"
global raw     "$data/raw"
global clean   "$data/processed"
global output  "$root/output"
global code    "$root/code"

* ── Run pipeline ─────────────────────────────────────────────────────────
do "$code/00_setup.do"            // Install packages
do "$code/01_clean.do"            // Data cleaning
do "$code/02_analysis.do"         // Main analysis
do "$code/03_output.do"           // Tables and figures

di "All done. Check /output for results."
```

---

## 3. Setup File (`00_setup.do`)

Every project must have a setup file that installs all required packages.
This ensures anyone can replicate without manually hunting for packages.

```stata
/*===========================================================================
  Setup — installs required packages
  Run this once before running master.do for the first time.
===========================================================================*/

* SSC packages
foreach pkg in xtdcce2 xtcd2 xtcse2 moremata estout coefplot {
    capture which `pkg'
    if _rc != 0 {
        ssc install `pkg', replace
        di "Installed: `pkg'"
    }
}

* Non-SSC packages
capture which xtpmg
if _rc != 0 {
    net install xtpmg, from(http://fmwww.bc.edu/repec/bocode/x/) replace
}
```

---

## 4. File Naming Convention

```
00_setup.do          ← always first
01_clean.do          ← data cleaning
02_merge.do          ← merging datasets (if needed)
03_analysis.do       ← main estimation
04_robustness.do     ← robustness checks
05_output.do         ← tables and figures
master.do            ← runs everything
```

Numbers ensure alphabetical order = execution order.

---

## 5. Path Rules

**Never use absolute paths.** They break on every other machine.

```stata
* ❌ WRONG
use "C:/Users/Krisna/Documents/project/data/raw/pdrb.dta", clear

* ✅ CORRECT
use "$raw/pdrb.dta", clear
```

All globals are defined once in `master.do`. Use them everywhere else.

---

## 6. Data Rules

- **Never modify raw data files.** Ever. Raw data goes in `data/raw/` and
  is never overwritten. If you need to clean it, save the cleaned version
  to `data/processed/`.
- **Never commit large data files to GitHub** (>50MB). Document the source
  and provide download instructions in `data/README.md`.
- **Always label your data:**
  ```stata
  label variable ln_pdrb    "Log GRDP (constant 2010 prices)"
  label variable ln_ntl     "Log nighttime light intensity (VIIRS)"
  label data "GRDP and NTL panel data, 34 provinces, 2012-2023"
  ```
- **Always note data sources** in the do-file with a comment.

---

## 7. Comments

Comments explain *why*, not just *what*. The code itself shows what is
happening — comments should explain the reasoning.

```stata
* ❌ Unhelpful comment
reg d.ln_pdrb d.ln_ntl    // run regression

* ✅ Helpful comment
* First difference specification to address unit roots (see Table 2, KPSS results)
* Province and year FE absorbed by within transformation
reg d.ln_pdrb d.ln_ntl, absorb(prov_id year) vce(cluster prov_id)
```

Use `//` for inline, `*` for standalone line comments, `/* */` for block
comments at the top of files.

---

## 8. Exporting Results

All results must be exported programmatically — never copy-paste from Stata
output manually.

```stata
* Tables — use esttab / estout
esttab mg pmg dfe using "$output/tables/table3_pmg_mg_dfe.tex", ///
    se star(* 0.10 ** 0.05 *** 0.01)                            ///
    label booktabs replace                                       ///
    title("PMG, MG, and DFE Estimates")                         ///
    mtitles("MG" "PMG" "DFE")

* Figures — use graph export
graph export "$output/figures/fig2_coefplot.png", replace width(1200)
```

Never save output manually from Stata GUI.

---

## 9. Reproducibility Checklist

Before pushing to GitHub, confirm:

- [ ] `master.do` runs from top to bottom on a **clean session** (`clear all` at top)
- [ ] All paths use globals, no absolute paths
- [ ] `00_setup.do` installs all packages needed
- [ ] Raw data is not modified anywhere in the pipeline
- [ ] All output files are generated by code, not manually edited
- [ ] `version X` is set in `master.do` to your Stata version
- [ ] All variables are labelled
- [ ] No sensitive data, passwords, or API keys in any file

---

## 10. Version Control Practices

- Work on a branch (`dev` or `feature/description`), not directly on `main`
- Commit often with clear messages:
  ```
  ✅ "Add KPSS unit root tests for ln_pdrb and ln_ntl"
  ✅ "Fix: CPI deflator was base year 2000, corrected to 2010"
  ❌ "updates"
  ❌ "fix stuff"
  ```
- Open a Pull Request when your work is ready — at least one other member
  reviews before merging to `main`
- Tag the commit when you submit a working paper: `git tag v0.1-submission`

---

*DEN Economic Lab Standards — Stata | Version 1.0 | February 2026*
