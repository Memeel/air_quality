# Module 5 — Hyperparameter Tuning

### Question
Compare four numbers: the untuned `XGBRegressor`, the worst combination in the grid, the best combination, and Module 4’s `LinearRegression` on the same 8 columns. Was it worth introducing a more complex model here? What does the gap between the best and worst combination tell you about why tuning matters, independently of which model you picked?

### Answer
|         Model           | rmse_mean | mae_mean | r2_mean |
|:------------------------|:---------:|:--------:|:-------:|
| Best tuned XGBRegressor |   27.59   |  14.27   |   0.08  |
| LinearRegression        |   27.63   |  14.63   |   0.07  |
| Untuned XGBRegressor    |   31.11   |  16.81   |  -0.65  |
| Worse tuned XGBRegressor|   31.26   |  16.45   |  -0.68  |

Since the performance gain between the tuned XGBRegressor and the LinearRegression is very small (27.59 vs 27.63), it was not worth introducing a more complex model here. However, we can only know the performance gain after testing it.

The large gap between the best and worst combinations shows that tuning is essential. A powerful model can easily perform worse than a basic one if it has bad parameters. This highlights that hyperparameter tuning matters independently of the model choice, proving that a powerful model's success relies entirely on finding the right configuration rather than relying on default settings.