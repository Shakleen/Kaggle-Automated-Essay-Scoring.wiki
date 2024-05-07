tldr; Super effective

## Setup
* Defining positive and negative samples
    * Positive samples (Abundant): 2, 3, 4
    * Negative samples (Scarce): 1, 5, 6
* For each fold, 
    1. Split the entire training dataset into training and valid folds. Where training fold cosists of k-1 folds and valid fold consists of 1 fold.
    1. Split the training fold into positive and negative parts following the definition given above.
    1. Next, split the negative part into **config.negative_sample_partitions** number of partitions.
    1. Combine each partition with the entire positive partition to create sampled training fold.

Code for this portion is given below: [Full code can be found in this notebook](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/blob/main/notebooks/prepare_data.ipynb)

```python
def get_sampled_train_df(train_df):
    positive_samples = train_df.loc[train_df.score.isin([0, 4, 5])].dropna()
    negative_samples = train_df.loc[train_df.score.isin([1, 2, 3])].dropna()

    for i, sampled_negative in enumerate(
        np.array_split(negative_samples, config.negative_sample_partitions)
    ):
        train_sampled_df = pd.concat([positive_samples, sampled_negative])
        yield i, train_sampled_df.sample(frac=1, random_state=config.random_seed)
```

## Results

### QWK Scores
![W B Chart 5_7_2024, 9_40_17 AM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/64135fd6-9326-4d3b-a048-92c112888efd)

Negative sampling increased CV score by almost 0.01 compared to both base and xsmall deberta models.
* Negative sampled xsmall: 0.7579
* base: 0.7506
* xsmall: 0.7501

### Confusion Matrix
![W B Chart 5_7_2024, 9_40_39 AM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/3bd7040b-a6ca-4bee-a521-7add263f46b6)

The model overall performs
1. Worse in scores 2 and 4.
1. Better in score 1, 3, and 5.

### F1 Score
![W B Chart 5_7_2024, 9_40_51 AM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/21dd453f-2b24-4bcf-b67b-4d41c0c8ff21)

### Recall
![W B Chart 5_7_2024, 9_41_12 AM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/8b8bbadb-fd9a-49a4-aa32-d41d71e1aa72)

### Precision
![W B Chart 5_7_2024, 9_41_01 AM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/480649f8-79c9-4e8b-9131-b43c415eeb8d)