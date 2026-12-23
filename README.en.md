# Customer Churn Prediction on Telco Customer Churn (Bookdown)

[Español](README.md) · **English**

<p align="center">
  <a href="https://nataly-cardenas.github.io/Telco_Churn_Bookdown/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/telco-bookdown-en.svg" width="100%" alt="Lost signal: Telco Customer Churn, Bookdown edition"/></a>
</p>

[![R 4.4](https://img.shields.io/badge/R-4.4-0601AB?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
[![Bookdown](https://img.shields.io/badge/Bookdown-bs4__book-2044FA?style=for-the-badge&logo=rstudioide&logoColor=white)](https://nataly-cardenas.github.io/Telco_Churn_Bookdown/)
[![Dataset](https://img.shields.io/badge/Dataset-Kaggle-776EFE?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24268653.svg)](https://doi.org/10.5281/zenodo.24268653)

This repository contains the book of the Machine Learning project on customer churn at a telecommunications company,
written in R with Bookdown. It is the R edition of the
[project's Jupyter Book](https://nataly-cardenas.github.io/Telco_Churn_JBook/): each chapter is an R Markdown file whose
code runs when the book is built and generates every table and chart.

*The book is written in Spanish.*

## The four editions of the project

| Edition | What you will find | Live | Code |
|---|---|---|---|
| **Jupyter Book** | Experiments, our own model and the book in Python | [Open](https://nataly-cardenas.github.io/Telco_Churn_JBook/) | [Telco_Churn_JBook](https://github.com/Nataly-Cardenas/Telco_Churn_JBook) |
| **Bookdown** (this repository) | The book, R edition | [Open](https://nataly-cardenas.github.io/Telco_Churn_Bookdown/) | [Telco_Churn_Bookdown](https://github.com/Nataly-Cardenas/Telco_Churn_Bookdown) |
| **Dash** | Python dashboard with live prediction | [Open](https://dash-telco-churn-ml.onrender.com/#inicio) | [Dash_Telco_Churn](https://github.com/Nataly-Cardenas/Dash_Telco_Churn) |
| **Shiny** | R dashboard with live prediction | [Open](https://z2nlvx-n0taly-c0rdenas.shinyapps.io/telco-churn/) | [Shiny_Telco_Churn](https://github.com/Nataly-Cardenas/Shiny_Telco_Churn) |

---

## About the project

IBM's public Telco Customer Churn dataset describes 7,043 customers in 21 columns: contracted services, account data,
demographics and whether the customer left the service in the last month (26.5% did). The goal is to identify the
customers at highest risk of churning and the associated factors, without producing too many false alarms. The work has
two stages.

**1. Comparison of reference models.** After an exploratory analysis done on the training set only and a leakage-free
preprocessing, 112 configurations were evaluated (7 models, 4 balancing techniques and 4 hyperparameter optimization
methods) with nested cross-validation. Random Forest and XGBoost with SMOTE reached the highest F1 for the churn class
(0.638), followed by logistic regression (0.634), with no statistically detectable differences between them.

**2. Our own model: RegionalMAPEM.** It is a rule for combining calibrated classifiers with weights that change with the
region of the customer space, estimated by maximum a posteriori with EM and a Dirichlet prior towards the global weights. It was
compared with 11 benchmarks under a pre-registered protocol on Telco and three additional datasets. It ties with the best
benchmark, logistic regression with splines (log-loss of 0.41127 versus 0.41130), beats 7 of the 11 benchmarks and does
not meet the definition of superiority.

---

## Book contents

| File | Chapter |
|---|---|
| `index.Rmd` | Cover, executive summary, introduction, theoretical framework and data dictionary |
| `01-correcciones.Rmd` | Correction log and data leakage audit |
| `02-eda.Rmd` | Exploratory data analysis |
| `03-preprocesamiento.Rmd` | Preprocessing and base model |
| `04-modelado-avanzado.Rmd` | Advanced modeling: the 112 configurations, statistical tests, calibration and interpretability |
| `05-literatura.Rmd` | Literature review and novelty |
| `06-modelo-propio.Rmd` | Our own model: region-based weighting with MAP-EM |
| `07-validacion.Rmd` | Protocol and statistical validation |
| `08-evaluacion-ampliada.Rmd` | Extended evaluation and robustness |
| `09-dashboard.Rmd` | Dashboard and deployment |
| `10-conclusiones.Rmd` | Conclusions and limitations |
| `11-reproducibilidad.Rmd` | Reproducibility and bibliography |
| `12-codigo-experimento.Rmd` | Appendix: training code of the 112 configurations |
| `13-paper.Rmd` | Appendix: web version of the paper |
| `14-guia-repositorio.Rmd` | Appendix: repository guide |

---

## Repository structure

```text
Telco_Churn_Bookdown/
│
├── index.Rmd, 01-...Rmd to 14-...Rmd    # Book chapters (see the table above)
├── _bookdown.yml, _output.yml           # Book configuration and table of contents
├── construir_libro.R                    # Builds the book in _book/
├── references.bib                       # Bibliography
│
├── R/salidas.R                          # knitr options and collapsible code
├── R/estilos.R                          # Styles, top bar and footer
├── R/presentacion.R                     # Table and figure formatting for the results chapters
├── R/complementos/                      # Isotonic calibration, Successive Halving and computational optimization
│
├── WA_Fn-UseC_-Telco-Customer-Churn.csv # Original data (IBM)
├── train_index.csv, test_index.csv      # 80/20 split (development and hold-out)
├── resultados_modelado/                 # Saved results of the 112 configurations
├── experiments/                         # Tables from our own model's evaluation and the literature review
├── resultados_modelo_propio/            # Saved outputs of the RegionalMAPEM pilot
├── Imagenes/, paper/                    # Logo, dashboard screenshots, figures and papers in PDF
│
└── .github/workflows/book.yml           # Builds and publishes the book to GitHub Pages
```

The exploratory analysis and the preprocessing start from the original CSV. The other chapters work on the saved
experiment results (`resultados_modelado/`, `experiments/` and `resultados_modelo_propio/`), because retraining every
model takes several days; the R code reads them and generates the tables and charts. The code that trained the models is
in the [Telco_Churn_JBook](https://github.com/Nataly-Cardenas/Telco_Churn_JBook) repository.

---

## Building the book on your computer

R 4.4 or later is required. RStudio already includes Pandoc; if you do not use RStudio, also install
[Pandoc](https://pandoc.org/installing.html).

```r
install.packages(c("bookdown", "rmarkdown", "knitr", "htmltools", "bslib", "downlit", "xml2",
                   "readr", "dplyr", "tidyr", "purrr", "stringr", "tibble", "plotly", "digest", "moments",
                   "jsonlite", "ggplot2", "patchwork", "tidymodels", "glmnet", "kableExtra", "shapviz"))
```

From the project folder:

```bash
Rscript construir_libro.R
```

Then open `_book/index.html` in the browser.

When the `main` branch is updated, GitHub Actions builds the book and publishes it to GitHub Pages (in Settings, Pages,
the Source option must be "GitHub Actions").

---

## How to cite

Rivera Figueredo, L. S. y Cárdenas Izaquita, N. A. (2026). *Predicción de abandono de clientes en Telco Customer Churn
y modelo RegionalMAPEM* (v1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.24268653

---

## Authors

- Laura S. Rivera Figueredo (`sriveral@uninorte.edu.co`)
- Natalý A. Cárdenas Izaquita (`nizaquita@uninorte.edu.co`)

Department of Mathematics, Physics and Data Science, Universidad del Norte, Barranquilla, Colombia.
