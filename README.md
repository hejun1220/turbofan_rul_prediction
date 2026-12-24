# Predicting Turbofan Engine Remaining Useful Life

**Do sensor measurements predict engine failure better than engine age alone?**
Yes. With the same linear model, adding 15 sensors reduced the error on 100 unseen engines by 23.6%. The best model, Gradient Boosting, had a test error of 18.11 cycles, compared with 32.05 for a simple age-based rule.

![Predicted vs actual RUL on the NASA test set](figures/pred_vs_actual_test.png)

*Each point is one test engine. Points above the red line are overestimates.*

## The problem

Remaining Useful Life (RUL) is the number of operating cycles an engine has left before it fails. If RUL is overestimated, maintenance may come too late. If it is underestimated, useful engine life is wasted.

The simplest estimate uses only age: average lifetime minus current cycle. But the training engines failed anywhere between 128 and 362 cycles, so age alone misses a lot.

![Sensor trends by age and by cycles before failure](figures/sensor_trends.png)

*Top: eight engines by age. Bottom: the same engines lined up at failure (0). The sensor patterns are more consistent when engines are lined up at failure.*

## Data

NASA C-MAPSS, subset FD001 (simulated data, one operating condition, one fault mode).

- 100 training engines (20,631 rows) that run until failure
- 100 separate test engines that stop before failure
- 21 sensors. Six never change, so they were removed. The other 15 were kept.

## How the models were compared

- **Split by engine, not by row.** Rows from one engine are very similar. A random row split would let a model train and validate on the same engine.
- **One prediction per engine.** Each validation engine is cut at one random cycle, because the NASA test engines also stop before failure.
- **Same folds and cutoffs for every model.** They are saved as files, so differences come from the models and not from the split.
- **The test set was used once.** The models were chosen first, and the predictions were saved before the answers were opened.

## Results

Error is MAE in cycles. Lower is better.

| Model | Inputs | Validation MAE | Test MAE |
|---|---|---:|---:|
| Average-lifetime baseline | Age | 31.13 | 32.05 |
| OLS | Age | 33.44 | 33.46 |
| OLS | Age + sensors | 29.58 | 25.58 |
| Ridge | Age + sensors | 29.57 | not tested |
| Random Forest | Age + sensors | 25.80 | not tested |
| **Gradient Boosting** | Age + sensors | **25.21** | **18.11** |

Only the four models chosen in advance were run on the test set. Validation and test MAE should not be compared directly: validation includes engines with up to 334 cycles left, while the test set only goes up to 145.

**Where the errors happen (test set)**

| Model | Near failure (RUL 0–30) | RUL 31–80 | RUL 81+ |
|---|---:|---:|---:|
| Average-lifetime baseline | 26.68 | 24.07 | 37.39 |
| OLS, age | 47.06 | 29.92 | 28.56 |
| OLS, age + sensors | 23.36 | 28.01 | 25.71 |
| **Gradient Boosting** | **10.19** | **17.17** | **22.06** |

## What I learned

- **A simple baseline is worth including.** OLS with age only was worse than the average-lifetime rule. Near failure, it overestimated RUL by about 45 cycles on average.
- **Average error hides risk.** Gradient Boosting was the best model, but it still overestimated 20 of the 25 test engines near failure, by about 9 cycles on average across the group. That could delay maintenance.
- **Small gaps are not proof.** Gradient Boosting beat Random Forest by only 0.59 cycles in validation, so I do not claim it is clearly better.

## Limitations

- The data are simulated, with one operating condition and one fault mode.
- Each prediction uses only the current cycle, not the recent sensor history.
- Validation uses 100 engines and one cutoff per engine. No formal significance test was run.

This is a course project, not a tool for real maintenance decisions.

## Run it yourself

```bash
pip install -r requirements.txt
jupyter notebook FD001_RUL.ipynb
```

First put the three NASA files in `data/` (see [data/README.md](data/README.md)). The results above come from Google Colab with scikit-learn 1.6.1.

```
├── FD001_RUL.ipynb   full analysis, from raw data to final test
├── data/             folds, cutoffs, and download instructions
├── figures/          plots created by the notebook
├── outputs/          predictions and result tables
└── requirements.txt
```

## Team and my role

This was a four-person final project for a machine learning course at Purdue University (Fall 2026), with Jigar Bhatt, Jui-Yu (Grace) Chang, and Charmi Mehta.

I designed the validation setup, prepared the shared dataset and RUL labels, and built the baseline, OLS, and Ridge models. I also integrated the final test, error analysis, and permutation importance. Jigar worked on data preparation and exploratory analysis, Grace on Random Forest, and Charmi on Gradient Boosting. The notebook here is my own version, which runs all six models in one place.

AI tools (ChatGPT and Claude) were used for learning support, writing, and organizing this repository.

## Reference

A. Saxena, K. Goebel, D. Simon, and N. Eklund, "Damage Propagation Modeling for Aircraft Engine Run-to-Failure Simulation," PHM08, 2008. Data: [NASA Open Data Portal](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data).
