# Predicting Steam Game Success with Machine Learning

Final project for Introduction to AI and Machine Learning, Palestine Ahliya University.

**Students:** Rami Mashala, Jehad Anwar  
**Instructor:** Dr. Emma Qumsiyeh

The project classifies released Steam games as successful (20,000 owners or more) or unsuccessful, and estimates the number of owners. It evaluates success after the release, not before it.

## Files

- `AI_ML_Final_Project_Steam_Games.ipynb`: cleaning, preprocessing, graphs and models

## Dataset

[Steam Games Dataset](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset) from Kaggle. The CSV file is not included here because of its size.

## How to run

1. Download `games.csv` from Kaggle.
2. Put it in Google Drive in the folder `Colab Notebooks`.
3. Open the notebook in Google Colab and run all the cells.

## Results on the test set

| Model | Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.854 | 0.813 | 0.634 | 0.713 | 0.854 |
| KNN | 0.857 | 0.843 | 0.613 | 0.710 | 0.866 |
| SVM | 0.859 | 0.866 | 0.598 | 0.708 | 0.850 |
| Decision Tree | 0.859 | 0.841 | 0.626 | 0.718 | 0.872 |
| Random Forest | 0.863 | 0.864 | 0.620 | 0.722 | 0.879 |

SVM was trained on 10,000 games only. The split is 70/30 with `random_state=101`.
