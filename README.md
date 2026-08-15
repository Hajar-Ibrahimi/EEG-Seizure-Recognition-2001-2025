# 🧠 EEG Seizure Recognition — 2001 to 2025

*From Nonlinear EEG Analysis to Deep Learning, Ensemble Learning & a Hybrid Model*

# ⚡ At a Glance  

| **Category** | **Details** |
|---|---|
| **Task** | Historical-method comparison for EEG seizure recognition |
| **Dataset** | Epileptic Seizure Recognition dataset |
| **Samples** | 11,500 EEG recordings |
| **Signal measurements** | 178 sequential values per sample |
| **Original target** | 5 balanced EEG classes · 2,300 samples each |
| **Binary target** | 2,300 seizure · 9,200 non-seizure |
| **Historical span** | 2001 → 2025 |
| **Methods** | LDA · SVM · 1D CNN · Deep CNN · RF/XGBoost/LightGBM · Hybrid XGBoost |
| **Best saved binary result** | 2025 Hybrid · 99.57% accuracy · 0.9997 AUC-ROC |
| **Platform** | Kaggle Notebooks |
| **Compute** | CPU |
| **Runtime** | Approximately 8 minutes and 45 seconds |

# 🎯 What This Notebook Does  

- Uses one EEG dataset to implement representative methodological stages inspired by seizure-recognition approaches from 2001 through 2025.

- Maintains both binary seizure/non-seizure and balanced five-class targets so methods can be evaluated in the classification setting used by each notebook experiment.

- Builds nonlinear statistical features with a simplified correlation-dimension estimate and classifies them with Linear Discriminant Analysis.

- Extracts multi-level Daubechies-4 wavelet features and evaluates an RBF-kernel Support Vector Machine.

- Trains a compact 1D CNN and a deeper regularized CNN directly on the raw 178-point EEG sequences for five-class recognition.

- Constructs a modern engineered-feature ensemble using statistical, wavelet, and Welch spectral features with Random Forest, XGBoost, and LightGBM.

- Combines CNN-derived representations with engineered EEG descriptors and XGBoost in the final hybrid experiment.

- Compares accuracy, F1-score, AUC-ROC, and Cohen's Kappa while explicitly separating binary and five-class results.

# 📂 Dataset  

| **Category** | **Details** |
|---|---|
| **Rows**                       | 11,500                     |
| **Signal columns**             | 178                        |
| **Original classes**           | 5                          |
| **Samples per original class** | 2,300                      |
| **Binary seizure samples**     | 2,300                      |
| **Binary non-seizure samples** | 9,200                      |
| **Binary imbalance**           | 1:4 seizure to non-seizure |
| **Five-class balance**         | Perfectly balanced         |

**Dataset note:** Binary and five-class experiments are not directly equivalent; the notebook preserves both targets so each methodological stage can be interpreted within its own prediction setting.

# 🔬 Analysis Design  

## Historical methodological progression

- 2001-style: statistical descriptors plus a simplified Grassberger–Procaccia correlation-dimension estimate → standardized LDA.

- 2010-style: four-level Daubechies-4 DWT → band-level energy, entropy, and standard deviation → standardized RBF SVM.

- 2009-style: compact 1D CNN trained directly on raw EEG sequences for five-class classification.

- 2018-style: deeper four-block CNN with Batch Normalization, Max Pooling, Dropout, and a dense representation for five-class classification.

- 2024-style: 28 statistical, wavelet, and Welch spectral features → soft-voting Random Forest, XGBoost, and LightGBM ensemble.

- 2025 hybrid: CNN-derived features + the 28 engineered EEG descriptors → XGBoost binary classifier.

## Evaluation

- Binary approaches are evaluated with accuracy, seizure-class F1, AUC-ROC, and Cohen's Kappa where available.

- Five-class CNN approaches are evaluated with accuracy, macro F1, and Cohen's Kappa; AUC is intentionally not forced into the same binary comparison.

- The historical comparison is interpretive rather than a claim of exact reproduction of the cited publications.

# 📊 Key Results — Saved Execution

| **Method / Year** | **Result** |
|---|---|
| **2001 · CorrDim + LDA** | Accuracy 95.48% · F1 0.8807 · AUC 0.9907 · Kappa 0.8529 |
| **2009 · 1D CNN · 5-class** | Accuracy 74.52% · Macro F1 0.7422 · Kappa 0.6815 |
| **2010 · DWT + SVM** | Accuracy 96.65% · F1 0.9209 · AUC 0.9929 · Kappa 0.8997 |
| **2018 · Deep CNN · 5-class** | Accuracy 84.52% · Macro F1 0.8445 · Kappa 0.8065 |
| **2024 · Engineered Ensemble** | Accuracy 98.52% · F1 0.9636 · AUC 0.9989 · Kappa 0.9543 |
| **2025 · Hybrid CNN + FE + XGB** | Accuracy 99.57% · F1 0.9892 · AUC 0.9997 · Kappa 0.9865 |

