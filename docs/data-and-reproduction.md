# Data access and reproduction notes

## Data availability

Eurobarometer 101.4 (ZA8844), version 1.0.0, is archived by GESIS. Obtain the data and documentation independently through the [official study record](https://www.gesis.org/en/eurobarometer-data-service/data-and-documentation/standard-special-eb/study-overview/eurobarometer-1014-za8844-april-may-2024) or [persistent DOI](https://doi.org/10.4232/1.14471) and follow the applicable access and reuse conditions.

This repository does not redistribute the source dataset, individual survey responses, or intermediate respondent-level datasets. The original notebooks are preserved unchanged in a separate private archive. [Contact the author via LinkedIn](https://www.linkedin.com/in/joan-lillo-aguirre-a81b40184/) to request technical review access. Distribution remains subject to applicable Eurobarometer/GESIS conditions and any required authorisation; access will not be granted until that authorisation is confirmed.

## Original workflow and file dependencies

The notebooks expect relative paths in their working directory. This table records the original file names; it does not imply these files are included or that all can be obtained directly from GESIS.

| Stage | Inputs |
| :--- | :--- |
| 01 — Business understanding and variable selection | `ZA8844_v1-0-0.sav` |
| 02 — Preparation and EDA | `Eurobarometer_554_selected_dataset_v1.xlsx`, `Eurobarometer_554_selected_variable_map_v1.xlsx`, `ZA8844_dictionary.xlsx` |
| 03 — Profiling, modelling and XAI | `Eurobarometer_554_df2_cleaned.xlsx`, `Eurobarometer_554_df2_dictionary.xlsx` |

The SPSS file is the original survey input. Excel workbooks include project-specific selections, mappings and intermediate analytical data. Some export statements are commented out in the original notebooks; obtaining the raw survey alone does not recreate every intermediate workbook automatically.

## Environment

The three original notebook metadata records specify Python 3.12.3. See [requirements.txt](../requirements.txt) for libraries identified in imports, plus Jupyter and the Excel engine. Exact package versions are not available as a verified environment lock; installing current releases is not a guarantee of matching historical outputs.

For an isolated environment, if the original notebooks and required data are available through authorised channels:

```bash
python -m venv .venv
# Activate the environment for your operating system before installing.
python -m pip install -r requirements.txt
```

Run the stages in order only after obtaining the required inputs. A full rerun may be computationally expensive. The original workflow includes exploratory experiments as well as the reviewed final model.

## Reproducibility status

The original files have been compared byte-for-byte against the copies retrieved from Drive. No source code, outputs or metadata were altered. Recorded aggregate results have been cross-checked against the research report; an independent clean-environment execution has not been completed.

No licence is assigned to third-party data or materials by this repository.
