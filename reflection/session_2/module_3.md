# Module 3 — Transfer to Python

### Question
Give at least three concrete reasons why a notebook alone is not enough here — what does moving this pipeline to `src/air_quality/` actually solve that the notebook could not? What is a `dataclass`, and what does it save you from writing by hand for `PipelineConfig`? And what is the point of splitting responsibilities across `data.py`, `features.py` and `evaluation.py` instead of one long script?

#### Answer

By staying with a notebook, we increase the risk of hidden bugs, since variables stay in memory depending on the order in which we execute the cells. This is solved by moving the pipeline to `src/air_quality` because it forces us to use functions with explicit arguments and returns. At the same time, moving the pipeline allow us to automate our tests with `pytest`, which is impossible with a notebook. It also allows us to reuse our code by importing functions into different files, while a notebook forces us to copy-paste the code.

A `dataclass` is a Python decorator that saves us from writing the `__init__` constructor by hand.

The point of splitting responsibilities across `data.py`, `features.py` and `evaluation.py` instead of one long script is the separation of concerns. If a test fails in a specific file, we know exactly where the problem is. For example, if a test fails in `test_data.py` we immediately know that the problem comes from the data cleaning step. It is also easier to read and maintain: we can fix one file without taking the risk of breaking the other parts.