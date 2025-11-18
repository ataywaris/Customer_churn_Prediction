
# **Submitted by:**

**Name:** Atay Waris
**Roll No.:** 202210101150140
**Course:** B.Tech. CS (DS + AI)
**Group:** 75
**Subject:** Deep Learning
**Subject Code:** UCS7802
**Submitted to:** Mr. Angshuraj Gharami

# **Customer Churn Prediction using ANN**

This project demonstrates how to build, train, and evaluate an Artificial Neural Network (ANN) model to predict customer churn. The entire workflow—from data loading and preprocessing to model training and evaluation—is implemented in a single Jupyter Notebook.

---

# **Table of Contents**

* Project Overview
* Notebook
* Dataset
* Model Summary
* Preprocessing
* Training & Evaluation
* Usage (Run instructions)
* Requirements
* Tips for improving performance
* Project Structure
* Contributing
* License
* Contact & Acknowledgements

---

# **Project Overview**

This project demonstrates an end-to-end workflow for predicting customer churn using an Artificial Neural Network (ANN). Built with TensorFlow and Keras, the project covers all major steps in a churn prediction pipeline, including dataset loading, preprocessing, feature encoding, model design, training, evaluation, and predictions.

The goal of this project is to provide a clear, beginner-friendly example of how to build a deep learning model for binary classification (Churn vs Not Churn). All code and explanations are contained in a single Jupyter Notebook, making it easy to follow, modify, and experiment with different configurations.

---

# **Notebook**

The main implementation of this project is available in a single Jupyter Notebook:

**Customer-Churn-Prediction-ANN.ipynb**

Open this notebook to:

* Explore the complete step-by-step workflow
* Modify hyperparameters
* Visualize training graphs and evaluation metrics
* Reproduce model training and prediction results

The notebook is fully self-contained and can be run on local systems or Google Colab.

---

# **Dataset**

This project uses the popular **Customer Churn Dataset** (Telco Customer Churn).

Dataset sources:

* Kaggle Dataset:
  https://www.kaggle.com/datasets/blastchar/telco-customer-churn

Notes:

* The dataset must be downloaded separately and placed in the directory expected by the notebook.
* The dataset includes categorical and numerical features, which are preprocessed before training.

---

# **Model Summary**

The project uses a custom **Artificial Neural Network (ANN)** designed for binary customer churn prediction. The model includes:

* **Input Layer:** Accepts numerical and encoded categorical features
* **Hidden Dense Layers:** Learn complex patterns related to customer behavior
* **ReLU Activation:** Introduces non-linearity
* **Dropout Layers:** Reduce overfitting
* **Output Layer:** Sigmoid activation for binary prediction

The architecture is simple, effective, and achieves strong accuracy on customer churn datasets. It can also be extended using regularization, batch normalization, or more hidden layers.

---

# **Preprocessing**

This project performs several preprocessing steps:

* Handling missing data
* Encoding categorical variables (Label Encoding / One-Hot Encoding)
* Scaling numerical features
* Splitting dataset into training and testing sets

These steps ensure the model receives well-structured and normalized input data.

---

# **Training & Evaluation**

The model is trained using:

* **Binary Crossentropy loss**
* **Adam optimizer**

Metrics such as **accuracy**, **loss**, **confusion matrix**, **classification report**, and **ROC curve** are used for evaluation.

---

# **Usage (Run Instructions)**

1. **Clone the repository**

```
https://github.com/AkhtarAli77/Cats-v/blob/main/README.md
```

2. **Download the Customer Churn Dataset**

Dataset:
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

3. **Install dependencies**

```
python -m pip install --upgrade pip
pip install -r requirements.txt
```

4. **Launch Jupyter Notebook**

```
jupyter notebook
```

or

```
jupyter lab
```

5. Open and run the notebook:
   **Customer-Churn-Prediction-ANN.ipynb**

### Notes for Google Colab:

* Upload the notebook
* Upload the dataset or use Kaggle API
* Enable GPU via: Runtime → Change runtime type → GPU

---

# **Requirements**

Typical packages used by the notebook:

* Python 3.8+
* jupyter
* numpy
* pandas
* matplotlib
* seaborn
* scikit-learn
* tensorflow (>=2.0)
* keras
* seaborn
* imbalanced-learn (optional for handling imbalance)

Example installation:

```
pip install jupyter numpy pandas matplotlib seaborn scikit-learn tensorflow
```

---

# **Tips for Improving Performance**

* Add dropout or batch normalization
* Increase dataset size or use SMOTE for class imbalance
* Tune learning rate
* Add more hidden layers
* Train longer with EarlyStopping
* Use GPU for faster training

---

# **Project Structure**

```
/Customer-Churn-ANN
│
├── Customer-Churn-Prediction-ANN.ipynb   # Main notebook
├── data/                                 # Dataset folder (user-provided)
├── requirements.txt                      # Dependencies file (optional)
└── README.md                             # Project documentation
```

---

# **Contributing**

Contributions are welcome!
You can contribute by improving the notebook, adding new modeling techniques, implementing hyperparameter tuning, or raising issues. Open an issue or submit a pull request.

---

# **License**

This repository is provided under the **MIT License**.

---

# **Contact & Acknowledgements**

**Author:** Atay Waris
**Acknowledgements:** Kaggle for the Telco Customer Churn dataset and open-source libraries such as TensorFlow, Keras, and scikit-learn.

---


