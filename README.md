# Up to date with data

Daily learning log and notebooks on the path to **data science / AI engineering**.
Foundations come from *Learning From Data* [1]; each week adds an optimization or AI-engineering topic.
All notebooks use synthetic data and are solved, so they run top to bottom (Colab or local).

## How it works
- One **notebook per weekday** in `notebooks/WW_module/DD_topic.ipynb`: business question, from-scratch build, quantified impact, limits, references.
- Notebooks are drafted ahead of time, reviewed, then published. Publishing has run behind the original calendar: Days 3–20 went up together on 2 Dec 2026, and the remaining schedule was re-timed that day (below). Each log entry says when a notebook was planned and when it was actually published.
- One short **log** entry in `log/YYYY-MM-DD.md`.

## Rhythm
Book chapters, a toolkit topic (optimization, NLP, transformers, RAG, evaluation) and a small business simulation that ends in a number (cost saved, revenue protected). Weeks 1–4 followed Mon–Wed book, Thu toolkit, Fri apply; the remaining schedule mixes them as listed.

## Published (Days 1–20)

| Day | Planned | Type | Notebook |
|-----|---------|------|----------|
| 1 | Mon 2 Nov | Book | [Ch1: The learning problem and the perceptron](notebooks/w01_ch1_learning_problem/d01_perceptron.ipynb) |
| 2 | Tue 3 Nov | Book | [Ch1: Is learning feasible? Hoeffding's inequality](notebooks/w01_ch1_learning_problem/d02_feasibility_hoeffding.ipynb) |
| 3 | Wed 4 Nov | Book | [Ch1: Error and noise](notebooks/w01_ch1_learning_problem/d03_error_and_noise.ipynb) |
| 4 | Thu 5 Nov | Toolkit | [pandas, exploratory data analysis and SQL basics](notebooks/w01_ch1_learning_problem/d04_pandas_eda_sql.ipynb) |
| 5 | Fri 6 Nov | Apply | [Retail churn flag: the cost of a wrong call](notebooks/w01_ch1_learning_problem/d05_apply_churn_cost_of_wrong_call.ipynb) |
| 6 | Mon 9 Nov | Book | [Ch2: Growth function and break point](notebooks/w02_ch2_vc_theory/d06_growth_function.ipynb) |
| 7 | Tue 10 Nov | Book | [Ch2: VC dimension](notebooks/w02_ch2_vc_theory/d07_vc_dimension.ipynb) |
| 8 | Wed 11 Nov | Book | [Ch2: The VC generalization bound](notebooks/w02_ch2_vc_theory/d08_vc_bound.ipynb) |
| 9 | Thu 12 Nov | Toolkit | [LP: formulating and solving a linear program](notebooks/w02_ch2_vc_theory/d09_lp_basics.ipynb) [4] |
| 10 | Fri 13 Nov | Apply | [Production planning with LP](notebooks/w02_ch2_vc_theory/d10_apply_production_planning_lp.ipynb) |
| 11 | Mon 16 Nov | Book | [Ch3: Linear regression](notebooks/w03_ch3_linear_models/d11_linear_regression.ipynb) |
| 12 | Tue 17 Nov | Book | [Ch3: Logistic regression and gradient descent](notebooks/w03_ch3_linear_models/d12_logistic_regression_gd.ipynb) |
| 13 | Wed 18 Nov | Book | [Ch3: Nonlinear transforms](notebooks/w03_ch3_linear_models/d13_nonlinear_transforms.ipynb) |
| 14 | Thu 19 Nov | Toolkit | [LP duality and sensitivity: shadow prices](notebooks/w03_ch3_linear_models/d14_lp_duality_sensitivity.ipynb) [4] |
| 15 | Fri 20 Nov | Apply | [Demand forecast with linear regression, and what its errors cost](notebooks/w03_ch3_linear_models/d15_apply_demand_forecast_cost.ipynb) |
| 16 | Mon 23 Nov | Book | [Ch4: Overfitting](notebooks/w04_ch4_overfitting/d16_overfitting.ipynb) |
| 17 | Tue 24 Nov | Book | [Ch4: Regularization](notebooks/w04_ch4_overfitting/d17_regularization.ipynb) |
| 18 | Wed 25 Nov | Book | [Ch4: Validation and cross-validation](notebooks/w04_ch4_overfitting/d18_validation_cv.ipynb) |
| 19 | Thu 26 Nov | Toolkit | [MILP: branch and bound, binary decisions](notebooks/w04_ch4_overfitting/d19_milp_basics.ipynb) [5] |
| 20 | Fri 27 Nov | Apply | [An overfit forecast: how validation saves money](notebooks/w04_ch4_overfitting/d20_apply_overfit_forecast_validation.ipynb) |

## Upcoming: re-timed on 2 Dec 2026 (Days 21–40, ending 31 Dec)
To fit December, the buffer day was dropped and two pairs of topics were merged (Occam's razor with sampling bias; model comparison with the bootstrap).

| Day | Date | Type | Topic |
|-----|------|------|-------|
| 21 | Thu 3 Dec | Book | Ch5: Occam's razor and sampling bias |
| 22 | Fri 4 Dec | Book | Ch5: Data snooping |
| 23 | Mon 7 Dec | Toolkit | NLP basics: tokenization, TF-IDF, embeddings [9] |
| 24 | Tue 8 Dec | Apply | Support-ticket triage with honest validation |
| 25 | Wed 9 Dec | Book | e-Ch: Similarity methods (k-NN, RBF) |
| 26 | Thu 10 Dec | Book | e-Ch: Neural networks |
| 27 | Fri 11 Dec | Book | e-Ch: Support vector machines |
| 28 | Mon 14 Dec | Toolkit | Transformers and attention [7] |
| 29 | Tue 15 Dec | Apply | **Predict then optimize**: churn scores feed a MILP retention budget |
| 30 | Wed 16 Dec | Book | e-Ch: Learning aides |
| 31 | Thu 17 Dec | Extra | Decision trees [3] |
| 32 | Fri 18 Dec | Extra | Ensembles: random forests and boosting [3], [11] |
| 33 | Mon 21 Dec | Toolkit | RAG: retrieval, chunking, evaluation [8] |
| 34 | Tue 22 Dec | Apply | Question answering over a synthetic knowledge base |
| 35 | Wed 23 Dec | Extra | Model comparison with uncertainty: book models vs trees, bootstrap intervals [12] |
| 36 | Thu 24 Dec | Toolkit | Evaluation metrics and cost-sensitive thresholds |
| – | Fri 25 Dec | Rest | Holiday |
| 37 | Mon 28 Dec | Capstone | Scope and synthetic data |
| 38 | Tue 29 Dec | Capstone | Build |
| 39 | Wed 30 Dec | Capstone | Impact and limits |
| 40 | Thu 31 Dec | Capstone | Polish and publish |

## References
1. Abu-Mostafa, Magdon-Ismail & Lin (2012). *Learning From Data*. AMLBook.
2. Hoeffding, W. (1963). Probability inequalities for sums of bounded random variables. *JASA*, 58(301), 13–30.
3. James, Witten, Hastie & Tibshirani (2021). *An Introduction to Statistical Learning* (2nd ed.). Springer.
4. Bertsimas, D. & Tsitsiklis, J. (1997). *Introduction to Linear Optimization*. Athena Scientific.
5. Wolsey, L. (1998). *Integer Programming*. Wiley.
6. Hastie, Tibshirani & Friedman (2009). *The Elements of Statistical Learning* (2nd ed.). Springer.
7. Vaswani et al. (2017). Attention is all you need. *NeurIPS*.
8. Lewis et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *NeurIPS*.
9. Jurafsky, D. & Martin, J. *Speech and Language Processing* (3rd ed. draft).
10. Rosenblatt, F. (1958). The perceptron. *Psychological Review*, 65(6), 386–408.
11. Breiman, L. (2001). Random forests. *Machine Learning*, 45(1), 5–32.
12. Efron, B. (1979). Bootstrap methods: another look at the jackknife. *Annals of Statistics*, 7(1), 1–26.
