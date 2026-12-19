
# Lung Cancer Prediction Using Artificial Neural Network (ANN)

## Project Overview
This project Binary classification  model using an Artificial Neural Network (ANN) to predict lung cancer using machine learning. It demonstrates data preprocessing, model building, training, evaluation, and prediction.

**Note:** This project is for educational purposes only and is not intended for medical diagnosis.

## Dataset
- Dataset: `lung_cancer_examples.csv`
- Total Rows: 59
- Total Columns: 7
- Target Column: `Result`
- Features: Age, Smokes, AreaQ, Alkhol

## Technologies Used
- Python
- TensorFlow / Keras
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Import required libraries.
2. Load and explore the dataset.
3. Check missing values.
4. Visualize the target distribution.
5. Remove unnecessary columns.
6. Separate input features and target variable.
7. Split data into training and testing sets.
8. Apply StandardScaler for feature scaling.
9. Build an Artificial Neural Network.
10. Train the model for 100 epochs.
11. Evaluate model performance.
12. Perform sample predictions.

## ANN Model Architecture
- Input features: 4
- Hidden Layer 1: 4 neurons (ReLU)
- Hidden Layer 2: 10 neurons (ReLU)
- Hidden Layer 3: 6 neurons (ReLU)
- Output Layer: 1 neuron (Sigmoid)
- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Epochs: 100
- Batch Size: 12

## Model Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 94.44% |
| Test Loss | 0.1697 |

## How to Run the Project

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow jupyter
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

Open `2.lung_cancer.ipynb` and execute the cells.

## Repository Structure

```text
Lung-Cancer-Prediction/
│
├── 2.lung_cancer.ipynb
├── lung_cancer_examples.csv
└── README.md
```

## Learning Outcomes
- Understanding Artificial Neural Networks.
- Data preprocessing and feature scaling.
- Building classification models.
- Model training and evaluation.
- Making predictions using ANN.

## Author
Akshaya

## conclusion

Developed a Binary Classification model using an Artificial Neural Network (ANN) to predict lung cancer outcomes. Used Python, TensorFlow, and Scikit-learn for data preprocessing, feature scaling, model training, and evaluation, achieving 94.44% test accuracy.
