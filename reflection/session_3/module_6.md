# Module 6 — Experiment Tracking

### Question
Sort the Runs table by `rmse`. Which combination won — does it match what Module 5 already told you? Would you have found that as quickly by rereading Module 5’s printed `cv_results` table? At roughly how many runs does “just re-run and read the terminal” stop being practical for you?

### Answer
When we sort the Runs table by `rmse`, the winning combination is:
* `learning_rate = 0.05`
* `max_depth = 3`

This result matches what Module 5 already showed. Finding this by rereading Module 5's printed `cv_results` table would be harder because we would have to manually search through the text. While it is manageable with a very small number of runs, it quickly becomes inefficient as the number of experiments grows, where the MLflow Runs table makes sorting and filtering much faster.

In my opinion, “just re-run and read the terminal” stops being practical once we reach around 10 runs.