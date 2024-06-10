tldr; Effective (CV: 0.7212 -> 0.7224)
[Commit](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/commit/75106e3c1eeb8beeca5af8ff42b7337ab01177ca)

## Experiment
Measure cohesion as similarity between sentences of the same paragraph.
1. Pairwise: Between each pair of sentences.
2. Dual: Between contiguous two sentences
3. Triple: Between contiguous three sentences.

## Scorewise Relationship

### Pairwise
![paragraph_pairwiseCohesion](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/3d8278d9-4d87-4545-a831-e793c676eabb)

### Dual
![paragraph_dualCohesion](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/e411b51d-57e8-4512-a1a7-e6460dc9722e)

### Triple
![paragraph_tripletCohesion](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/6786269a-0e2b-49c9-a008-19748c441b72)

## Feature importance
![paragraph_feature_importances](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/e3773f00-9633-467d-9d28-043f7c522f69)

Pairwise is the most important across 7 LGBM folds.