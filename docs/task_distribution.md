# Task Distribution

## Phase 1 (Deadline: Oct 22, 2026)

| Member | Responsibility | Deliverable | Internal Deadline |
|--------|----------------|-------------|-------------------|
| Manar Alrazin | Problem statement, README, repo setup, dataset justification, notebook intro, merging notebooks & final review | README.md, repo, dataset_info.txt, notebook sections 1-2, final QA | Oct 8 (setup), Oct 19-21 (review) |
| Noura Alaqeel | Data inspection, statistics, missing values handling, key insights | Notebook: Initial Data Inspection, Key Insights & Challenges | Oct 8 |
| Rana Albarrak | EDA visualizations + interpretation | Notebook: Exploratory Data Analysis | Oct 12 |
| Tojan Alnajjar | Encoding, scaling, outliers, feature engineering, train/test split, imbalance handling | Notebook: Preprocessing Pipeline, preprocessed_data.csv | Oct 12 |
| Munirah Alghayth | Model 1: rationale, training, tuning, feature importance, error analysis | Phase1_Supervised_Learning.ipynb (Model 1 sections) | Oct 15 |
| Ghala Alsanie | Model 2: rationale, training, tuning, error analysis | Phase1_Supervised_Learning.ipynb (Model 2 sections) | Oct 15 |
| Fatimah Omran | Evaluation, comparison, conclusion, next steps for Phase 2 | Metrics, ROC curves, confusion matrices, comparison & conclusion | Oct 18 |


## Shared rules
- Same train/test split, `random_state=42`, and stratified 5-fold CV for both models.
- Drop `enrollee_id`; split before scaling, encoding, or resampling.
- Report precision, recall, F1, confusion matrix and ROC-AUC (not accuracy alone).
- Model owners save predictions or fitted models for the comparison.

## Phase 2 (Deadline: Dec 3, 2026)

| Member | Responsibility | Deliverable | Internal Deadline |
|--------|----------------|-------------|-------------------|
| Tojan Alnajjar | Dashboard lead (Part C), README update with the UI link, Phase 2 repo setup, Integration Strategy section, final review | Dashboard app, README.md, Unsupervised notebook Section 6 | Nov 26 (dashboard), Dec 1 (review) |
| Manar Alrazin | Data preparation (target removal, scaling), K-Means, optimal number of clusters | Phase2_Unsupervised_Learning.ipynb (Sections 1.1, 2, 3.1), Dataset/clustered_data.csv | Nov 10 |
| Munirah Alghayth | Second clustering algorithm, justification, evaluation metrics, comparison | Phase2_Unsupervised_Learning.ipynb (Sections 1.2, 3.2, 4) | Nov 14 |
| Noura Alaqeel | Cluster visualizations, cluster profiles, Challenges & Limitations, dashboard cluster charts | Phase2_Unsupervised_Learning.ipynb (Sections 4, 5, 7), cluster_profiles.txt | Nov 19 (charts: Nov 26) |
| Fatimah Omran | GenAI model selection and setup, API integration with safe key handling, implementation code, testing framework | Phase2_Generative_AI.ipynb (Sections 1, 3, 4), api_config_template.py | Nov 10 |
| Rana Albarrak | Design and documentation of the two prompt templates | Phase2_Generative_AI.ipynb (Section 2), prompts/, prompt_design_rationale.md, markdown file in Generative_AI/docs/ | Nov 14 |
| Ghala Alsanie | Testing, qualitative and quantitative analysis, best template selection, integration plan, ethics, dashboard GenAI panel. Also saves the final XGBoost model (threshold 0.32) in Supervised_Learning/models/ | Phase2_Generative_AI.ipynb (Sections 5-8), example_outputs/, XGBoost model file | Model: Nov 8, Analysis: Nov 19 (panel: Nov 26) |

## Individual Reflections
_Each member adds a short reflection on what they learned and the challenges faced._

### Manar Alrazin
My part was the problem statement, the README, the repository setup, the dataset justification, and the final review.
The most important thing I learned is to read the project description carefully and write only what it asks for. My first draft of the introduction had extra sections (users, objectives, scope) that the description does not require, so I shortened it to a clear introduction and a concise problem statement.
I also learned why the team rules matter: dropping the ID column and splitting the data before scaling or encoding prevents data leakage, so I made sure every member knew them before starting.
Working with Git as a team was new to me: uploading folders through the website did not keep them, so I had to fix the structure by hand. Later I had to merge the notebooks from different members into the two required ones, and clean the commit history after everyone finished.
The hardest part was coordinating the order of work. Preprocessing depends on the cleaning, and the models depend on the preprocessing, so one late part delays the others.

