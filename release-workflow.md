# Release Workflow — DEN Economic Lab

This document describes how to publish a working paper or dataset so that
it is permanently citable with a DOI and archived on Zenodo.

---

## Overview

```
Analysis complete → GitHub Release → Zenodo archives → DOI minted → Cite in paper
```

---

## Step 1: Prepare the Repository

Before releasing, run through the full reproducibility checklist:

- [ ] `master.do` (or `main.R`) runs clean from top to bottom on a fresh session
- [ ] All packages installed via `00_setup.do`
- [ ] No absolute file paths anywhere
- [ ] Raw data untouched; processed data generated entirely by code
- [ ] All output files in `/output`, generated programmatically
- [ ] `README.md` is complete (answers all 5 questions — see repo-structure.md)
- [ ] `CITATION.cff` is filled in with correct authors, title, year
- [ ] `data/README.md` documents all data sources
- [ ] `LICENSE` is present (CC-BY 4.0)
- [ ] No sensitive data, no API keys, no passwords in any file
- [ ] `.gitignore` is in place

Have a second lab member verify the checklist independently.

---

## Step 2: Final Commit and Tag

```bash
# Ensure you are on main branch and up to date
git checkout main
git pull

# Create a version tag
# For initial working paper submission: v0.1
# For published / final version: v1.0
git tag -a v0.1 -m "Initial working paper submission — WP-003"
git push origin v0.1
```

---

## Step 3: Create a GitHub Release

1. Go to your repository on GitHub
2. Click **Releases** (right sidebar) → **Draft a new release**
3. Select your tag (`v0.1`)
4. **Release title**: `WP-003: Forecasting Indonesian Economic Growth Using Night Light (v0.1)`
5. **Description**: Paste the abstract of your paper
6. Check **Set as a pre-release** if this is a working paper (uncheck for final)
7. Click **Publish release**

GitHub now creates a snapshot of the entire repository at this point.

---

## Step 4: Connect Zenodo (One-Time Setup)

Do this once for the organization — it applies to all future releases:

1. Go to [zenodo.org](https://zenodo.org) → Log in with GitHub
2. Go to [zenodo.org/account/settings/github](https://zenodo.org/account/settings/github)
3. Find `den-econ/[repo-name]` and toggle it **ON**

After this, every GitHub Release you create will **automatically** trigger
Zenodo to archive it and mint a DOI. You do not need to upload anything manually.

---

## Step 5: Get and Add the DOI

1. After creating the GitHub Release, wait ~5 minutes
2. Go to [zenodo.org](https://zenodo.org) → check your uploads
3. Your repository will appear with a DOI like:
   `https://doi.org/10.5281/zenodo.XXXXXXX`
4. Copy the DOI and add it to:
   - `README.md` (How to Cite section)
   - `CITATION.cff`
   - The paper itself

Zenodo also gives you a **DOI badge** you can add to your README:

```markdown
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
```

---

## Step 6: Update CITATION.cff

```yaml
cff-version: 1.2.0
message: "If you use this analysis, please cite as below."
type: software
authors:
  - family-names: Gupta
    given-names: Krisna
    orcid: https://orcid.org/XXXX-XXXX-XXXX-XXXX
    affiliation: DEN Economic Lab
  - family-names: Ginting
    given-names: Timothy
    affiliation: DEN Economic Lab
  - family-names: Afidatie
    given-names: Meizahra
    affiliation: DEN Economic Lab
title: "Forecasting Indonesian Economic Growth Using Night Light"
version: 0.1
date-released: 2026-02-13
url: "https://github.com/den-econ/WP-003-night-light-forecasting"
doi: 10.5281/zenodo.XXXXXXX
```

GitHub renders this as a **Cite this repository** button in the sidebar —
making it one-click for other researchers to cite your work correctly.

---

## Version History

| Tag | Event |
|-----|-------|
| `v0.1` | Working paper first circulated |
| `v0.2` | Revision after comments |
| `v1.0` | Accepted / published |
| `v1.1` | Post-publication correction (document what changed in release notes) |

---

## Announcing the Release

After publishing, announce on:
- Lab Twitter/X account: include DOI link and one-line finding
- Indonesian economics community mailing lists / forums
- Personal academic pages of co-authors
- ResearchGate and SSRN (upload PDF with DOI)

---

*DEN Economic Lab Standards — Release Workflow | Version 1.0 | February 2026*
