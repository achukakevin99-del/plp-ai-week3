# plp-ai-week3: Predicting Exam Scores and Flagging At-Risk Students

Week 3 assignment: two models for a secondary school that wants to help students before exams.

## File
- `week3_models.ipynb` - the full notebook with code, outputs, charts and written explanations

## Part A: Regression (Linear Regression)
- 80/20 split, `random_state=42`
- MAE 4.13, RMSE 5.09, R² 0.756
- Habit adding the most marks per unit: `assignments_done` (about 1.51 marks per assignment)
- Prediction for 10 hours, 85% attendance, previous score 60, 8 assignments: about 59.5

## Part B: Classification (at risk = final score below 50)
| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.883 | 0.833 | 0.870 | 0.851 |
| Decision Tree (max_depth=4) | 0.767 | 0.645 | 0.870 | 0.741 |
| Random Forest (100 trees) | 0.817 | 0.800 | 0.696 | 0.744 |

**Recommendation:** Logistic Regression. Recall matters most because a missed at-risk student gets no help before the exam. It catches 20 of 23 at-risk students with only 4 false alarms.

## How to run
Open `week3_models.ipynb` in Jupyter or Google Colab and choose **Run all**. It needs numpy, pandas, matplotlib, seaborn and scikit-learn.
