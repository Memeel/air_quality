# Module 1 — Rigorous Correlation Analysis

### Question
Compare `correlation_table` to what you found in the Session 2 discovery notebook, which only used Kampala and Nairobi. Did any variable’s apparent importance change now that Lagos and Bujumbura are included? Does the most correlated variable have a large enough `n` for you to trust it? What would you investigate next?

### Answer
The correlation between `carbonmonoxide_co_column_number_density` and `nitrogendioxide_no2_column_number_density` passed from `0.24` to `0.62` highlighting how adding Lagos and Bujumbura changes the uderlying patterns of the data. 

With an $n$ of 2,657, the sample size is mathematically large enough to trust that the correlation is statistically significant and not just random noise. However, because this only represents 32.9% of the total data, there is a risk of bias. The next step here is therefore to investigate the missing data mechanism to understand why we are only using 33% of the observations.