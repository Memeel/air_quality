# Module 2 — Advanced Cleaning

### Question
Why does dropping high-missing columns have to happen before the per-city fill, not after? What would `columns_above_missing_threshold` report if you ran it on already-filled data instead? And why threshold 0.7 specifically — what would change with a lower threshold, like 0.5?

### Answer
Dropping high-missing columns has to happen before the per-city fill, not after, because in some cases, a column is entirely empty for a specific city so it is impossible to fill the column with the city's values (since they don't exist). 

If we ran `columns_above_missing_threshold` on already-filled data, it would keep all columns since the percentage of missing value would artificially drop to 0%. The model would then be trained on a "fake" dataset heavily padded with extrapolated data.

The 0.7 threshold is chosen to strike a balance. Changing it to a stricter 0.5 would delete a lot more columns, losing features that are still useful.

