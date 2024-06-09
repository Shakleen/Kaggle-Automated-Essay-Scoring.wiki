tldr; Levenshtein distance is the most useful.

Distance measures how different raw sentence from essay is to corrected sentence by T5 model. The model used is **T5-GEC-small**. The model corrects sentences from the essay. Then distance measures are used to measure how different the sentences are.

![grammar_levenshtein_distance](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/1f574f4c-be33-4d10-8af8-26b3707c4358)

Importance-wise **Levenshtein distance** is more effective than hamming, cosine, and jaccard. 
![grammar_operation_overview](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/a1d58221-29c5-4c58-b212-dcd5590b3548)

Operation-wise **sum** and **max** operations are more important than others.
![grammar_braod_importances](https://github.com/Shakleen/Kaggle-Automated-Essay-Scoring/assets/35681090/55620886-3bb6-48fb-86e1-979779902e3b)
