# Module 4 — Feature Selection

### Question
RFE’s 8 columns come close to matching (or beating) the RMSE you saw in Module 3 with the 8 hand-picked DEFAULT_COLUMNS — an algorithm rediscovered, on its own, roughly what a human chose by inspection. Why does SelectKBest do noticeably worse here despite also picking 8 columns? What does this tell you about when a univariate method is enough, and when it is not? Cite one concrete number from your own run showing why the all-features model should not be trusted.

### Answer

SelectKBest performs noticeably worse here because, even though it also picks 8 columns, the algorithm does not account for the correlation between features. It keeps redundant columns that provide the same information, thus wasting its budget on irrelevant features. A univariate method is therefore sufficient when all the variables are independent of each other, and insufficient when they are not. 

On the other hand, the all-features model should not be trusted, as demonstrated by the evaluation across the three methods:

* **All 66 features:** `rmse_mean = 3995.03`, `r2_mean = -306446.822`
* **SelectKBest (k=8):** `rmse_mean = 32.84`, `r2_mean = -1.187`
* **RFE (k=8):** `rmse_mean = 27.63`, `r2_mean = 0.068`

When keeping all 66 features, both the RMSE and the $R^2$ are catastrophically poor, showing that the model fails to generalize properly.