# CV and LinkedIn drafts

**Runge Wang**

## Three CV bullets

- Designed grouped validation for repeated users and locked a second dataset's holdout before exploratory analysis.
- Diagnosed residual patterns and reconstructed a synthetic emissions formula, cutting Dataset A's linear CV MAE from 0.49 to 0.004 kg.
- Modelled explicit interactions across both datasets, cutting linear CV MAE by 99% and 50% versus about 9% for each random forest.

## LinkedIn project description

I built a reproducible Jupyter portfolio to study how feature structure affects prediction of synthetic personal carbon footprints. I used user-grouped validation for repeated daily records and locked a separate dataset's holdout before exploratory analysis. Residual diagnostics motivated explicit transport and energy interactions that nearly reconstructed the first dataset's synthetic formula. In the second dataset, confirmatory and exploratory interactions reduced linear regression's cross-validation MAE from 177 to 88.6. The locked model achieved a holdout MAE of 88.8 and R² of 0.986. I compared additive and structured features across linear regression and random forests and standardised errors against a Dummy baseline. The project documents preprocessing, reproducibility and holdout limitations throughout. Its results describe synthetic data.

## LinkedIn post draft

I started my carbon footprint portfolio with a simple question: when does a clearer model specification help more than a more flexible algorithm?

On the first synthetic dataset, the residuals pointed to two missing pieces: distance behaves differently by travel mode, and the effect of electricity use depends on how much comes from renewable sources. Adding those terms brought the linear model's error close to the scale expected from rounding.

I tried the same workflow on a second dataset and locked the holdout before exploring it. The final model scored 88.6 MAE in cross-validation and 88.8 on the holdout. Explicit interactions also helped random forests by about 9% in both datasets, but their biggest impact was on linear regression.

The main takeaway for me was to pay attention to the structure of the inputs and set the evaluation rules early. The results apply to synthetic data and motivate a separate study with measured emissions.

[Project repository](https://github.com/rungewang7-blip/personal-carbon-footprint-prediction)
