# Module 9 — Model Registry

### Question 1
Which model ended up as `champion` in your own run, `LinearRegression` or `Ridge`? Does that match what you found in Module 7’s own reflection question?

### Answer
`Ridge` ended up as the `champion` in my run (achieving a higher cross-validation score), which matches what I previously found in Module 7.

### Question 2
If the code that loads this model for predictions hardcoded `models:/air_quality_model/2` — a fixed version number — instead of `models:/air_quality_model@champion`, what would break the next time a better model is registered? What does the alias indirection buy you that a version number alone does not?

### Answer
If the version number is hardcoded (`models:/air_quality_model/2`), the code won't crash, so it will silently keep using the old "best model 2" instead of the new best model. To update it, we would have to go through our code and change the version number by hand every time a better model is registered. 

With the `@champion` alias, we don't need to touch the prediction code at all: we just move the alias to the new model in MLflow. It saves a lot of time and makes updating a model much simpler and less error-prone.