# How Has the NBA Game Changed? 1980–2024

**Data Balls · Basketball Group 2**

An interactive dashboard about how NBA play changed across eras: the rise of the three-point shot, scoring volume vs efficiency, how the positions changed, and which styles win.

## Live dashboard

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/Owenwalton44/cwd-final_project/main?urlpath=voila%2Frender%2FDataBalls.ipynb)

https://mybinder.org/v2/gh/Owenwalton44/cwd-final_project/main?urlpath=voila%2Frender%2FDataBalls.ipynb

The first launch builds the environment and can take several minutes. Later launches are faster.

## Files

| File | What it is |
|---|---|
| `DataBalls.ipynb` | The dashboard notebook, shown with Voilà |
| `Infographic Data Balls.pdf` | Our one-page infographic with the key insights |
| `Team Totals.csv`, `Team Summaries.csv`, `Player Totals.csv`, `Player Shooting.csv` | Data from [NBA Stats (1947–present)](https://www.kaggle.com/datasets/sumitrodatta/nba-aba-baa-stats) on Kaggle (Basketball-Reference) |
| `requirements.txt`, `runtime.txt` | The Python version and packages Binder installs |

## Run it on your own computer

```bash
pip install -r requirements.txt
voila DataBalls.ipynb
```
