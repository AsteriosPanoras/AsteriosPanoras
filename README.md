# Asterios Panoras

MSc student in Data & Web Science, Aristotle University of Thessaloniki. I work on machine learning for time series and tabular data, and I check that results hold before I report them.

[Kaggle](https://www.kaggle.com/asteriospanoras) · [LinkedIn](https://www.linkedin.com/in/asterios-panoras-b67187391) · [Google Scholar](https://scholar.google.com/citations?user=EhYgoC4AAAAJ) · [Paper](https://openreview.net/forum?id=H3QYNyhOq5)

## Highlights

- **Kaggle:** Notebooks Master (11 silver, 4 bronze medals) and Datasets Expert, competition bronze medal in Enveda CASMI 2026 (456th of 7,275 teams)
- **Research:** first author of [Re-select or Learn? A Supervisory Layer for Rule-Based HVAC Control](https://openreview.net/forum?id=H3QYNyhOq5), NeurIPS 2026 workshop (Smart Buildings Challenge), with Apostolos Tsiakalos ([code and data](https://github.com/AsteriosPanoras/supervisory-layer-hvac))
- **Open source:** merged in GIFT-Eval (Salesforce) and QuestDB, approved in XGBoost and Feast, under review in pandas, SciPy, LightGBM, Hugging Face tokenizers and more

## Open source

**Merged**
- [GIFT-Eval (Salesforce) #313](https://github.com/SalesforceAIResearch/gift-eval/pull/313): Seasonal Naive fallback in the naive baseline
- [QuestDB #5274](https://github.com/questdb/questdb/pull/5274): `INTEGER` alias for `INT` in SQL

**Approved, waiting to be merged**
- [XGBoost #12958](https://github.com/dmlc/xgboost/pull/12958): use the prediction cache when there is a base margin
- [Feast #7525](https://github.com/feast-dev/feast/pull/7525): correct rows for concurrent SQLite online reads
- [Feast #7526](https://github.com/feast-dev/feast/pull/7526): keep the offline file intact during concurrent pushes

**Under review: machine learning and data**
- [pandas #73140](https://github.com/pandas-dev/pandas/pull/73140): precision loss in `GroupBy.diff` for large 64-bit integers ([bug confirmed by a maintainer](https://github.com/pandas-dev/pandas/issues/73125))
- [SciPy #27250](https://github.com/scipy/scipy/pull/27250): integer overflow in `signal.wiener`
- [LightGBM #7595](https://github.com/lightgbm-org/LightGBM/pull/7595): out-of-bag predictions for random forest mode
- [LightGBM #7619](https://github.com/lightgbm-org/LightGBM/pull/7619): keep the output of leaves without new data in `refit`
- [tokenizers #2929](https://github.com/huggingface/tokenizers/pull/2929): free the encode buffers after a long text
- [scikit-bio #2829](https://github.com/scikit-bio/scikit-bio/pull/2829): Chao's abundance-based Jaccard and Sørensen distances

**Under review: forecasting**
- [MAPIE #1046](https://github.com/scikit-learn-contrib/MAPIE/pull/1046): SPCI prediction intervals for time series
- [statsforecast #1383](https://github.com/Nixtla/statsforecast/pull/1383): ETS variance computation fix
- [epftoolbox #40](https://github.com/jeslago/epftoolbox/pull/40): crash with NumPy 2

**Under review: infrastructure, drones and tracking**
- [Opik #10848](https://github.com/comet-ml/opik/pull/10848): retry requests when the connection is reset
- [kubernetes-mixin #1382](https://github.com/kubernetes-sigs/kubernetes-mixin/pull/1382): cheaper API server availability rules
- [PX4 Flight Review #361](https://github.com/PX4/flight_review/pull/361): show when the GPS receiver reports jamming or spoofing
- [PX4 pyulog #141](https://github.com/PX4/pyulog/pull/141): quoted, UTF-8 strings in `ulog2csv`
- [Stone Soup #1431](https://github.com/dstl/Stone-Soup/pull/1431): OpenSky readers when there are no aircraft

**Bug reports fixed by the maintainers**
- [MLflow #29592](https://github.com/mlflow/mlflow/issues/29592): HTTP 500 from `runs/search` under concurrent requests
- [MLflow #29552](https://github.com/mlflow/mlflow/issues/29552): server out of memory at startup in the Helm chart example

## Competition results (Kaggle)

| Result | Competition | Task |
|---|---|---|
| Bronze medal, 456th of 7,275 teams | Enveda CASMI 2026 | Identifying molecules from mass spectra |
| 24th of 1,070 teams | Soil Grain Size Distributions | Computer vision on soil photographs |
| 134th of 3,768 teams (top 4%) | Playground S6E11: Credit Card Fraud | Fraud detection with a stacked ensemble and nested cross-validation |
| 395th of 3,543 teams (top 12%) | ARC Prize 2026, ARC-AGI-2 | AI reasoning on abstract puzzles |

Notebooks rank 138 of 56,271 and datasets rank 130 of 12,870, as of December 2026. More in my [Kaggle portfolio](https://github.com/AsteriosPanoras/kaggle-portfolio).

## Selected notebooks and datasets

- [Breast cancer progression](https://www.kaggle.com/code/asteriospanoras/breast-cancer-progression-visual-guide-and-eda): visual guide and exploratory analysis
- [Which LLMs look alike?](https://www.kaggle.com/code/asteriospanoras/0-728-which-llms-look-alike-error-map-and-ideas): error analysis of an LLM identification task
- [Kaggle notebook style kit](https://www.kaggle.com/datasets/asteriospanoras/kaggle-notebook-style-kit): themes and templates

## Education

- **MSc in Data and Web Science**, Aristotle University of Thessaloniki (2026–2027)
- **BSc in Informatics (Computer Science)**, Aristotle University of Thessaloniki, 8.22/10 (2022–2026)
  - Thesis: [Forecasting energy and weather parameters using big data methods](https://ikee.lib.auth.gr/record/376832) (in Greek), supervised by Apostolos Tsiakalos

**Tools:** Python · pandas · SciPy · LightGBM · XGBoost · Java · SQL
