# Module 7 — A Scikit-learn Transformer

### Question 1
Suppose `ColumnMeanImputer.fit` computed its means from outside `X` — a global variable, a file — instead of from `X` itself. Would `clone()` still protect you against leakage between folds? Why or why not?

### Answer
No, `clone()` would not protect against leakage between folds if fit computes its means from outside `X`. `clone()` only creates a fresh copy of the estimator using its constructor parameters and discards any previously learned attributes, so state from one fold does not carry over to the next. However, if `ColumnMeanImputer.fit` reads its means from a global variable or an external file instead of `X`, every cloned estimator will still access that same external source (which likely already incorporates information from the validation fold) leading to data leakage.

### Question 2
Module 2’s missingness threshold and Module 4’s `RFE` selection are each computed once on the whole dataset, before any fold split happens. Why does that make them exactly the same structural problem as the badly written `fit` above?

### Answer
It's the same structural problem as the `fit` above because the selected features act like a global state computed once before the split: we decide which columns to keep before deciding which city will be the test city. The held-out test city therefore has an impact on the model, even though we shouldn't have read its contents before the evaluation. The scores obtained are then more optimistic than reality since, in reality, a new city is never available when we prepare the model.

The `Pipeline` in this module solves this problem. Since we use `cross_val_score` on the `Pipeline`, `fit` as well as feature selection are performed inside each fold (using only the training cities) and do not depend on the held-out city.

### Question 3
Look at your own run’s results **per fold**, not just the mean — is every fold in the same range, or does one stand out? If one does, what is different about that fold’s training cities that could explain it?

### Answer
| Test Group (Fold) | XGBOOST (LR) | LinearRegression | Ridge | XGBOOST (Ridge) | LR (Ridge) |
|:------------------|:------------:|:----------------:|:-----:|:---------------:|:----------:|
| Kampala           |     16.42    |     8414.09      | 15.52 |      18.62      |   15.75    |
| Nairobi           |     27.18    |      25.82       | 26.04 |      26.29      |   25.89    |
| Lagos             |     57.61    |      56.70       | 57.18 |      57.88      |   56.94    |
| Bujumbura         |     29.17    |      24.13       | 23.74 |      26.23      |   24.20    |
| Mean              |     32.59    |     2130.18      | 30.62 |      32.26      |   30.70    |
| Standard Deviation|     15.23    |     3628.04      | 15.82 |      15.12      |   15.63    |

If we look at the run's results per fold, the folds are not all in the same range, and which fold stands out depends on the model used:
* For `XGBoost` (using `LinearRegression` inside `RFE`): The third fold (Lagos) stands out with an RMSE of 57.61. This difference can be explained by the fact that when Lagos is held out, the model is only trained on East African cities (Kampala, Nairobi, and Bujumbura are three cities in East Africa and are quite close to each other, contrary to Lagos, which is in West Africa). Due to this geographical and climatic difference, the model struggles to generalize to Lagos. Moreover, because the cleaner and `RFE` compute missingness only on those three East African cities, regional differences in cloud cover alter which satellite columns are dropped, potentially discarding features that would have been useful for Lagos.
* For `LinearRegression` (both in `RFE` and as the final model): The first fold (Kampala) explodes to an RMSE of 8414.09. Holding out Kampala removes nearly 70% of the dataset (5,596 out of 8,071 rows), leaving a much smaller training set where the cleaner and `RFE` end up picking features that are highly collinear. Without regularization, `LinearRegression` gives these duplicate features huge, opposing weights that cancel out on the training cities, but blow up when predicting on Kampala. 

By contrast, `XGBoost` relies on decision trees rather than linear combinations, so collinearity does not trigger this instability.

### Question 4
Try swapping the model for `Ridge`, both as `RFE`’s estimator and as the final model, and rerun: does anything change, and why might a regularized model behave differently here than a plain `LinearRegression`?

### Answer
Yes, swapping `LinearRegression` for `Ridge` changes the results:
* **Full `LinearRegression` vs. full `Ridge`:** Kampala's RMSE drops from `8414.09` to `15.52`
* **`LinearRegression` as the final model with `Ridge` inside `RFE`:** Already fixes the explosion on Kampala (RMSE drops from `8414.09` to `15.75`)
* **`XGBoost` with `Ridge` inside `RFE`:** Slightly improves the mean RMSE and lowers the standard deviation, though the difference is very small

A regularized model behaves differently here because the satellite features suffer from strong multicollinearity (many columns carry redundant information). As seen before, `LinearRegression` has no constraint on the size of its weights, so it assigns huge, opposing coefficients to correlated features. Because `RFE` eliminates features with the smallest weights, those weights directly control which features get selected. This distorts `RFE`'s feature ranking (causing it to pick a collinear subset on the Kampala fold) and makes predictions blow up on an unseen city. In contrast, `Ridge` adds a penalty that shrinks the coefficients and prevents extreme weights. As a result, `RFE` ranks features more reliably and selects a cleaner, less redundant subset, so much so that even an unregularized `LinearRegression` trained on those selected features generalizes cleanly.