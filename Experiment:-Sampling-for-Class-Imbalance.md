tldr; Not worth it

## Experiment
1. **Pink**: Over-sample score 1 and 6, under-sample the rest.
2. **Yellow**: Over-sample only.

## Outcome

Performance for scores 1 and 6 doesn't meaningfully improve, as evidenced by the metrics shown below. In fact it gets worse when doing any sampling. Moreover, performance of other scores also degrades. Training takes longer due to more samples.

### QWK Scores

![W B Chart 5_5_2024, 9_31_41 AM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/22809c87-0e7f-495d-9e6f-c50cd7e3fc5b)

### Confusion Matrix

![W B Chart 5_5_2024, 9_34_33 AM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/58d36cf0-c645-4d9f-9e83-05a495d73887)

### F1 Score

![W B Chart 5_5_2024, 9_35_55 AM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/54faa1db-2108-48a7-bfcb-062d3751e849)

### Recall

![W B Chart 5_5_2024, 9_36_14 AM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/828289c0-308c-44a5-88df-fcaf5df483d4)


### Precision

![W B Chart 5_5_2024, 9_36_06 AM](https://github.com/Shakleen/Kaggle-Automated-Essay-Loading/assets/35681090/0f775a28-afac-4263-90ac-c7d0f82b7e0f)



