# B-FOREST SOP

[![Version](https://img.shields.io/badge/version-2.0-2e7d32)](CITATION.cff)
[![Licence: CC BY 4.0](https://img.shields.io/badge/licence-CC%20BY%204.0-lightgrey)](LICENSE)
[![Built with Quarto](https://img.shields.io/badge/built%20with-Quarto-39729E)](https://quarto.org)
![Languages](https://img.shields.io/badge/languages-English%20%7C%20Bahasa%20Indonesia-blue)

Standard operating procedures for forest restoration and biodiversity monitoring in **The Batang Asai Forest
Restoration (B-FOREST)**, Jambi, Sumatra.

**Read online:** [English](https://faunaflora-ip-bforest-sop.share.connect.posit.cloud/en/) · [Bahasa Indonesia](https://faunaflora-ip-bforest-sop.share.connect.posit.cloud/)

Version 2.0, effective 18 November 2026. The English text is the master version; the Indonesian text follows it.

## Contents

- [What is covered](#what-is-covered)
- [Link with the B-FOREST dashboard](#link-with-the-b-forest-dashboard)
- [Downloads](#downloads)
- [Repository structure](#repository-structure)
- [Build the site](#build-the-site)
- [Updating the SOPs](#updating-the-sops)
- [Contributing](#contributing)
- [Citation](#citation)
- [Licence](#licence)

## What is covered

| Part | Procedures |
|---|---|
| Safety and environment | ESS-001 to ESS-003 |
| Nursery | INFRA-001, NURSERY-001 to NURSERY-007 |
| Restoration | RESTORE-001 to RESTORE-003 |
| Biodiversity monitoring | BIO-SMART-001 (patrol), BIO-CT-001 (camera trap), BIO-PAM-001 (acoustic), BIO-PSP-001 (vegetation plots) |
| Appendices | Reference tables, field forms, references |

## Link with the B-FOREST dashboard

This site is part of the **B-FOREST Information System**. The SOPs set out how field data are collected; the B-FOREST
dashboard (R Shiny) receives, checks and displays those data. The dashboard's **Guidance** link opens this site.

```mermaid
flowchart LR
  A["SOPs and field forms<br/>(this repository)"] --> B["Field teams collect data"]
  B --> C["Upload to the dashboard"]
  C --> D["Admin review"]
  D -->|approved| E["B-FOREST dashboard"]
  E -. Guidance link .-> A
```

| Field work | What reaches the dashboard |
|---|---|
| Nursery | Purchase order, Forms 01, 02a and 02b |
| Planting and monitoring | Forms 03 and 04, fixed photo points, planting-block maps |
| Biodiversity | Camera-trap data, SMART patrol exports, acoustic results |
| Paper records | Scanned field forms |

When a form or a procedure changes here, check that the dashboard's upload templates and checks still match it.
The dashboard is maintained in a separate repository.

## Downloads

| File | Content |
|---|---|
| [SOP, English (Word)](https://github.com/FaunaFlora-IP/Bforest-SOP/raw/main/downloads/B-FOREST_SOP_Restoration_Biodiversity_Monitoring_EN_v2.0.docx) | Full document |
| [SOP, Bahasa Indonesia (Word)](https://github.com/FaunaFlora-IP/Bforest-SOP/raw/main/downloads/B-FOREST_SOP_Restoration_Biodiversity_Monitoring_ID_v2.0.docx) | Full document |
| [All forms, print (PDF)](https://github.com/FaunaFlora-IP/Bforest-SOP/raw/main/downloads/All_Forms_Print.pdf) | Paper forms for the field |
| [All forms, Excel (ZIP)](https://github.com/FaunaFlora-IP/Bforest-SOP/raw/main/downloads/All_Forms_Excel.zip) | Data entry sheets |
| [Priority species list (Excel)](https://github.com/FaunaFlora-IP/Bforest-SOP/raw/main/downloads/restoration_splist.xlsx) | Table T1 |

Single forms are listed in the Forms appendix on the site. The field forms are in Indonesian.

## Repository structure

```text
.
├── en/              English SOPs (master)
├── id/              Indonesian SOPs
├── downloads/       Word documents, forms and species list
├── images/          Figures and photos
├── index.qmd        Home page (Indonesian); en/index.qmd is the English one
├── _quarto.yml      Site settings, menus and footer
├── _variables.yml   Download links used by both languages
├── styles.scss      Colours and layout
└── lang.html        English menu names
```

## Build the site

Requires [Quarto](https://quarto.org/docs/get-started/).

```bash
git clone https://github.com/FaunaFlora-IP/Bforest-SOP.git
cd Bforest-SOP
quarto preview    # local preview
quarto render     # build the whole site into _site/
```

In RStudio, use **Build > Render Website**. The **Render** button on an open file builds that page only.

The live site is hosted on [Posit Connect Cloud](https://connect.posit.cloud).

## Updating the SOPs

1. Edit the English page in `en/`, then the matching page in `id/`.
2. For a new version, change the version and effective date on each SOP page, add a row to its revision history, and
   update the home pages, the footer in `_quarto.yml`, `CITATION.cff` and `.zenodo.json`.
3. Update the Word documents and forms in `downloads/`.
4. Run `quarto render`, check both languages, then publish.

## Contributing

Corrections and suggestions from field teams and partners are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and
[CONTRIBUTORS.md](CONTRIBUTORS.md).

## Citation

> Fauna & Flora's Indonesia Programme (2026). *B-FOREST SOP: Restoration and Biodiversity Monitoring (The Batang Asai
> Forest Restoration)*. Version 2.0. https://github.com/FaunaFlora-IP/Bforest-SOP

Citation metadata is in [CITATION.cff](CITATION.cff).

## Licence

© 2026 Fauna & Flora's Indonesia Programme.

The text, tables and blank forms are licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
Logos, photographs and third-party figures are **not** covered. See [LICENSE](LICENSE).
