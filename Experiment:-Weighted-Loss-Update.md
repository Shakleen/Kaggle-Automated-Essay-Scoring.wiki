tldr; Tackling class imbalance with weighted loss updates

## Why

The competition dataset has a huge class imbalance issue. Scores 1 and 6 have very few samples while the others have large number of samples. As a result, most of the time, scores 1 and 6 aren't predicted at all. 

## Outcome

![W B Chart 5_4_2024, 10_06_56 PM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/432d9135-330b-4d82-8840-6e5ff646b56d)

### Overall

In this experiment, I train 3 models and evaluate the effects of weighted loss updates. 

1. **Baseline (Green) [CV 0.686, LB: 0.738]**: All scores having equal weights.
2. **Exp 1 (Blue) [CV 0.699, LB: ???]**: All scores have equal weight of 1 except for scores 1 and 6, which have 1.25 and 1.5 weights respectively.
3. **Exp 2 (Orange) [CV 0.72, LB: 0.756]**: I set weights in the following manner:
    * Scores 2 and 3 have equal weight of 0.25 as they are the most abundant.
    * Score 4 has a weight of 0.5.
    * Scores 1 and 5 have equal weight of 1 as they have the second lowest abundance.
    * Finally, score 6 has the highest weight of 2, as it is the scarcest.

### Fold-wise

#### QWK Scores

Orange seems to have an overall better score in almost all folds. The notable exception being fold 3, where it first got the better score, but then dipped.

#### Eval Loss

However, orange seems to have a higher evaluation loss when compared to the other two.

#### Confusion Matrix

![W B Chart 5_4_2024, 10_08_35 PM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/1caa7d4e-b429-4a64-a818-a5137c8e7d71)

