# SW485-Project-Group2 — Executive Decision-Support System for Data Scientist Job-Change Prediction

**Course:** SWE485 – Selected Topics in Software Engineering, King Saud University (1st semester 1448)
**Instructor:** Hailah Almazrua

## 1. Team Members

| # | Name | Student ID | Phase 1 Role |
|---|------|-----------|--------------|
| 1 | Manar Alrazin | 444200065 | Problem statement, README, repo setup, dataset justification & final review |
| 2 | Noura Alaqeel | 444200615 | Data inspection, statistics, missing values handling & key insights |
| 3 | Tojan Alnajjar | 444200074 | Encoding, scaling, outliers & feature engineering |
| 4 | Rana Albarrak | 444200623 | EDA visualizations + interpretation |
| 5 | Munirah Alghayth | 444202467 | Model 1: training, tuning, feature importance & error analysis |
| 6 | Ghala Alsanie | 443200871 | Model 2: training, tuning & error analysis |
| 7 | Fatimah Omran | 444200085 | Model evaluation, comparison & conclusion |

Detailed task distribution: [`docs/task_distribution.md`](docs/task_distribution.md)

## 2. Project Title and Motivation

**Title:** Predicting Data Scientist Job Change: An Executive Decision-Support System for HR Retention Planning

**Motivation.** Companies that invest in training data scientists need to know which candidates are likely to stay and which are likely to leave for a new job. Losing trained employees raises hiring and training costs and weakens workforce planning. This project develops an executive decision-support system that helps HR leaders predict whether a candidate is looking for a job change, based on their demographics, education, experience, and training history.

Early identification of at-risk candidates helps HR managers:
- reduce recruitment costs,
- improve training investment decisions, and
- design targeted retention strategies.

**Why this dataset?** It is a real-world, structured (tabular) HR dataset with 19,158 records and 13 predictive features (mixed categorical and numeric), a clear binary target, realistic missing values, and class imbalance. This gives us meaningful preprocessing challenges, suits supervised classification (Phase 1), and supports clustering of candidate profiles (Phase 2).

## 3. Problem Statement

HR leaders in organizations that train data scientists lack an early, data-driven signal of which candidates are at risk of leaving. This project builds a binary classifier that predicts whether a candidate is **looking for a job change (1)** or **not (0)**, and presents the result as decision support for HR executives: who to prioritize for retention, where to focus training budgets, and how to plan workforce capacity.

## 4. Dataset

| Item | Detail |
|------|--------|
| Source | [Kaggle – HR Analytics: Job Change of Data Scientists](https://www.kaggle.com/datasets/arashnic/hr-analytics-job-change-of-data-scientists) |
| File used | `aug_train.csv` (stored as `Dataset/raw_kaggle_data.csv`) |
| Size | 19,158 rows × 14 columns (incl. `enrollee_id` and `target`) |
| Type | Structured / tabular |
| Target | `target`: 0 = not looking for a job change, 1 = looking for a job change |
| Challenges | Missing values, class imbalance, high-cardinality `city`, ordinal-like text fields (`experience`, `last_new_job`, `company_size`) |
| License | CC0: Public Domain (see `Dataset/dataset_info.txt`) |

## 5. Repository Structure (After Phase 2)

```
SW485-Project-Group2/
├── README.md
├── requirements.txt
├── .gitignore                         # keeps .env (API keys) out of the repository
├── Phase1_Data_Exploration.ipynb
├── Phase1_Supervised_Learning.ipynb
├── Phase2_Unsupervised_Learning.ipynb
├── Dataset/                           # raw, cleaned, preprocessed and clustered data, dataset_info.txt
├── Supervised_Learning/
│   ├── models/                        # preprocessor, Logistic Regression, XGBoost
│   ├── evaluation_results/            # metrics and predictions
│   └── plots/                         # saved visualizations
├── Unsupervised_Learning/
│   ├── clustering_results/            # evaluation outputs and plots
│   └── cluster_profiles.txt
├── Generative_AI/
│   ├── Phase2_Generative_AI.ipynb
│   ├── briefing.py                    # builds the executive briefing
│   ├── api_config_template.py         # API setup (no keys)
│   ├── prompts/                       # saved prompt templates
│   ├── example_outputs/               # sample AI responses
│   ├── test_results/
│   └── docs/prompt_design_rationale.md
├── Dashboard/                         # Streamlit executive dashboard
└── docs/                              # task distribution and references
```

## 6. Project Roadmap

| Phase | Deadline | Components | Status |
|-------|----------|-----------|--------|
| 1 | Oct 22, 2026 | Problem understanding & data exploration; supervised learning | Done |
| 2 | Dec 3, 2026 | Unsupervised learning; structured prompt engineering & GenAI; interactive executive dashboard | done |

## 7. How to Run

```bash
git clone https://github.com/ManarAlrazin/SW485-Project-Group2.git
cd SW485-Project-Group2
pip install -r requirements.txt
jupyter notebook
```
Run in order: `Phase1_Data_Exploration.ipynb` → `Phase1_Supervised_Learning.ipynb` → `Phase2_Unsupervised_Learning.ipynb` → `Generative_AI/Phase2_Generative_AI.ipynb`. To start the dashboard see Section 9.

## 8. Use of Assistive Tools

We used AI assistants (such as Claude) as support tools during this project, mainly to improve our writing and to help with structure, code and debugging. We did not use them to create the work from scratch. All analysis decisions, results and interpretations were reviewed, edited and understood by the team members who submitted them.

## 9. Dashboard (Phase 2)

**Live link:** https://sw485-group2-hr-dashboard.streamlit.app/

An executive dashboard (Streamlit) that shows, for a candidate profile chosen by the user:

- **Prediction and confidence:** probability of looking for a job change, risk level, a decision threshold slider, and how reliable similar scores were on the test set.
- **Key drivers:** which features raise or lower the score for that candidate.
- **Segments:** the K-Means candidate segments (PCA view, size, job-change rate) and where the candidate falls.
- **Scenario analysis:** sliders to see how the risk changes when training hours, experience, city development index or time since the last job change change.
- **Executive KPIs:** observed job-change rate, highest-risk segment, ROC-AUC, recall and precision at the chosen threshold.
- **AI briefing:** on request, a Generative AI explanation written with the selected prompt template `T2_segment_advisor` (`Generative_AI/briefing.py`). Without an API key a rule-based template briefing is shown instead.

Run it locally from the repository root:

```bash
pip install -r requirements.txt
streamlit run Dashboard/app.py
```

The dashboard uses the Phase 1 preprocessor and models in `Supervised_Learning/models/`. XGBoost (decision threshold 0.32) is the default model, and Logistic Regression can be selected for comparison. Segment names follow `Unsupervised_Learning/cluster_profiles.txt`.

### API key for the AI briefing

The key is never committed.

- **Local:** create a `.env` file in the repository root with `GROQ_API_KEY=<your key>`.
- **Streamlit Community Cloud:** deploy `Dashboard/app.py` from this repository and add `GROQ_API_KEY = "<your key>"` in the app's **Secrets**.