**Phase 2**
My part was data preparation and the first clustering algorithm (K-Means), including the choice of the number of clusters.
The most important thing I learned is to remove the target before clustering, and to check the scale of the features, because K-Means uses distances. Our numeric columns were already standardized, so I did not scale the 0/1 columns again. If I did, the rare categories would get a very large weight.
I also learned that the metrics do not always give a clear answer. The Silhouette score was low for every k (about 0.14) and there was no sharp elbow. So I also checked the stability with different random seeds and the Davies-Bouldin index, and I chose k = 5. I wrote the low Silhouette in the notebook instead of hiding it.
The hardest part was choosing k when the metrics did not agree. My part also came first, so my teammates needed the cluster labels before they could start.

### Noura Alaqeel
My part was data inspection, statistics, missing values handling and key insights.
The most important thing I learned is that missing values are not always just "empty" data. In our dataset, candidates who did not report their company were about twice as likely to look for a new job (38.8% vs 18.4%), so instead of deleting these rows or filling them with the most common value, I kept them as an "Unknown" category.
I also learned what data leakage means and why we should not use mean or mode imputation before the train/test split.
It was also my first time working with notebooks in VS Code, so setting up the environment took me some time.
The hardest part for me was deciding how to handle each column with missing values: when to fill it with "Unknown", when to use "No Major" and when to drop the rows.

**Phase 2**
My part was the cluster visualizations, the cluster profiles and the Challenges & Limitations section.
The most important thing I learned is that the clusters only become useful when we describe them: the same five groups had job-change rates from 14.3% to 50.4%, even though the target was never used to build them.
I also learned to be careful with names: a name like "not yet employed" is our reading of the averages, so I checked every name against the data and wrote down where it does not fit everyone.
The hardest part was explaining weak results honestly, because the Silhouette was only 0.138 and the clusters overlap, so I wrote this as a limitation instead of hiding it.
I used Claude Code (an AI assistant) to help write the plotting and profile code and to draft the markdown text, and I reviewed the charts, checked the numbers against the notebook outputs, and made sure the cluster labels did not change.

### Rana Albarrak
Working on the EDA helped me understand the data better and see how each plot can give useful information for the model. One interesting finding was that missing values can actually be useful. For example, candidates with missing company information had a higher job-change rate. The main challenge was working in a shared notebook. I had to make sure I did not repeat Noura’s plots or change my teammates’ work. I used an AI assistant to help with the plotting code. Then I reviewed the results and wrote the interpretations based on my understanding.

**Phase 2**
While designing the prompt templates, I realized how small changes in wording can make a big difference in the model's responses. I learned that each template should be designed based on the reader's needs. That is why I created one short template for quick decisions and another more detailed template that uses segment information to provide personalized advice. During testing, I noticed that the model does not always follow the required format. For example, it missed the labels in two of the Template 1 responses. My main challenge was that my work depended on other team members. I had to make sure the placeholders matched the code and wait for the testing results to complete the documentation. I also used an AI assistant to help me draft the documentation, but I reviewed the content myself and made the design decisions together with my team.

### Tojan Alnajjar
My part was preprocessing: encoding, scaling, outliers, feature engineering, the train/test split, and the class-imbalance decision.

The most important thing I learned is that the order of the steps matters. I split the data first and fitted the imputer, encoder and scaler on the training set only, so no information from the test set leaked into the models. I also learned that a missing value can carry information: candidates with no company information looked for a new job about 42% of the time versus 18% for the others, so I turned this into a feature (company_info_missing) instead of just filling it.

Another thing I learned is why SMOTE should not be applied to the saved training file: synthetic rows would end up inside the cross-validation folds and inflate the scores. So I left the files without resampling and recommended class weights instead.

The hardest part was handling “Unknown” in the ordinal columns (company_size and education_level), because Unknown has no place on an ordered scale. I solved it with a median fill from the training set plus separate flag columns. I also had to coordinate with my teammates so Munira, Ghala and Fatimah could use the same train and test files.

I used an AI assistant to help write and explain the preprocessing code. I then ran it, checked the outputs, and wrote this reflection based on my own understanding of the steps.

**Phase 2**
My part was the executive dashboard, the Integration Strategy section, the README update and the final review.
The most important thing I learned is that a dashboard depends on everyone's files being consistent: the same features, the same threshold, the same segment names and the selected prompt template. In the final check the dashboard was still using the draft prompt instead of the selected one, and it had to be fixed.
I also learned that adding the cluster as a model feature gave almost no gain (ROC-AUC 0.7865 to 0.7869), so the clusters are more useful for explaining predictions than for improving them.
The hardest part was building the dashboard while some files were not ready yet.
I used an AI assistant to write most of the dashboard code and to draft the Integration Strategy section.

