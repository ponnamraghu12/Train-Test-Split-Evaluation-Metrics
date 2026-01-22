# Train-Test-Split-Evaluation-Metrics
Tools: Python (Scikit-learn)
Hints / Mini Guide: 
1.Split dataset into train and test sets. 
2.Explain purpose of training vs testing. 
3.Train a simple model (Logistic Regression). 
4.Predict on test data. 
5.Calculate accuracy, precision, recall. 
6.Explain confusion matrix. 7.Interpret results

##  Project Overview

This project demonstrates the **implementation of Train–Test Split and Evaluation Metrics** using a real-world healthcare dataset. The objective is to understand how machine learning models are trained, tested, and evaluated using standard performance measures.

The project uses a **Heart Disease dataset (`heart.csv`)** and a **Jupyter Notebook (`Train_Test_Split_&_Evaluation_Metrics.ipynb`)** to perform data preprocessing, model training, and evaluation.


##  Project Structure

├── Train_Test_Split_&_Evaluation_Metrics.ipynb
├── heart.csv
└── README.md

##  Dataset Description

**File:** `heart.csv`

The dataset contains medical attributes used to predict the presence of heart disease.

Typical features include:

* Age
* Sex
* Chest pain type
* Resting blood pressure
* Cholesterol level
* Fasting blood sugar
* Maximum heart rate
* Exercise-induced angina
* Target (presence or absence of heart disease)


##  Technologies Used

* Python 3
* Jupyter Notebook
* NumPy
* Pandas
* Scikit-learn
* Matplotlib / Seaborn (if visualization is included)


##  Machine Learning Workflow

1. **Data Loading**

   * Import dataset using Pandas

2. **Data Preprocessing**

   * Handle missing values (if any)
   * Separate features and target variable

3. **Train–Test Split**

   * Dataset divided into training and testing sets
   * Common split ratio: 70:30 or 80:20

4. **Model Training**

   * Machine learning model trained using training data

5. **Model Evaluation**
   Performance evaluated using:

   * Accuracy Score
   * Confusion Matrix
   * Precision
   * Recall
   * F1-Score


## Evaluation Metrics Explained

* **Accuracy** – Overall correctness of the model
* **Precision** – Correct positive predictions
* **Recall** – Ability to find all positive cases
* **F1-Score** – Balance between precision and recall
* **Confusion Matrix** – Visual representation of predictions


How to Run the Project

1. Clone the repository:
    bash
   git clone <repository-url>

2. Navigate to the project folder:
    bash
    cd project-folder
    
3. Install required libraries:

    bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   
4. Open Jupyter Notebook:

    bash
   jupyter notebook
  
5. Run `Train_Test_Split_&_Evaluation_Metrics.ipynb`

Learning Outcomes

* Understanding train–test data splitting
* Practical use of evaluation metrics
* Hands-on experience with real medical data
* Foundation for classification-based ML projects



 Use Case

This project is suitable for:

* Machine Learning beginners
* Academic lab experiments
* Data science practice
* Healthcare prediction model demonstrations


## Author

Raghu Ponnam
MTech Computer Science Engineer

##  License

This project is intended for educational purposes only.
