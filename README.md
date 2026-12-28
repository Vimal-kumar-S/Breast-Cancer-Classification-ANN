# 🩺 Breast Cancer Classification Using Artificial Neural Network (ANN)

## 📌 Project Overview

This project focuses on developing an Artificial Neural Network (ANN) model to classify breast cancer tumours into two categories: **Malignant** and **Benign**.

The model is developed using Python, TensorFlow, Keras, and Scikit-learn. It learns patterns from 30 numerical features and predicts the tumour classification.

## 🎯 Objectives

- To explore and understand the Breast Cancer dataset.
- To preprocess and standardize the dataset.
- To build an Artificial Neural Network using TensorFlow and Keras.
- To classify breast cancer tumours as Malignant or Benign.
- To evaluate model performance using classification metrics.
- To visualize training performance and model results.

## 📊 Dataset Information

**Dataset:** Scikit-learn Breast Cancer Wisconsin Dataset

- Total Records: 569
- Input Features: 30
- Output Classes: 2
- Malignant: 212
- Benign: 357

**Target Labels:**
- 0 – Malignant
- 1 – Benign

## ⚙️ Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Seaborn

## 🔄 Project Workflow

1. Dataset Loading
2. Data Exploration
3. Data Preprocessing
4. Train-Test Splitting (80:20)
5. Feature Scaling using StandardScaler
6. ANN Model Building
7. Model Training
8. Model Evaluation
9. Performance Visualization

## 🧠 ANN Model Architecture

| Layer | Configuration |
|---|---|
| Input Layer | 30 Features |
| Hidden Layer 1 | 16 Neurons – ReLU |
| Hidden Layer 2 | 8 Neurons – ReLU |
| Output Layer | 1 Neuron – Sigmoid |

**Model Configuration:**

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 30
- Batch Size: 16
- Validation Split: 20%
- Total Trainable Parameters: 641

## 📈 Model Performance

| Evaluation Metric | Result |
|---|---:|
| Training Accuracy | 98.63% |
| Testing Accuracy | 95.61% |

The model achieved 98.63% training accuracy and 95.61% testing accuracy on the selected train-test split.

## 📋 Model Evaluation

The model performance was evaluated using:

- Confusion Matrix
- Classification Report
- Accuracy
- Precision
- Recall
- F1-Score

The confusion matrix and classification report are included in this repository.

## 📉 Training Performance Graph

The training and validation accuracy graph is used to understand how the model learns over 30 epochs.

The training and validation loss graph helps visualize the model's learning performance.

## 📁 Project Structure

```text
Breast-Cancer-Classification-ANN/
│
├── Breast_Cancer_ANN.ipynb
├── dataset_exploration_output.txt
├── Model_Architecture.txt
├── Project_Explanation.txt
├── Confusion_Matrix.png
├── Classification_Report.txt
├── Training_Performance_Graph.png
├── Training_Loss_Graph.png
├── breast_cancer_ann_dashboard
└── README.md
```

## 🚀 How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/Vimal-kumar-S/Breast-Cancer-Classification-ANN.git
```

2. Open the project folder.

3. Open `Breast_Cancer_ANN.ipynb` using Google Colab or Jupyter Notebook.

4. Install the required libraries if necessary:

```bash
pip install tensorflow scikit-learn pandas numpy matplotlib seaborn
```

5. Run all notebook cells to train and evaluate the ANN model.

## 📊 Interactive Project Dashboard

The project includes a dashboard to present the Breast Cancer ANN model's performance and evaluation results.

**Dashboard Features:**

- Dataset Overview
- Model Architecture
- Training and Testing Accuracy
- Confusion Matrix
- Classification Report
- Training Accuracy Graph
- Training Loss Graph
- Model Performance Summary

**Dashboard File:** `breast_cancer_ann_dashboard`

## 🎓 Learning Outcomes

- Understanding Artificial Neural Networks.
- Working with TensorFlow and Keras.
- Data preprocessing and feature scaling.
- Binary classification using deep learning.
- Model evaluation and visualization.
- Building a machine learning project workflow.

## ⚠️ Disclaimer

This project is developed for educational and academic purposes only. It is not clinically validated and must not be used for real-world medical diagnosis or treatment decisions.

## 👨‍💻 Author

**Vimal Kumar S**

B.Tech – Artificial Intelligence and Data Science

GitHub: [Vimal-kumar-S](https://github.com/Vimal-kumar-S)
## 🌐 Project Dashboard

Here is the dashboard of the Breast Cancer Classification using ANN project.

![Breast Cancer ANN Dashboard](Breast_Cancer_Dashboard.png)
