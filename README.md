**🩺 Disease Prediction from Medical Data**
A machine-learning-based disease prediction project developed in Python to classify breast-cancer diagnostic records into Malignant or Benign categories using medical data.

This project demonstrates a supervised machine-learning workflow using multiple classification algorithms and is intended for educational purposes.
📌 Project Description
The project uses the Breast Cancer Wisconsin Diagnostic dataset available directly through Scikit-learn. It contains numerical medical features that are used to train machine-learning models for binary classification.

The notebook trains and compares four algorithms:
1. Logistic Regression
2. Support Vector Machine (SVM)
3. Random Forest
4. XGBoost
The models learn patterns from the training data and predict the dataset's target category for unseen test records.

Target label mapping used by Scikit-learn:
- 0 = Malignant
- 1 = Benign
This project is a classroom demonstration and is not a clinically validated diagnostic tool.
🎯 Project Objectives
- Load and explore a medical dataset.
- Understand the features and target labels.
- Check missing values and dataset statistics.
- Visualize the distribution of disease categories.
- Split data into training and testing sets.
- Apply feature scaling where required.
- Train and compare multiple classification algorithms.
- Evaluate model predictions using classification metrics.
- Demonstrate prediction on a held-out data record.
✨ Features
- Loads the Breast Cancer Wisconsin dataset using Scikit-learn.
- Converts the dataset into a Pandas DataFrame.
- Displays dataset shape, information and descriptive statistics.
- Checks missing values.
- Visualizes target-class distribution.
- Splits data into training and testing sets.
- Applies StandardScaler for Logistic Regression and SVM.
- Trains Logistic Regression, SVM, Random Forest and XGBoost.
- Compares model accuracy.
- Displays a confusion matrix and classification report.
- Demonstrates prediction for one test record.
🛠️ Technologies Used
- Python 3
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
📊 Dataset Information
The project uses Scikit-learn's built-in Breast Cancer Wisconsin Diagnostic dataset.
Dataset detail	Information
Dataset source	sklearn.datasets.load_breast_cancer()
Number of samples	569
Number of input features	30
Number of target classes	2
Class 0	Malignant
Class 1	Benign


The dataset is loaded directly through Scikit-learn, so a separate CSV download is not required.
📂 Project Structure
Disease_Prediction_Project/
│
├── Disease_Prediction_Medical_Data.ipynb
├── README.md
├── Project_Report.pdf
└── Project_Presentation.pptx
▶️ How to Run the Project
1. Clone the repository
Replace YourUsername with your GitHub username.
git clone https://github.com/YourUsername/Disease_Prediction_Project.git
2. Open the project folder
cd Disease_Prediction_Project
3. Install the required libraries
pip install numpy pandas matplotlib seaborn scikit-learn xgboost
4. Start Jupyter Notebook
jupyter notebook
Open Disease_Prediction_Medical_Data.ipynb and run the cells from top to bottom.
🤖 Machine Learning Algorithms
1. Logistic Regression
A supervised classification algorithm that estimates the probability of a class using a logistic function. In this project, it is trained using scaled features.
2. Support Vector Machine (SVM)
A supervised algorithm that finds a decision boundary to separate classes. The notebook uses an SVM with a linear kernel and scaled features.
3. Random Forest
An ensemble learning algorithm that combines predictions from multiple decision trees. In this project, it is trained using the original feature values.
4. XGBoost
A gradient-boosting algorithm that builds decision trees sequentially to improve predictive performance. In this project, it is used as a classifier.
🔄 Project Workflow
1. Install and import the required libraries.
2. Load the Breast Cancer Wisconsin dataset.
3. Convert the data into a Pandas DataFrame.
4. Inspect dataset shape, data types, summary statistics and missing values.
5. Visualize the distribution of target classes.
6. Separate input features (X) and target (y).
7. Split the dataset into 80% training and 20% testing data.
8. Apply feature scaling for Logistic Regression and SVM.
9. Train all four classification models.
10. Compare test accuracy.
11. Evaluate the Random Forest model using a confusion matrix and classification report.
12. Predict the category for one held-out test record.
📈 Model Evaluation
The notebook evaluates the models using:
- Accuracy: Overall proportion of correct predictions.
- Precision: Proportion of predicted class labels that are correct.
- Recall: Proportion of actual class records correctly identified.
- F1-score: Harmonic mean of precision and recall.
- Confusion Matrix: Displays correct and incorrect predictions for each class.
The notebook prints accuracy for all four models and a classification report for the Random Forest model.
Algorithm	Test accuracy
Logistic Regression	Add value from notebook
SVM	Add value from notebook
Random Forest	Add value from notebook
XGBoost	Add value from notebook


Note: Add the actual values generated by your notebook. Performance can vary depending on the dataset split, software versions and model settings. No fixed accuracy is claimed here.
🧪 Sample Prediction
The notebook selects one record from the test dataset and passes it to the trained Random Forest model.

The model returns one of the dataset's target labels:
- 0 → Malignant
- 1 → Benign
This is only a demonstration of model inference on a benchmark dataset. It must not be interpreted as a real patient's diagnosis.
⚠️ Limitations and Responsible Use
- This project uses one public benchmark dataset.
- The dataset may not represent every patient population or clinical setting.
- A test-set result does not establish clinical reliability.
- Accuracy alone may hide important classification errors, including false negatives.
- The model has not been clinically validated.
- It must not be used to diagnose, treat or rule out cancer.
Medical decisions must be made with qualified healthcare professionals using appropriate clinical tests and validated procedures.
📈 Future Enhancements
- Apply cross-validation for more robust evaluation.
- Perform hyperparameter tuning.
- Compare additional classification algorithms.
- Evaluate class-wise errors and false-negative cases in greater detail.
- Validate the model on independent datasets.
- Develop a carefully designed user interface for educational demonstration.
Any clinical application would require rigorous independent validation and appropriate medical oversight.
🎯 Project Learning Outcomes
This project provides practical experience in:
- Loading and exploring a real-world style dataset.
- Data preprocessing and feature scaling.
- Supervised machine-learning classification.
- Training and comparing multiple models.
- Evaluating predictions with classification metrics.
- Making predictions using a trained model.
👨‍💻 Author
Raghav Maurya
B.Tech CSE (AI & ML)
Dev Bhoomi Uttarakhand University
📜 License
This project is created for educational and academic purposes.
# Disease-Prediction-from-Medical-Data
machine learning 
