# Data

The NASA files are not included in this repository.

1. Go to the NASA page: https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data
2. Download and unzip the data.
3. Copy these three files into this folder:

| File | Content |
|---|---|
| `train_FD001.txt` | 100 engines, 20,631 rows, each engine runs until failure |
| `test_FD001.txt` | 100 different engines, 13,096 rows, records stop before failure |
| `RUL_FD001.txt` | True RUL of each test engine at its last recorded cycle |

These two files are already here, because every model uses them:

| File | Content |
|---|---|
| `folds.csv` | Which of the 5 validation folds each training engine belongs to |
| `cutoffs.csv` | The one cycle at which each training engine is predicted in validation |

**Source:** A. Saxena, K. Goebel, D. Simon, and N. Eklund, "Damage Propagation Modeling for Aircraft Engine Run-to-Failure Simulation," PHM08, 2008.
