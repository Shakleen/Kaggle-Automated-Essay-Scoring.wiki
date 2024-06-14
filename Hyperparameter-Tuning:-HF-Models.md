## Setup
1. Split competition dataset into train (90%) and test (10%)
2. Split train into train (90%) and valid (10%).
3. Keep only 20% of train as train.
4. Define sweep configuration for all models as listen below:

```python
sweep_config = {
    # How to perform hyperparameter tuning
    "method": "random",
    
    # How to evaluate which hyperparameter combination is good
    "metric": {
        "name": "QWK",
        "goal": "maximize",
    },
    
    # Hyperparameters to tune
    "parameters": {
        # Hyperparameters that will change
        "lr": {"distribution": "uniform", "min": 1e-5, "max": 1e-3},
        "weight_decay": {"distribution": "uniform", "min": 0.01, "max": 0.1},
        "num_epochs": {"values": [3, 4, 5]},
        "warmup_ratio": {"distribution": "uniform", "min": 0.01, "max": 0.1},
        "lr_scheduler_type": {"values": ["cosine", "linear"]},
        "batch_size": {"values": [8, 16, 32]},
    },
    
    # Early stopping
    "early_terminate": {
        "type": "hyperband",
        "min_eter": 2,
    }
}
```

## Results

### DeBERTa-V3
![deberta-sweep-random](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/c90b60a7-166e-40ad-9971-682266365c42)
![image](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/3830970d-e237-46bf-866c-4c80bbeb4c35)

Optimal set of hyperparameters
* Learning Rate: 0.0001148
* Epochs: 5
* Batch Size: 16
* LR Scheduler: Cosine
* Warmup ratio: 0.07821
* Weight Decay: 0.03224

### BigBird RoBERTa
![bigbird-sweep-random](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/3f6888a1-a6b6-4abf-979c-bad9ac1a0f95)
![image](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/a75ece74-27fb-4b97-8698-11eb15c1fd20)

Optimal set of hyperparameters
* Learning Rate: 0.00003715
* Epochs: 5
* Batch Size: 16
* LR Scheduler: Cosine
* Warmup ratio: 0.04982
* Weight Decay: 0.05612

### LongFormer-4096
![longformer-sweep-random](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/9792194f-91d8-4a1a-a66a-b3fd826c4180)
![image](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/3f8e0b2b-7798-4518-9ade-f27356fc9430)

Optimal set of hyperparameters
* Learning Rate: 0.00007843
* Epochs: 3
* Batch Size: 32
* LR Scheduler: Linear
* Warmup ratio: 0.02276
* Weight Decay: 0.05573

### Funnel-4096


### Yoso-4096