### Munira Algayth
I built the Logistic Regression model, covering its rationale, tuning, evaluation, feature importance, and error analysis. My main takeaway was learning to handle class imbalance properly — using balanced class weights and judging the model on precision, recall, F1, and ROC-AUC instead of misleading accuracy. I also learned to interpret the model by turning coefficients into odds ratios to explain what actually drives job change. A useful challenge was understanding why tuning barely changed my linear model while it improved XGBoost, which taught me that simple, well-conditioned models have little to gain from tuning — and to present that result honestly rather than overstate it.

**Phase 2**
My part was the second clustering algorithm (Hierarchical clustering with the Ward method) and the evaluation that compares it with K-Means.
I learned that a dendrogram helps to choose the number of clusters, and that I should cut the tree at k = 5 so the two algorithms can be compared fairly. I also learned that two algorithms can find very different groups from the same data: the Adjusted Rand Index between K-Means and Hierarchical was only about 0.38.
K-Means was better on the internal metrics (Silhouette 0.138 vs 0.109, Davies-Bouldin 1.97 vs 2.24), but the hierarchical clusters showed clear risk levels, from about 9% to 51% job-change rate. So the best algorithm depends on what we need.
The hardest part was choosing the number of clusters, because there was no sharp elbow and the Silhouette stayed low, so I had to decide using several metrics together.

### Ghala Alsanie
I built and tuned the XGBoost Classifier, handling its setup, hyperparameter optimization, evaluation, and visualizations. My main takeaway was seeing how tree-based ensemble models strongly benefit from hyperparameter tuning using GridSearchCV to tune depth and learning rate directly boosted our ROC-AUC to 0.82 and increased Recall to 56.80%. I also learned how to extract and interpret feature importance from gradient boosting to identify the key factors driving employee attrition. Overcoming setup warnings and fine-tuning parameters taught me how non-linear models capture complex relationships that simpler models miss, providing actionable insights for HR retention strategies.

**Phase 2**

In Phase 2, my primary responsibility was testing and evaluating the prompt templates (`T1_decision_card` and `T2_segment_advisor`) via the Groq API and completing the quantitative, qualitative, integration, and ethical analyses in Sections 5–8 of the notebook. Building this evaluation directly on top of the Phase 1 XGBoost model (with the `0.32` decision threshold) helped me see how supervised predictive outputs and unsupervised K-Means segments come together to support practical HR decision-making rather than remaining raw statistical numbers.

One key takeaway from running the live tests was realizing that prompt clarity and structural consistency matter just as much as predictive accuracy—for instance, observing how `T2_segment_advisor` consistently maintained its labeled sections and grounded its recommendations in both individual feature drivers and peer-segment baselines without hallucinating unsupported claims. Managing API dependencies, keeping credentials secure via `.env`, and aligning my evaluation findings with my teammates' prompt design and testing framework also strengthened my practical workflow in collaborative ML and GenAI integration.

### Fatimah Omran
My part was model evaluation, comparison, conclusion and next steps for Phase 2.
The most important thing I learned is that accuracy is not enough when the data is imbalanced. XGBoost had higher accuracy, but it missed many of the people who were actually looking for a new job, so recall, F1 and ROC-AUC were more useful for comparing the models.
I also learned that the decision threshold can change the result a lot. At 0.5 the two models looked equal, but with a threshold chosen from the training data, XGBoost was clearly better.
The hardest part for me was understanding the tools and libraries I needed for the comparison. I spent time searching what each library does, like scikit-learn for the metrics and seaborn and matplotlib for the charts. I also had to learn how to show the confusion matrices and the ROC curves of both models side by side.
My part came after my teammates' parts, so I needed their models to be ready before I could finish the comparison. I was careful to only upload my own files so I would not affect their work.

**Phase 2**
My part was the Generative AI setup: choosing the model, connecting to the API and keeping the API key safe, writing the code that builds the briefing, and the testing framework.
We wanted a Llama model, but there was no Llama chat model on our Groq account, so we used `openai/gpt-oss-120b` on Groq. I learned to check what is really available before choosing a model.
I also learned that an API key must never be saved in the repository. We keep it in a `.env` file on our computers and in the Secrets of the dashboard, and the code does not crash if the key is missing: it shows a clear message instead.
The hardest part was finding a model that worked on our account, because the Llama names we tried were not available.
