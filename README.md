# STM-Based Topic Modeling for Social Media Text in R

[![Language: R](https://img.shields.io/badge/Language-R-276DC3?style=flat&logo=r&logoColor=white)](https://www.r-project.org/)
[![Method: STM](https://img.shields.io/badge/Method-Structural%20Topic%20Model-blueviolet?style=flat)](https://www.structuraltopicmodel.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Topics: NLP](https://img.shields.io/badge/Domain-NLP%20%7C%20Social%20Media-informational?style=flat)]()

## Overview

This repository provides a **fully reproducible R workflow** for topic modeling on social media text using the `stm` (Structural Topic Model) package. It is designed for computational communication researchers who want a clean, documented pipeline from raw text to interpretable topics — including preprocessing, DFM construction, model fitting, topic inspection, and visualization.

This project complements and extends methods used in the **PhD thesis** of Sawood Anwar on Facebook Reactions and COVID-19 news engagement in India.

---

## 🔗 Related Projects

| Repository | Description |
|---|---|
| 🦠 [facebook-reactions-covid19-india](https://github.com/sawoodanwar/facebook-reactions-covid19-india) | PhD thesis project |
| ⏱️ [timeseries-facebook-engagement-r](https://github.com/sawoodanwar/timeseries-facebook-engagement-r) | Time-series toolkit: general, COVID-19 extension & misinfo spike detection |
| 💬 [sentiment-lexicon-comparison](https://github.com/sawoodanwar/sentiment-lexicon-comparison) | AFINN, Bing, NRC lexicon comparison in R |
| 📊 [meta-content-analysis](https://github.com/sawoodanwar/meta-content-analysis) | Facebook & Instagram health misinformation analysis |
| 🗳️ [reddit-political-misinfo-coding](https://github.com/sawoodanwar/reddit-political-misinfo-coding) | Reddit political communication manual coding project |
| 🔄 [cross-platform-engagement-analysis](https://github.com/sawoodanwar/cross-platform-engagement-analysis) | Unified cross-platform engagement framework (FB, IG, Reddit) |
| 🔴 [disinformation-detection-ml](https://github.com/sawoodanwar/disinformation-detection-ml) | ML classifier for disinformation detection in news posts |
| 🟣 [nlp-news-classification-r](https://github.com/sawoodanwar/nlp-news-classification-r) | Supervised NLP news classification by topic & credibility |
| 🟢 [crowdtangle-meta-api-workflow](https://github.com/sawoodanwar/crowdtangle-meta-api-workflow) | Academic data collection pipeline: CrowdTangle & Meta API |

---

## Research Objectives

- Preprocess social media text for topic modeling
- Build document-feature matrices (DFM) using `quanteda`
- Fit Structural Topic Models (STM) with metadata covariates
- Inspect and label topics using top terms and representative documents
- Visualize topic prevalence and thematic structure
- Export interpretable results for downstream analysis

---

## Methodology

| Step | Tool/Package | Description |
|---|---|---|
| Text cleaning | `tidyverse`, `stringr` | Remove URLs, mentions, punctuation |
| Tokenization | `quanteda`, `tidytext` | Tokenize, remove stopwords, build DFM |
| Model fitting | `stm` | STM with prevalence covariates |
| Topic search | `searchK()` | Evaluate optimal number of topics K |
| Topic labeling | `labelTopics()` | Top terms + representative documents |
| Visualization | `ggplot2` | Topic proportions and term plots |

---

## Repository Structure

```
stm-social-media-r/
├── data/
│   └── sample/               # Sample or synthetic data
├── scripts/
│   └── R/
│       ├── 01_preprocessing.R  # Text cleaning and DFM
│       ├── 02_stm_model.R      # Model fitting and searchK
│       └── 03_visualization.R  # Topic plots and exports
├── results/
│   ├── figures/              # Topic visualizations
│   └── tables/
│       ├── topic_info.csv      # Topic labels and top terms
│       └── documents_with_topics.csv
├── notebooks/
├── environment/
├── .gitignore
├── README.md
└── LICENSE
```

---

## Quick Start

```bash
git clone https://github.com/sawoodanwar/stm-social-media-r.git
cd stm-social-media-r
```

```r
install.packages(c("stm", "quanteda", "tidyverse", "tidytext", "ggplot2", "lubridate"))
source("scripts/R/01_preprocessing.R")
source("scripts/R/02_stm_model.R")
source("scripts/R/03_visualization.R")
```

---

## Expected Outputs

- `results/tables/topic_info.csv` — Topic labels and top terms
- `results/tables/documents_with_topics.csv` — Per-document topic probabilities
- `results/figures/` — Topic proportion plots and term visualizations

---

## Future Extensions

- Compare STM with LDA (`topicmodels` package)
- Add sentiment-by-topic analysis using `sentimentr`
- Add temporal topic evolution analysis
- Integrate transformer embeddings via `text` / `reticulate`

---

## Author

**Sawood Anwar** — PhD in Humanities (Text and Communication Sciences), defended 22 September 2025
University of Urbino Carlo Bo | Supervisor: Prof. Fabio Giglietto | Co-Supervisor: Prof. Giovanni Boccia Artieri

- 🔗 [GitHub](https://github.com/sawoodanwar) | 💼 [LinkedIn](https://www.linkedin.com/in/sawood-anwar/) | 🎓 [Google Scholar](https://scholar.google.com/citations?hl=en&user=GgsMu3sAAAAJ)

---

## License

MIT License. See [LICENSE](LICENSE).

*Keywords: Structural Topic Model, STM, Topic Modeling, Social Media Text Analysis, R, NLP, Computational Communication*
