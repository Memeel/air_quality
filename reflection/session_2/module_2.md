# Module 2 — Build a First Pipeline

### Question 1
Run the pipeline again, but train on Nairobi and test on Kampala instead. Compare the two RMSE values. What does the difference tell you about how well a model generalizes from one city to another? Would you trust either direction enough to deploy it?

#### Answer

|    | RMSE | MAE | R2 |
|:---|:----:|:---:|:--:|
|Trained on Kampala, Tested on Nairobi| 24.59 | 10.03 | -0.02 |
|Trained on Nairobi, Tested on Kampala| 15.17 | 11.02 | -0.16 |

The difference in RMSE doesn't mean the model learned better. Kampala has a lower RMSE simply because it doesn't have Nairobi's extreme pollution spikes. Indeed, RMSE penalizes large errors, so evaluating on a city with lower variance naturally decreases the RMSE. This metric is extremely sensitive to large outliers.

Therefore, looking only at RMSE is a trap. The R² scores (-0.02 and -0.16) show the truth: neither model actually learned how to predict PM2.5 from satellite data. Neither model can be used in the real world.


### Question 2
Across Understand the Air Quality Problem and this activity, which CRISP-DM phases have you already gone through? Which phase does building and evaluating this baseline pipeline itself belong to?

#### Answer
Across the initial problem analysis and this activity, we have gone through the first five phases of the CRISP-DM methodology: Business Understanding (`reflection/session_2/module_1.md`), Data Understanding (`notebooks/session2/O1_discovery.ipynb`), Data Preparation (`notebooks/session2/O1_discovery.ipynb`), Modeling (`notebooks/session2/02_pipeline.ipynb`), and Evaluation (`notebooks/session2/02_pipeline.ipynb`). 

Specifically, building the baseline pipeline itself belongs to the Modeling phase, where the algorithm is trained on the data. Testing its performance with metrics and checking if it can generalize to a new city belongs to the Evaluation phase.