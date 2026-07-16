# STM Topic Modeling for Social Media Text in R

[![Language: R](https://img.shields.io/badge/Language-R-276DC3?style=flat&logo=r&logoColor=white)](https://www.r-project.org/)
[![Method: Structural Topic Model](https://img.shields.io/badge/Method-Structural%20Topic%20Model-blueviolet?style=flat)](https://www.structuraltopicmodel.com/)
[![Package: stm](https://img.shields.io/badge/Package-stm-4B0082?style=flat)](https://cran.r-project.org/package=stm)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A fully reproducible **R workflow for Structural Topic Modeling (STM)** on social media text. Designed for computational communication researchers who need a clean, documented pipeline from raw text to interpretable topics — with support for metadata covariates (time, source, platform, experimental condition).

STM extends LDA by allowing document-level metadata to influence both **topic prevalence** (how often a topic appears) and **topic content** (how topics are linguistically expressed). This makes it particularly powerful for studying how news coverage or public discourse varies across outlets, time periods, or user groups.

---

## 🔗 Related Projects

| Repository | Description |
|---|---|
| 🦠 [facebook-reactions-covid19-india](https://github.com/sawoodanwar/facebook-reactions-covid19-india) | PhD thesis — multi-method analysis including topic modeling |
| 🧠 [bertopic-media-topics](https://github.com/sawoodanwar/bertopic-media-topics) | Embedding-based topic modeling alternative (Python) |
| ⏱️ [timeseries-facebook-engagement-r](https://github.com/sawoodanwar/timeseries-facebook-engagement-r) | Time-series toolkit for engagement data |
| 💬 [sentiment-lexicon-comparison](https://github.com/sawoodanwar/sentiment-lexicon-comparison) | AFINN, Bing, NRC lexicon comparison in R |

---

## 📌 Overview

This repository provides three modular R scripts covering the full STM workflow:

1. **Preprocessing** — text cleaning, tokenization, DFM construction (`quanteda`)
2. **Model fitting** — STM with optional prevalence and content covariates
3. **Visualization** — topic prevalence, top terms, topic correlations, and covariate effects

---

## 🔬 Methodology

### What is Structural Topic Modeling?

STM (Roberts et al., 2019) is a generative probabilistic model that assigns each document a **distribution over topics** and each topic a **distribution over words**. Unlike LDA, STM incorporates document-level covariates:

- **Prevalence covariates** (e.g., `time`, `news_outlet`): influence *how much* each topic appears in a document
- **Content covariates** (e.g., `source`): influence *which words* define each topic

This makes STM ideal for research questions such as: *Do different news outlets frame COVID-19 differently? Does topic prevalence change over time?*

---

### Step 1 — Text Preprocessing

Raw social media text is cleaned and prepared for modeling using `quanteda`:

```r
library(quanteda)
library(tidyverse)

# Build corpus
corpus_obj <- corpus(df, text_field = "text")

# Tokenize and clean
toks <- tokens(corpus_obj,
  remove_punct    = TRUE,
  remove_symbols  = TRUE,
  remove_numbers  = TRUE,
  remove_url      = TRUE
) |>
  tokens_remove(stopwords("en")) |>
  tokens_wordstem()

# Build document-feature matrix
dfm_obj <- dfm(toks) |>
  dfm_trim(min_termfreq = 5, min_docfreq = 2)
```

### Step 2 — Model Selection (Choosing K)

A key decision in STM is the number of topics K. This workflow uses `searchK()` to evaluate candidate values across:
- **Semantic coherence** — top words co-occur frequently in the same documents
- **Exclusivity** — top words are distinctive to each topic, not shared across many
- **Held-out likelihood** — model fit on withheld documents

```r
library(stm)

# Convert quanteda DFM to stm format
stm_input <- convert(dfm_obj, to = "stm")

# Evaluate K = 10, 15, 20, 25, 30
k_search <- searchK(
  documents = stm_input$documents,
  vocab     = stm_input$vocab,
  K         = c(10, 15, 20, 25, 30),
  data      = stm_input$meta,
  verbose   = FALSE
)
plot(k_search)
```

### Step 3 — Fitting the STM

Once K is selected, fit the final model with covariates:

```r
stm_model <- stm(
  documents = stm_input$documents,
  vocab     = stm_input$vocab,
  K         = 20,
  prevalence = ~ news_outlet + s(day_index),   # prevalence covariates
  data      = stm_input$meta,
  init.type = "Spectral",
  verbose   = FALSE
)
```

> **Note:** `s(day_index)` fits a spline to capture non-linear temporal trends in topic prevalence.

### Step 4 — Inspecting and Labeling Topics

Extract top words and representative documents to manually assign interpretive labels:

```r
# Top words per topic (four perspectives)
labelTopics(stm_model, n = 10)

# Most representative documents for each topic
findThoughts(stm_model,
  texts = df$text,
  n     = 3,
  topics = 1:20
)
```

For large-scale corpora, top terms and representative documents can be passed to an LLM (e.g., GPT-4) for automated label generation — see [facebook-reactions-covid19-india](https://github.com/sawoodanwar/facebook-reactions-covid19-india) for this approach.

### Step 5 — Estimating Covariate Effects

Quantify how metadata covariates relate to topic prevalence:

```r
effect_fit <- estimateEffect(
  1:20 ~ news_outlet + s(day_index),
  stmobj   = stm_model,
  metadata = stm_input$meta
)

# Plot the effect of news_outlet on topic 5 prevalence
plot(effect_fit, covariate = "news_outlet", topics = 5,
     model = stm_model, method = "pointestimate")
```

### Step 6 — Visualization

The visualization script (`03_visualization.R`) produces publication-ready plots:
- **Topic prevalence bar chart** — proportion of corpus devoted to each topic
- **Top-term facets** — `ggplot2` bar charts of top terms per topic
- **Topic correlation network** — which topics co-occur in the same documents
- **Temporal trends** — topic prevalence over time using `estimateEffect` with `s()`

---

## 📂 Repository Structure

```
stm-social-media-r/
├── scripts/R/
│   ├── 01_preprocessing.R    # Corpus → tokenization → DFM construction
│   ├── 02_stm_model.R        # searchK, model fitting, covariate effects
│   └── 03_visualization.R    # Topic prevalence, top terms, temporal trends
├── data/sample/
├── results/
│   ├── figures/
│   └── tables/
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 Usage

### Prerequisites

```r
install.packages(c(
  "stm", "quanteda", "quanteda.textstats",
  "tidyverse", "tidytext", "ggplot2",
  "lubridate", "patchwork"
))
```

### Input Data Format

Expect a data frame (or CSV) with at minimum:

| Column | Type | Description |
|---|---|---|
| `text` | character | Post or article text |
| `news_outlet` | factor | Source / outlet name |
| `created_at` | date | Publication date |
| `day_index` | integer | Days since study start (for splines) |

### Run the Pipeline

```r
# Step 1: Preprocess
source("scripts/R/01_preprocessing.R")

# Step 2: Fit model (set K inside the script or pass as argument)
source("scripts/R/02_stm_model.R")

# Step 3: Visualize results
source("scripts/R/03_visualization.R")
```

All outputs (figures, tables, saved model object) are written to `results/`.

---

## 📊 Expected Outputs

| Output | Description |
|---|---|
| `results/stm_model.rds` | Fitted STM model object |
| `results/tables/topic_labels.csv` | Topic ID, top words, manual/LLM label |
| `results/figures/topic_prevalence.png` | Bar chart of topic proportions |
| `results/figures/topic_terms_facets.png` | Top-term bar charts per topic |
| `results/figures/topic_trend_*.png` | Temporal prevalence plots |

---

## 📖 Key References

- Roberts, M. E., Stewart, B. M., & Tingley, D. (2019). stm: An R Package for Structural Topic Models. *Journal of Statistical Software*, 91(2), 1–40. https://doi.org/10.18637/jss.v091.i02
- Benoit, K., et al. (2018). quanteda: An R package for the quantitative analysis of textual data. *Journal of Open Source Software*, 3(30), 774. https://doi.org/10.21105/joss.00774

---

## 📬 Author

**Sawood Anwar** — PhD in Humanities (Text and Communication Sciences)
University of Urbino Carlo Bo, Italy | Defended: 22 September 2025
Supervisor: Prof. Fabio Giglietto

[![GitHub](https://img.shields.io/badge/GitHub-sawoodanwar-181717?style=flat&logo=github)](https://github.com/sawoodanwar)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sawood--anwar-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/sawood-anwar/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Sawood%20Anwar-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=Z2kACpkAAAAJ&hl=en)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--2819--9179-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0009-0000-2819-9179)

---

## 📝 License

MIT License. See [LICENSE](LICENSE).

---

*Keywords: Structural Topic Model, STM, topic modeling, R, quanteda, social media, NLP, computational communication, covariate effects, text analysis, COVID-19*
