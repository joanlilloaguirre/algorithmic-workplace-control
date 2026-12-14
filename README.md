# Three Ways Europeans Respond to AI at Work

**Mapping public tolerance of algorithmic workplace control in Europe through latent profiling, supervised prediction and explainable machine learning.**

Joan Lillo Aguirre · Human-Centered AI research · 2026

---

## Research overview

Can people welcome AI that improves worker safety while resisting the same technology when it is used to monitor, assess or dismiss employees?

This exploratory study examines how public attitudes vary across workplace AI functions, age groups and management status. It then identifies patterns of tolerance and tests whether wider social, digital, institutional and governance variables can distinguish those patterns.

The study uses **26,404 respondents** from Eurobarometer 101.4 (ZA8844), including the Special Eurobarometer 554 module on artificial intelligence and the future of work. The research was developed as part of my postgraduate studies in Human-Centered AI Technologies.

## Analytical workflow

```mermaid
flowchart TD
    A["Eurobarometer 101.4"] --> B["Questionnaire review and variable selection · 151 variables"]
    B --> C["Route-aware preparation and EDA · 85 columns"]
    C --> D["One-hot encoding of profile indicators"]
    D --> E["Gaussian mixture modelling · 3 profiles"]
    C --> F["58 non-profile predictors"]
    E --> G["Supervised prediction of profile membership"]
    F --> G
    G --> H["Model evaluation and permutation importance"]
    H --> I["Human-centred interpretation and ethics review"]
```

The adapted CRISP-DM workflow combines questionnaire-led variable selection, route-aware data preparation, exploratory analysis, model-based profiling, supervised prediction and an ethics review. Missingness arising from questionnaire eligibility is treated differently from ordinary missing data.

Profile construction uses one-hot-encoded responses to QB1, QB5, QB6 and QB8. The reviewed supervised model removes 23 profile-construction variables, direct profile labels, identifiers and selected redundant variables. Histogram gradient boosting uses balanced sample weights and a stratified 75/25 split (19,803 training and 6,601 test observations; random state 42).

## Three tolerance profiles

| Profile | Respondents | Sample share |
| :--- | ---: | ---: |
| AI-positive conditional accepters | 13,711 | 51.93% |
| Control-resistant sceptics | 8,492 | 32.16% |
| Selective moderates | 4,201 | 15.91% |

Even the most acceptance-oriented group shows weaker support for high-control workplace applications. These profiles describe the unweighted analytical sample; they are not estimates of European population prevalence.

## Supervised model evaluation

| Metric | Largest-class baseline | Histogram gradient boosting |
| :--- | ---: | ---: |
| Accuracy | 0.519 | 0.638 |
| Balanced accuracy | 0.333 | 0.598 |
| **Macro F1** | 0.228 | **0.592** |
| Weighted F1 | 0.355 | 0.640 |

An initial model produced near-perfect scores because its predictors overlapped with the variables used to construct the target. The reviewed model excludes those variables. The results above refer to the reviewed model, not the circular initial experiment.

Permutation feature importance on the test partition (macro F1, five repeats) identifies governance expectations, digital confidence and country context among the most influential predictors. This measures predictive model reliance, not causal effects.

## Original notebook workflow

| Stage | Original notebook | Main purpose |
| :--- | :--- | :--- |
| 01 | `01_Business_Understanding_and_Variable_Selection.ipynb` | SPSS metadata, question mapping and feature selection |
| 02 | `02_Data_Understanding_Preparation_EDA.ipynb` | Routing, response coding, missingness and exploratory analysis |
| 03 | `03_Profiling_Modeling_XAI.ipynb` | GMM profiles, supervised learning, leakage review and explainability |

**Notebook access — upon request.** The three original Jupyter notebooks are preserved in full, including their code, methodology and saved outputs. For technical review or professional enquiries, please [contact me via LinkedIn](https://www.linkedin.com/in/joan-lillo-aguirre-a81b40184/). Access requests are considered subject to the applicable Eurobarometer/GESIS data-use conditions and any required authorisation. Until that authorisation is confirmed, the notebooks are not distributed. This public repository contains the research documentation and aggregate results, but no respondent-level datasets.

- [Data access and workflow notes](docs/data-and-reproduction.md)
- [Indicative Python dependencies](requirements.txt)

## Interpretation and limitations

Respondents distinguish supportive applications from functions involving managerial control. The findings are relevant to debates on human oversight, transparency, privacy and worker autonomy, not to the classification of individual workers for employment decisions.

The analysis uses one cross-sectional survey wave and unweighted, self-reported responses. Profile labels are derived from a GMM fitted on the full analytical sample before the supervised split. Accordingly, the held-out results evaluate prediction of derived labels rather than independent validation of the entire profiling pipeline. The study does not establish causal relationships or generalisation to later survey waves.

The figures and metrics are reported from the original saved research results. An independent end-to-end rerun has not been performed for this repository.

## Data source

European Commission (2025). *Eurobarometer 101.4 (2024)*, version 1.0.0, ZA8844. GESIS. [DOI: 10.4232/1.14471](https://doi.org/10.4232/1.14471).

Access the source data and survey documentation through the [GESIS study record](https://www.gesis.org/en/eurobarometer-data-service/data-and-documentation/standard-special-eb/study-overview/eurobarometer-1014-za8844-april-may-2024), subject to its applicable access and reuse terms.

---

**Author:** Joan Lillo Aguirre · [LinkedIn](https://www.linkedin.com/in/joan-lillo-aguirre-a81b40184/)
