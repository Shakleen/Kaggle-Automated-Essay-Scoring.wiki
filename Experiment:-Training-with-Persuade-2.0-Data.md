tldr; Works but negative sampling in addition makes it worse.

## Outcome

Color mapping
1. Yellow: (Baseline) 
    * Training: Competition data only
    * Validation: Competition data only
1. Maroon: 
    * Training: Competition data + Persuade 2.0
    * Validation: Competition data only
1. Green:
    * Training: Competition data + Persuade 2.0 with individual negative sampling
    * Validation: Competition data only

### QWK Score

![QWK Score](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/8892bb8c-cffb-42ca-a0cc-77ad794b2c29)

Compared to baseline, Maroon performed extremely well, while Green performed extremely bad as evident from the QWK score.

### F1 Score

![F1 Score](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/4bd7e67c-e9c6-4138-bf91-b2e5499ea4be)

1. Maroon performs better in terms of all classes. Especially in terms of score 6 which has the least number of samples in the competition dataset.
1. Green however, performs the worst in all scores except for 5.

### Confusion Matrix

![Confusion Matrix](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/d42ef7ef-fc73-4d5f-946b-11bb840b72a2)

## Data Distribution

Specifics about training data preparation can be found in the Version History wiki. 

Score distribution grouped by folds
![5_fold_distribution](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/e48c5c98-4018-4a07-8167-935d0f53ebed)

Score distribution grouped by source
![score_distribution](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/a4f3afe3-f731-4b9b-9735-acf2589bfcae)

Topic distribution grouped by source
![topic_distribution](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/dcab259e-811a-4765-862c-e7c443543009)

