# Psychiatric Gene Expression ML

Machine-learning classification of schizophrenia, bipolar disorder and healthy controls using brain gene-expression data.

## Project Overview

This project investigates the following research question:

**Can machine-learning models distinguish schizophrenia, bipolar disorder and healthy controls using brain gene-expression profiles?**

The project uses gene-expression data from the Gene Expression Omnibus (GEO) dataset **GSE62191**, focusing on samples from the frontal cortex. The task is a three-class classification problem, with disease state as the target variable and gene-expression measurements as input features.

The project explores data preparation, baseline classification, model comparison, dimensionality reduction and regularisation, with an emphasis on evaluating model performance and critically interpreting the results.

## Dataset

- **Source:** NCBI Gene Expression Omnibus (GEO)
- **Accession:** GSE62191
- **Dataset page:** https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE62191
- **Data type:** Brain gene-expression measurements
- **Tissue:** Frontal cortex
- **Target classes:** Bipolar disorder, schizophrenia and healthy controls
- **Input features:** Gene-expression measurements

The original dataset contains 88 samples. One sample was excluded during data preparation, resulting in 87 samples for the final analysis.

See [`data/README.md`](data/README.md) for instructions on obtaining and preparing the data.

## Repository Structure

```text
psychiatric-gene-expression-ml/
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_preprocessing_and_baseline.ipynb
│   ├── 03_model_training_and_evaluation.ipynb
│   ├── 04_pca_experiments.ipynb
│   ├── 05_elastic_net.ipynb
│   └── 06_final_results_and_conclusions.ipynb
├── data/
│   ├── README.md
│   ├── geo/
│   └── processed/
├── reports/
│   └── figures/
├── README.md
└── requirements.md
```

## Methods

The project includes data exploration, data preparation, missing-value handling, feature scaling, baseline classification and comparisons between machine-learning models.

Models investigated include:

- DummyClassifier baseline
- Logistic Regression
- K-Nearest Neighbours (KNN)
- Random Forest
- Logistic Regression with Principal Component Analysis (PCA)
- Elastic Net logistic regression

Preprocessing steps are incorporated into model pipelines where appropriate, with fitting performed on training data to reduce the risk of data leakage.

## Evaluation

Model performance is evaluated using:

- Accuracy
- Macro-averaged F1-score
- Precision
- Recall
- Confusion matrices

Cross-validation is used during model development and selection, while a held-out test set is used for final evaluation.

The final results and comparison of models are presented in `06_final_results_and_conclusions.ipynb`.

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/TaraJean1/psychiatric-gene-expression-ml.git
cd psychiatric-gene-expression-ml
```

### 2. Create a Python environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows**

```bash
.venv\Scripts\activate
```

**macOS/Linux**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start Jupyter

```bash
jupyter lab
```

## Running the Project

1. Clone or download the repository.
2. Install the required dependencies using `requirements.txt`.
3. Follow `data/README.md` to obtain and prepare the dataset.
4. Open JupyterLab from the project environment.
5. Run the notebooks in numerical order, from `01_data_exploration.ipynb` through `06_final_results_and_conclusions.ipynb`.
6. Run each notebook from top to bottom, following the instructions and headings.
7. The final notebook consolidates the results, model comparison, confusion matrix, findings and conclusions.

The notebooks are intended to be run sequentially because later notebooks use data and results produced or prepared in earlier stages.

## Limitations and Responsible Use

The dataset is small relative to the number of gene-expression features. This creates a risk of overfitting and limits how reliably model performance can be estimated.

The held-out test set is also small, meaning that individual predictions can substantially affect the reported evaluation metrics. Results may depend on the selected samples, preprocessing choices and evaluation split.

The dataset represents a specific study and biological context, so findings may not generalise to other populations or datasets.

This project is an exploratory machine-learning investigation for academic purposes. The models are not clinically validated diagnostic tools, and their predictions should not be used to diagnose or make decisions about individuals. Predictive associations between gene-expression features and diagnostic labels do not establish causal biological relationships.
