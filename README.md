# DSCI 552 Final Project

Shanglin Jiang

## Contents

- `notebook/Jiang_Shanglin_Final_Project.ipynb`: transfer-learning implementation.
- `data/seg_train/` and `data/seg_test/`: seven class folders in each split.
- `results/`: split records, training histories, predictions, and evaluation metrics after running.
- `requirements.txt`: dependencies for Python 3.10.

## Run

Set `DATA_DIR` to the folder containing `seg_train/` and `seg_test/` (default `../data`).
Install dependencies with `pip install -r requirements.txt`. Open the notebook with
`notebook/` as its working directory, restart the kernel, and run all cells.
Pretrained ImageNet weights are downloaded on the first run. Frozen features are
cached under `.feature_cache/`; one augmented view and the original image are used
per training image. The head trains for 20–100 epochs. ResNet101 replaces ResNet100
with the instructor's approval.

The supplied folders contain 16,034 training and 3,400 test images in seven classes.
Identical training files remain together during the validation split. The original
test set is preserved, with an additional score excluding its 28 exact matches to
the supplied training set.

## Results

All four models have been trained and the notebook includes saved outputs. Each
model ran for at least 20 epochs. `results/metrics.csv` contains macro precision,
recall, one-vs-rest AUC, and F1 for training, validation, and test data, plus the
additional test subset excluding exact overlaps. The error curves are saved in
`results/error_curves.png`. Best head weights and training normalization statistics
are saved in each model's results directory.