## Performance insights

- The 2010 wavelet-SVM pipeline improves on the 2001 nonlinear/statistical binary baseline.

- The deeper 2018 CNN substantially improves five-class recognition over the compact 2009 CNN in the saved execution.

- The 2024 engineered ensemble produces the strongest historical binary result before the final hybrid experiment.

- The final hybrid achieves the highest saved binary accuracy and F1 score while maintaining near-perfect AUC-ROC.

- Binary and five-class scores should not be treated as a single head-to-head ranking because the prediction tasks differ in difficulty and target structure.

# ⚙️ Method & Reproducibility  

| **Category** | **Details** |
|---|---|
| **Core language** | Python |
| **Deep learning** | TensorFlow / Keras |
| **Classical ML** | scikit-learn |
| **Gradient boosting** | XGBoost · LightGBM |
| **Signal processing** | SciPy · PyWavelets |
| **Feature families** | Statistical · nonlinear · wavelet · spectral · CNN-derived |
| **Visualization** | Matplotlib · Seaborn |
| **Evaluation** | Accuracy · F1 · AUC-ROC · Cohen's Kappa |

**⚠️ Reproducibility:** Deep-learning training contains stochastic operations, so small numerical differences may occur across executions. The values reported in this README correspond to the saved execution of the notebook and should be interpreted as representative results under the evaluated configuration.

# 🖥️ Technical Environment  

- Platform: Kaggle Notebooks

- Compute: CPU

- Runtime: approximately 8 minutes and 45 seconds

- Workload: handcrafted EEG feature extraction, wavelet and spectral analysis, classical machine learning, CNN training, ensemble learning, and hybrid feature extraction.

# ⚠️ Statistical & Interpretive Considerations 

- The notebook implements year-inspired representative pipelines; it does not claim exact reproduction of the original published studies or their benchmark values.

- Binary seizure detection and five-class EEG recognition are different prediction tasks and their numerical scores are not directly comparable.

- The correlation-dimension calculation is a simplified sampled estimate rather than a full research-grade implementation of every nonlinear-analysis detail.

- High performance on this dataset should not be interpreted as clinical validation or evidence of deployment readiness.

- The final hybrid result reflects this notebook's experimental split and pipeline; external validation would be required to establish generalization beyond the evaluated dataset.

- Small rerun-to-rerun changes in CNN-derived results are expected because of stochastic deep-learning training.

# 🏁 Final Takeaway  

- The notebook traces a methodological path from compact nonlinear EEG descriptors to wavelet features, learned CNN representations, modern ensemble learning, and a final hybrid model.

- Classical handcrafted approaches remain highly competitive for binary seizure detection on the evaluated dataset.

- Deeper CNN modeling improves the observed five-class result over the earlier compact CNN architecture.

- The 2024 ensemble shows the continued value of broad engineered EEG representations.

- The 2025 hybrid integrates learned and handcrafted information and achieves the strongest saved binary result: 99.57% accuracy, 0.9892 F1, 0.9997 AUC-ROC, and 0.9865 Kappa.

**Skills:** Python · EEG Signal Processing · Nonlinear Analysis · Correlation Dimension · Statistical Feature Engineering · Wavelet Transform · Spectral Analysis · LDA · SVM · 1D CNN · Deep Learning · Random Forest · XGBoost · LightGBM · Ensemble Learning · Hybrid Modeling · Model Evaluation · Data Visualization

# 👩‍💻 Author 

**Hajar Ibrahimi**

CBBDA Master's Student · FMPR, Mohammed V University, Morocco

GitHub: [Hajar Ibrahimi](https://github.com/Hajar-Ibrahimi)

Kaggle: [ibhajar](https://www.kaggle.com/ibhajar)

**🎯 Final Perspective:** EEG seizure recognition has evolved through several complementary modeling philosophies rather than through a simple replacement of older methods. This notebook shows how nonlinear descriptors, time-frequency features, deep representation learning, ensemble methods, and hybrid modeling can each contribute useful signal information. The final experiment brings these ideas together by combining CNN-derived and engineered EEG representations within one binary seizure-classification pipeline.

*Made through learning, refined through understanding, and shared in the spirit of beneficial knowledge — learned, carried, and passed forward.*