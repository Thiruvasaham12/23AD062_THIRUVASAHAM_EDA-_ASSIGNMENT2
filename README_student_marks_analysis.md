# Student Marks Analysis Project

## Project Overview
This project aims to analyze and predict student final scores using a Multi-Layer Perceptron (MLP) model built with TensorFlow. The analysis involves understanding the dataset, performing data preprocessing, visualizing data relationships, and training a neural network for regression prediction.

## Dataset
The dataset `student_marks_analysis.csv` contains the following columns:
- `gender`: Student's gender (Male/Female)
- `parent_support`: Whether the student receives parental support (Yes/No)
- `extracurricular`: Participation in extracurricular activities (Yes/No)
- `test_practice`: Practice tests taken (Yes/No)
- `learning_env`: Learning environment (Quiet/Noisy)
- `teacher_feedback`: Feedback from teachers (Good/Average/Excellent)
- `study_time`: Weekly study hours (Numerical)
- `attendance`: Class attendance percentage (Numerical)
- `motivation_index`: Motivation index on a scale of 1–10 (Numerical)
- `final_score`: Final score of the student (Numerical, Target variable)

## Project Steps
1. Install Required Libraries
2. Import Libraries
3. Load Dataset
4. Data Understanding
5. Check Duplicates
6. Correlation Heatmap
7. Visualizations
8. Encode Categorical Columns
9. Split Features and Target
10. Normalize Numeric Data
11. Train/Validation/Test Split
12. Build MLP Model
13. Train Model
14. Evaluate Model
15. Plot Training History
16. Scatter Plot Actual vs Predicted
17. Error Distribution
