# Module 3 — Robust Evaluation

### Question
Which city has the highest RMSE when held out? Does the mean RMSE across all four folds match either of Session 2’s two numbers? What does a large std across folds tell you about how much you should trust a performance number computed from a single train/test pair, the way Session 2 did?

### Answer
Lagos has the highest RMSE (52.0 vs 13.4, 25.2, and 19.7). The mean RMSE across all four folds (27.6) does not perfectly match either of Session 2's numbers, but it is closer to the `Train Kampala -> Test Nairobi` split (24.6) than the reverse direction. 

A large standard deviation across folds indicates high variance in model performance. The larger the std, the less reliable a single train/test pair becomes. Here, the std for RMSE is quite high (14.7), showing that model performance heavily depends on which specific city is held out. This confirms why evaluating on just one pair of cities (like in Session 2) is not enough to trust the model.