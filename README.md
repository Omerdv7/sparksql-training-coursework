# Spark SQL on local Python: The Simpsons

**Answers page:** [notebooks/simpsons.ipynb](notebooks/simpsons.ipynb) contains the four assignment questions and my own question, each with its code and output.

**CSV loading:** all files are read with `option("escape", '"')`, so that quotes inside text fields (written as `""`) do not shift the columns of a row. Without it, 1,986 rows of the script lines file had a non-numeric `word_count`.

## Environment

| Component | Version |
|---|---|
| OS | Ubuntu 26.04.1 LTS on WSL2 (Windows) |
| Java | OpenJDK 21.0.13.1 |
| Python | 3.14.4 (virtual environment) |
| PySpark | 4.3.0, local mode |
| Interface | Jupyter Notebook |

Data: [The Simpsons Dataset](https://www.kaggle.com/prashant111/the-simpsons-dataset) from Kaggle, extracted to `~/pyspark/simpsons/`. The CSV files are not included in this repository.

## My question

**On average, how many lines does Homer speak per episode in each season?**

Season 10 has the highest average (69.78 lines per episode) and season 22 the lowest (36.32). The data includes script lines for seasons 1-26 only.
