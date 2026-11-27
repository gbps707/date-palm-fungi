# Global Synthesis of Fungi Associated with *Phoenix dactylifera* L.

[![Live Dashboard](https://img.shields.io/badge/Interactive_Dashboard-Open_Live-c84b46?style=for-the-badge)](https://gbps707.github.io/date-palm-fungi/)
[![DOI](https://img.shields.io/badge/Zenodo-DOI_Pending-2a7686?style=for-the-badge)](https://doi.org/10.5281/zenodo.xxxxxxx)
[![Code License: MIT](https://img.shields.io/badge/Code_License-MIT-434079?style=for-the-badge)](LICENSE)
[![Data License: CC BY 4.0](https://img.shields.io/badge/Data_License-CC_BY_4.0-26a388?style=for-the-badge)](https://creativecommons.org/licenses/by/4.0/)

<p align="center">
  <img src="preview.jpg" alt="Global distribution map of fungi associated with Phoenix dactylifera L." width="850">
</p>

> **🔗 Access the Interactive Dashboard:** [https://SEU-USUARIO.github.io/date-palm-fungi/](https://SEU-USUARIO.github.io/date-palm-fungi/)

---

## About this Project

The date palm (*Phoenix dactylifera* L.) is a keystone species in arid ecosystems and a major global agricultural commodity. This repository hosts a curated global checklist, interactive statistical dashboard, and reproducible open-science pipeline synthesizing the fungal diversity, ecological guilds, host micro-habitats, and spatial sampling biases associated with *P. dactylifera* worldwide.

Developed within the Post-Graduate Program in Botany (**PPGBOT**) at the **Universidade Estadual de Feira de Santana (UEFS)**, Bahia, Brazil.

### Dataset Snapshot

| Metric | Summary |
| :--- | :--- |
| **Curated Occurrence Records** | **1,331** global records (filtered from 1,879 raw occurrences) |
| **Unique Fungal Species** | **447** species across **4 phyla** |
| **Taxonomic Breakdown** | Ascomycota (348; 77.9%), Glomeromycota (47; 10.5%), Basidiomycota (42; 9.4%), Mucoromycota (10; 2.2%) |
| **Ecological Guilds** | Pathogenic (64.09%), Saprobic (23.22%), Endophytic (6.54%), Arbuscular (5.86%), Undetermined (0.30%) |
| **Taxonomic Standardization** | Catalogue of Life (ChecklistBank 3LR API) and manual audit via Index Fungorum |
| **Functional Trait Assignment** | Literature records complemented with FungalTraits v. 1.2 |

---

## Dashboard Features

The standalone HTML dashboard (`index.html`) runs entirely in the browser (with Light/Dark Mode support) and is organized into four tabs:

* **Home:** Project overview, authorship, funding, citation info, and direct Base64 downloads for all raw data and scripts.
* **Checklist:** Hierarchical, expandable species checklist featuring accepted names, taxonomic authorities, original reported names (synonyms and orthographic variants), literature references, multi-facet deep filters (Phylum, Guild, Substrate, Country, and free-text search), and one-click **CSV/JSON export** of filtered results.
* **Statistical Results:** FAOSTAT global market rankings, descriptive statistics, Chi-square contingency test and standardized residuals (guild × micro-habitat), Negative Binomial regression modeling sampling bias, tripartite network topology, and species rarefaction/extrapolation curves.
* **Scripts & Raw Data:** Embedded reproducible code and direct file downloads without external dependencies.

---

## Reproducibility & Included Files

All core files are embedded inside the dashboard (**Home** and **Scripts & Raw Data** tabs) for one-click download:

* `dataset_full.xlsx` — Curated raw occurrence dataset with original and standardized taxonomy.
* `fungal_pipeline.ipynb` — Main Python analytical pipeline (data cleaning, deduplication, descriptive stats, Chi-square, GLM/Negative Binomial regression, visualizations, and iNEXT JSON export).
* `audit_names_COL.py` — Automated taxonomic authority audit script querying the Catalogue of Life (ChecklistBank 3LR) API.
* `rarefaction.r` — R script for incidence-based rarefaction and extrapolation curves using `iNEXT` and `ggplot2`.

### Software Requirements

* **Python (v. 3.13+):**
  ```bash
  pip install pandas numpy matplotlib seaborn plotly country_converter openpyxl nbformat kaleido scipy adjustText Pillow statsmodels requests
  ```
* **R:**
  ```r
  install.packages(c("iNEXT", "ggplot2", "jsonlite"))
  ```
* **Spatial & Network Mapping:** QGIS (v. 3.44.5) and VOSviewer (v. 1.6.20).

---

## How to Cite

If you use this dataset, dashboard, or scripts in your research, please cite:

> Souza, G. B. P., & Gusmão, L. F. P. (2026). Global synthesis of diversity and distribution of fungi associated with *Phoenix dactylifera* L. (Version 1.0) [Dataset and interactive dashboard]. Zenodo. https://doi.org/10.5281/zenodo.xxxxxxx

```bibtex
@dataset{souza_gusmao_2026_phoenix_dactylifera,
  author       = {Souza, Gustavo Bernardo Paiva de and Gusm{\~a}o, Lu{\'i}s Fernando Pascholati},
  title        = {{Global synthesis of diversity and distribution of fungi associated with Phoenix dactylifera L.}},
  year         = 2026,
  publisher    = {Zenodo},
  version      = {1.0},
  doi          = {10.5281/zenodo.xxxxxxx},
  url          = {[https://doi.org/10.5281/zenodo.xxxxxxx](https://doi.org/10.5281/zenodo.xxxxxxx)}
}
```

---

## Authors & Funding

* **Gustavo Bernardo Paiva de Souza** (Researcher & Developer) — [ORCID: 0009-0005-0149-8239](https://orcid.org/0009-0005-0149-8239) · [gbps707@gmail.com](mailto:gbps707@gmail.com)
* **Luís Fernando Pascholati Gusmão** (Advisor) — [ORCID: 0000-0003-3288-3971](https://orcid.org/0000-0003-3288-3971)

**Affiliation:** Departamento de Ciências Biológicas, Programa de Pós-graduação em Botânica (PPGBOT), Universidade Estadual de Feira de Santana (UEFS), Feira de Santana, Bahia, Brazil.

**Funding:** Supported by the Fundação de Amparo à Pesquisa do Estado da Bahia (**FAPESB**, Process nº `071.3699.2025.0012932-41`).

---

## License

* **Code (`index.html`, Python & R scripts):** Licensed under the [MIT License](LICENSE).
* **Dataset & Dashboard Content:** Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
