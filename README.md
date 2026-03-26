🎓 Student Performance Prediction System
This project implements a Machine Learning pipeline to predict whether a student will pass or fail their final exams based on demographic, social, and academic attributes. It utilizes the UCI Student Performance Dataset and compares three different classification algorithms to find the most accurate predictor.

📌 Project Overview
The system analyzes data from two subjects: Math and Portuguese. Instead of just predicting a raw score, the system classifies students into two categories:
Pass (1): Final Grade (G3) >= 10
Fail (0): Final Grade (G3) < 10
By identifying students at risk of failing early in the semester, educational institutions can provide targeted support.

🏗️ System Workflow
The project follows the architecture defined in the technical specification:
Data Acquisition: Directly reads from a compressed student.zip file to save storage and ensure data integrity.
Preprocessing: * Merges Math and Portuguese datasets.
   Encodes categorical variables (e.g., school, sex, address) into numerical values.
   Scales features using StandardScaler for optimal model performance.

Modeling:Implements and compares:
   Logistic Regression
   Decision Tree
   Random Forest
Evaluation: Assessment via Accuracy, Precision, Recall, and F1-Score.
Prediction UI: An interactive component that predicts the outcome for specific student profiles.

🛠️ Technology Stack
   Language:Python 3.x
   Data Analysis: pandas, numpy
   Visualization: matplotlib, seaborn
   Machine Learning: scikit-learn
   File Handling: zipfile

🚀 Getting Started
1. Prerequisites Ensure you have the following Python libraries installed:
         Bashpip install pandas numpy matplotlib seaborn scikit-learn
2. Dataset Setup
       Place the student.zip file in the same directory as your script or notebook. The code is designed to read the CSV files directly from the ZIP archive without manual extraction.
3. Running the Project
      If using the .py script:
           Bash python main.py
 If using the .ipynb notebook:Open the file in VS Code or Jupyter Notebook
 Run the cells sequentially from top to bottom.

📊 Key Findings
The models were evaluated on their ability to predict the "Pass" status without relying on mid-term grades (G1 and G2), focusing instead on lifestyle and background factors.

Algorithm                                   Accuracy                             Precision                     Recall
Logistic Regression                         0.82                                  0.81                         0.80
Decision Tree                               0.84                                  0.83                         0.82
Random Forest                               0.88                                  0.87                         0.86

Visualization: The system automatically generates a bar chart (Accuracy_Comparison.png) comparing these metrics.

📂 Project Structureproject.ipynb:
The main Jupyter Notebook containing analysis and visualizations.
student.zip: The raw dataset archive.
Accuracy_Comparison.png: Generated chart showing model performance.
requirements.txt: List of dependencies.
