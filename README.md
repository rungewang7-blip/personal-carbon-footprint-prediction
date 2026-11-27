# Personal Carbon Footprint: Structure and Model Flexibility

[GitHub](https://github.com/rungewang7-blip) · [LinkedIn](https://www.linkedin.com/in/runge-wang-50153b441/) · [Project repository](https://github.com/rungewang7-blip/personal-carbon-footprint-prediction)

**Runge Wang**

A data science portfolio that compares interpretable regression and random forests on two synthetic personal carbon footprint datasets.

## Research questions

- **RQ1:** How accurately can lifestyle inputs predict recorded daily carbon footprint for users outside the training data?
- **RQ2:** Which inputs matter for prediction, and where does systematic error remain?
- **RQ3:** How much do explicit interactions and model flexibility improve accuracy?
- **RQ4:** Which findings carry over to a second dataset with different variables and validation?

## Data and methods

Dataset A has 1,400 daily records across 200 synthetic users. Dataset B has 10,000 synthetic profiles. The Notebook uses user-grouped CV for A and shuffled row-based CV for B. Both parts fit preprocessing inside the pipeline and record interaction decision rules before the corresponding tests. B's holdout was locked before EDA and opened once after model selection. Run All recomputes the locked assessment as a reproducibility check.

## Main results

| Dataset | Additive → structured linear CV MAE | Default forest CV MAE reduction from products | Final holdout MAE |
|---|---:|---:|---:|
| A | 0.487827 → 0.004045 kg | 8.90% | 0.004253 kg |
| B | 176.98 → 88.58 recorded units | 9.30% | 88.76 recorded units |

![Grouped chart of the two-by-two training CV results, normalised to each dataset's CV Dummy MAE](summary_2x2.png)

A's fitted interactions nearly recover its synthetic formula, with remaining errors consistent with rounding. The same approach also improves B, whose final CV and holdout MAE differ by 0.19 recorded units. Both sources are synthetic, so the results do not establish performance on measured personal emissions. B's exact CSV unit and period remain unverified. The authors' companion calculator reports monthly kg CO₂e.

## Files

| File | Purpose |
|---|---|
| [Carbon_Footprint_Final_Portfolio.ipynb](Carbon_Footprint_Final_Portfolio.ipynb) | Final analysis, figures, conclusions and references |
| [personal_carbon_footprint_behavior.csv](personal_carbon_footprint_behavior.csv) | Dataset A input |
| [carbon_emission.csv](carbon_emission.csv) | Dataset B input |
| [Carbon_Footprint_Presentation_v3.pptx](Carbon_Footprint_Presentation_v3.pptx) | Editable project presentation and speaker notes |
| [summary_2x2.png](summary_2x2.png) | Presentation and project summary chart |
| [rf_max_depth_cv.png](rf_max_depth_cv.png) | Dataset A forest depth curve |
| [requirements.txt](requirements.txt) | Pinned Python libraries |
| [CHANGELOG.md](CHANGELOG.md) | Dated Final revision notes |
| [PRESENTATION_NOTES.md](PRESENTATION_NOTES.md) | Chinese presentation and interview preparation |
| [LINKEDIN.md](LINKEDIN.md) | English CV and LinkedIn drafts |

## Run locally

Use Python 3.10.11. Place the two CSVs beside the Notebook and keep their original row order. From the project root:

```powershell
python -m pip install -r requirements.txt
python -m notebook
```

Open the Final Notebook, restart the kernel and choose **Run All**. This reproduces the complete analysis from the two CSV files, including scoring Dataset B's locked models on the original held-out rows. The Notebook checks MAE, RMSE and R² against the recorded assessment. The holdout does not inform model selection.

## Sources and AI use

- [Dataset A · Sonal Shinde on Kaggle](https://www.kaggle.com/datasets/sonalshinde123/personal-carbon-footprint-behavior-dataset)
- [Dataset B · Mesut Duman and collaborators on Kaggle](https://www.kaggle.com/datasets/dumanmesut/individual-carbon-footprint-calculation) and the [We-Bears release](https://huggingface.co/datasets/We-Bears/Individual-Carbon-Footprint-Calculation). The bundled CSV matches the released data byte for byte. The local filename is `carbon_emission.csv`. [Apache 2.0 license for Dataset B](licenses/We-Bears-Apache-2.0.txt).
- [CEA baseline database, Table S-1](https://cea.nic.in/wp-content/uploads/baseline/2020/07/user_guide_ver14.pdf)
- [scikit-learn paper](https://jmlr.org/papers/v12/pedregosa11a.html) and [permutation feature importance guide](https://scikit-learn.org/1.7/modules/permutation_importance.html)

The Notebook's References section gives the full bibliography. AI assistance contributed to the code, verification, interpretation and documentation, including this README and the presentation and LinkedIn materials. The Notebook appendix records its use by step.
