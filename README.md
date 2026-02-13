# DEN Economic Lab — Standards & Handbook

This repository defines the standards, conventions, and workflows for all
analysis produced by DEN Economic Lab. All lab members are expected to follow
these guidelines. All public repositories should conform to these standards.

> **Why this matters:** Our mission is transparent, reproducible public analysis.
> Consistent standards across all repositories make it possible for any researcher
> anywhere to pick up our work and replicate it from scratch. That is the bar
> we hold ourselves to.

---

## Contents

| Document | Description |
|----------|-------------|
| [Repository Structure](repo-structure.md) | How to organise any new repo |
| [Stata Standards](coding-standards-stata.md) | Do-file conventions and best practices |
| [R Standards](coding-standards-r.md) | R script conventions |
| [Naming Conventions](naming-conventions.md) | Files, variables, branches |
| [Data Management](data-management.md) | Raw vs clean data, storage, licensing |
| [Citation Guide](citation-guide.md) | How to cite our work and others' |
| [Release Workflow](release-workflow.md) | How to publish a working paper or dataset |

---

## The One Rule That Covers Everything

> **A researcher with no prior knowledge of the project must be able to clone
> the repository, run one file, and reproduce every table and figure in the paper.**

If your repo does not meet this standard, it is not ready to be public.

---

## Quick Reference: Starting a New Project

1. Go to [den-econ/template-repo](https://github.com/den-econ/template-repo)
2. Click **Use this template** → Create new repository
3. Name it following the [naming convention](naming-conventions.md):
   `WP-00X-short-title` or `REPORT-topic-year`
4. Fill in `README.md` using the template prompts
5. Add `CITATION.cff` with your author details
6. Create a branch `dev` — never work directly on `main`
7. Invite team members with appropriate permissions

---

## Versioning Policy

| Tag | Meaning |
|-----|---------|
| `v0.x` | Draft / working paper stage |
| `v1.0` | Published / submitted version |
| `v1.x` | Post-publication corrections |

Always create a GitHub Release when submitting or publishing. This triggers
automatic archiving to Zenodo and mints a DOI.

---

## Getting Help

- **Standards questions**: Open a Discussion in this repo
- **Urgent**: Contact the lab lead directly
- **Suggestions to improve these standards**: Open a Pull Request with your
  proposed change and a brief justification

---

*Last updated: February 2026*  
*DEN Economic Lab — Open Analysis for Public Good*
