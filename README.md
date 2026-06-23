<h1 align="center">🛡️ Machine Learning Based Intrusion Detection System</h1>

<p align="center">
Detecting malicious network traffic using supervised machine learning on the NSL-KDD benchmark dataset.
</p>

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" />
<img src="https://img.shields.io/badge/Gradio-FF7C00?style=for-the-badge&logo=gradio&logoColor=white" />
</p>

---

## 📖 Overview

This project implements a lightweight **Machine Learning-Based Intrusion Detection System (IDS)** using the **NSL-KDD** benchmark dataset. It compares two supervised algorithms — **Decision Tree** and **Naive Bayes** — to classify network traffic as either **Normal (0)** or **Attack (1)**.

The goal is an effective IDS that runs without deep learning or GPU resources, making it suitable for lightweight and real-time deployment scenarios. The project ships with a trained model, a full set of evaluation visualizations, and an interactive **Gradio** demo for live predictions.

---

## 🎯 Objectives

- Load and preprocess the NSL-KDD dataset using Pandas
- Encode categorical features and apply binary labelling (Normal vs Attack)
- Balance the training set using **SMOTE** to reduce missed attacks
- Train Decision Tree and Naive Bayes classifiers with Scikit-Learn
- Evaluate both models on Accuracy, Precision, Recall, F1-Score, and AUC
- Compare results visually and deploy an interactive prediction demo

---

## 📊 Results

Both models were trained on the SMOTE-balanced NSL-KDD training set and evaluated on the unseen test set.

| Metric      | Decision Tree | Naive Bayes |
|-------------|:-------------:|:-----------:|
| Accuracy    | **79.02%**    | 76.66%      |
| Precision   | 95.92%        | **96.51%**  |
| Recall      | **65.95%**    | 61.22%      |
| F1-Score    | **78.16%**    | 74.92%      |
| AUC         | 0.8112        | **0.8970**  |
| Train Time  | 1.0097s       | **0.1242s** |

### Key Findings

- **Decision Tree** delivered the best overall accuracy (79.02%) and F1-Score (78.16%), making it the stronger general-purpose classifier.
- **Naive Bayes** achieved a notably higher AUC (0.8970), showing stronger probabilistic separation between Normal and Attack traffic across thresholds — and trained roughly **8× faster**, making it attractive for real-time use.
- **SMOTE** balanced the training set from 67,343 Normal / 58,630 Attack records to 67,343 each, directly reducing missed attacks.
- **`src_bytes`** was the single most important feature, accounting for over 75% of the Decision Tree's decision weight.

---

## 📈 Visualizations

The `results/` folder contains the full set of generated graphs:

| Visualization | Description |
|---------------|-------------|
| `confusion_matrices.png` | Confusion matrices for both models |
| `roc_curves.png` | ROC curves with AUC comparison |
| `precision_recall.png` | Precision–recall curves |
| `performance_comparison.png` | Side-by-side metric comparison |
| `feature_importance.png` | Top features by Decision Tree weight |
| `decision_tree_structure.png` | Visualized tree structure |
| `correlation_heatmap.png` | Feature correlation heatmap |
| `class_distribution.png` | Normal vs Attack balance |
| `attack_distribution.png` | Breakdown of attack categories |
| `training_time.png` | Training time comparison |

<p align="center">
  <img src="results/confusion_matrices.png" width="48%" />
  <img src="results/roc_curves.png" width="48%" />
</p>

---

## ⚙️ Methodology

1. **Data Loading** — NSL-KDD training and test sets loaded with Pandas.
2. **EDA** — Inspected shapes, class balance, and attack-type distribution.
3. **Preprocessing**
   - Dropped the `difficulty` column (not a real traffic feature).
   - Converted specific attack labels (neptune, portsweep, etc.) to binary: Normal = 0, Attack = 1.
   - Label-encoded the categorical columns `protocol_type`, `service`, and `flag`.
   - Scaled features with `StandardScaler`.
   - Balanced classes with **SMOTE**.
4. **Model Training** — Decision Tree (Gini criterion) and Gaussian Naive Bayes via Scikit-Learn.
5. **Evaluation** — Accuracy, Precision, Recall, F1-Score, AUC, and timing.
6. **Visualization** — Ten diagnostic plots saved to `results/`.
7. **Demo** — A Gradio app for live predictions on raw test records.

---

## 🗂 Project Structure

```
ML_based_IDS/
│
├── Notebook/
│   └── Ml_based_IDS.ipynb          # Full pipeline: EDA → preprocessing → training → evaluation → demo
│
├── Dataset/
│   └── NSL-KDD-Dataset-master.zip  # NSL-KDD benchmark dataset
│
├── models/
│   ├── dt_model.pkl                # Trained Decision Tree
│   ├── nb_model.pkl                # Trained Naive Bayes
│   └── scaler.pkl                  # Fitted StandardScaler
│
└── results/                        # All evaluation visualizations (10 graphs)
```

---

## 🚀 How to Run

This project was built in **Google Colab**.

1. Open `Notebook/Ml_based_IDS.ipynb` in Google Colab.
2. Upload the `ML_based_IDS` folder (with the `Dataset` zip) to your Google Drive under `MyDrive/ML_based_IDS/`.
3. Run the cells top to bottom — the notebook mounts Drive, extracts the dataset, preprocesses, trains both models, saves the models and graphs, and launches the Gradio demo.

### Interactive Demo
The final cell launches a **Gradio** web app with two modes:
- **Live Prediction** — paste any raw row from `KDDTest+.txt` and get an instant Normal/Attack classification.
- Model selection between Decision Tree and Naive Bayes.

---

## 🛠 Tech Stack

- **Language:** Python
- **Environment:** Google Colab
- **ML:** Scikit-Learn, imbalanced-learn (SMOTE)
- **Data:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Demo:** Gradio
- **Persistence:** Joblib

---

## 🔮 Future Improvements

- Multi-class classification of specific attack types (DoS, Probe, R2L, U2R)
- Ensemble models (Random Forest, Gradient Boosting) for higher recall
- Real-time packet-capture integration for live traffic analysis
- Hyperparameter tuning to improve recall without sacrificing precision

---

## 👤 Author

**Gul Sher Khan**
Software Engineering Graduate

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gul-sher-khan-0119aa264/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:glshrrkhan@gmail.com)
