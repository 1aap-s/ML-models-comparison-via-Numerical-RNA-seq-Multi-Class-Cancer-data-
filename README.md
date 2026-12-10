# Pan-Cancer Classification Using RNA-Seq Data

A machine learning project focused on classifying cancer types using RNA-sequencing gene expression data.

The project applies feature selection and multiple machine learning algorithms to investigate their performance in multiclass cancer classification.

## Project Overview

The dataset consists of:

- **801 samples**
- **16,232 gene expression features**
- **5 cancer classes**

The objective is to develop and evaluate machine learning models capable of distinguishing between different cancer types based on gene expression patterns.

## Methodology

### 1. Data Preprocessing
The RNA-seq dataset is prepared for machine learning by processing the gene expression features and class labels.

### 2. Feature Selection
`SelectKBest` is used to select the top 500 features from the original 16,232 features.

### 3. Model Development

Seven classification algorithms are implemented and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- Gaussian Naive Bayes
- Artificial Neural Network (ANN)
- K-Nearest Neighbors (KNN)

### 4. Model Evaluation

The models are compared based on their classification performance.

The best-performing models in the original experiment achieved approximately **99.38% accuracy**.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow/Keras or the framework used for ANN implementation

## Dataset

The project uses RNA-sequencing gene expression data for five cancer classes.

The dataset is not included in this repository.

## Repository Structure

```text
PANCAN-RNA-Seq-Classification/
│
├── PANCAN.ipynb
├── README.md
└── LICENSE
```

## Running the Project

1. Clone the repository.
2. Install the required Python libraries.
3. Download the dataset from its original source.
4. Update the dataset path in the notebook.
5. Open and execute `PANCAN.ipynb` using Jupyter Notebook or Google Colab.

## Results

The original experiment reported approximately 99.38% accuracy among the best-performing classifiers.

The results demonstrate the potential of machine learning methods for analysing gene expression data and performing multiclass cancer classification.

## Disclaimer

This project is intended for educational and research purposes. It is not designed or validated for clinical diagnosis or medical decision-making.
