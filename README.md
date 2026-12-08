# Introduction to Artificial Intelligence Final Project

## Human Activity Recognition from Smartphone Sensor Data

> AAI 501: Introduction to Artificial Intelligence, Fall 2026.
> University of San Diego (USD), Master of Science in Applied Artificial Intelligence.

![Python](https://img.shields.io/badge/Language-Python-blue)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)
![PCA](https://img.shields.io/badge/Method-PCA-purple)
![Clustering](https://img.shields.io/badge/Method-K--Means%20%7C%20Ward-green)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-orange)
![Course](https://img.shields.io/badge/Course-AAI%20501-lightgrey)

---

## About

This repository presents the graduate-level AAI 501 final team project at the University of San Diego. The project investigates human activity recognition (HAR) using engineered features derived from smartphone accelerometer and gyroscope measurements.

The complete team project compares supervised classification, feature selection, dimensionality reduction, unsupervised clustering, and neural networks. This personal portfolio edition preserves the team's notebooks, final technical report, and final presentation, with particular emphasis on my PCA and clustering contribution, participant-aware evaluation, and the experiment comparing classification with and without cluster-distance features.

The original team project is available at [aai501-har-project](https://github.com/lubin2011/aai501-har-project).

## Research Objectives

- Reduce sensor feature dimensionality while retaining training variance.
- Identify meaningful movement-related groups using K-Means clustering.
- Compare K-Means and Ward hierarchical clustering on an identical training sample.
- Evaluate training-fitted K-Means on previously unseen participants.
- Investigate whether centroid-distance features improve six-activity classification.
- Prevent preprocessing leakage and preserve participant separation.

---

## Dataset

The project uses the [UCI Human Activity Recognition Using Smartphones dataset](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones).

| Item | Value |
|---|---:|
| Total sensor windows | 10,299 |
| Engineered features | 561 |
| Activity classes | 6 |
| Total participants | 30 |
| Training windows | 7,352 |
| Testing windows | 2,947 |
| Training participants | 21 |
| Testing participants | 9 |
| Participant overlap | 0 |

| Activity group | Activities |
|---|---|
| Moving | Walking, walking upstairs, walking downstairs |
| Stationary | Sitting, standing, laying |

The PCA and clustering notebook automatically downloads and extracts the official dataset in Google Colab. Raw data are not included in the repository.

---

## Team Project Notebooks

| Notebook | Contribution and contents |
|---|---|
| [01 Baseline Models](notebooks/01_baseline_models.ipynb) | Francois Lubin: data checks and baseline supervised classifiers |
| [02 Tuning and Feature Selection](notebooks/02_tuning_and_feature_selection.ipynb) | Francois Lubin: volunteer-wise tuning and feature ranking |
| [02b Volunteer Error Analysis](notebooks/02b_volunteer_error_analysis.ipynb) | Francois Lubin: participant-specific errors and phone orientation |
| [03 Clustering and PCA](notebooks/03_clustering_and_pca.ipynb) | Lernik Avetisyan: dimensionality reduction, clustering, centroid distances, and grouped validation |
| [04 Neural Network](notebooks/04_neural_network.ipynb) | Alex Denbaugh: MLP architecture and feature-representation comparisons |

## PCA and Clustering Workflow

| Section | Analysis |
|---|---|
| 1. Introduction and Data Loading | Dataset download, feature dimensions, labels, participant and integrity checks |
| 2. Data Preparation | Training-only standardization and transformation verification |
| 3. Principal Component Analysis | Explained variance, component selection, activity visualization |
| 4. K-Means Clustering | Cluster count evaluation, cluster composition, held-out evaluation |
| 5. Hierarchical Clustering | Ward linkage, matched-sample algorithm comparison, dendrogram |
| 6. Cluster-Distance Classification | Logistic Regression comparison and participant-aware cross-validation |
| 7. Final Evaluation and Validation | Consolidated metrics and consistency checks |
| 8. Conclusions and Integration | Research findings, limitations, and team project integration |

---

## Principal Component Analysis

StandardScaler and PCA are fitted exclusively on training data. The original 561 features are reduced to 63 principal components, retaining 90.0535% of the training variance and reducing the feature count by approximately 88.8%.

| Variance threshold | Components required |
|---|---:|
| 80% | 26 |
| 90% | 63 |
| 95% | 102 |
| 99% | 179 |

The first two principal components explain approximately 57.36% of training variance. The two-dimensional visualization uses a reproducible sample of 3,000 training windows and shows broad separation between moving and stationary activities, with overlap among individual activities.

## K-Means Clustering

Cluster counts from 2 through 10 are compared using sampled silhouette scores and inertia. Two clusters achieve the highest sampled silhouette score of 0.4415.

| Evaluation | Moving/stationary ARI |
|---|---:|
| Full training partition | 0.9891 |
| Nine held-out test participants | 0.9973 |

The six-activity training ARI is 0.3285. The results therefore demonstrate agreement with broad movement groups rather than accurate identification of all six activity classes.

The Adjusted Rand Index (ARI) measures agreement between cluster assignments and reference labels while correcting for chance. It is not classification accuracy.

## Hierarchical Clustering

Ward hierarchical clustering is compared with K-Means on the same activity-stratified sample of 2,000 training windows representing all 21 training participants. Both methods use the same 63 principal components and two clusters.

| Algorithm | Silhouette | Six-activity ARI | Moving/stationary ARI |
|---|---:|---:|---:|
| K-Means | 0.4369 | 0.3276 | 0.9880 |
| Ward hierarchical | 0.4366 | 0.3316 | 1.0000 |

Ward perfectly matches the moving/stationary grouping within this sample. It was not evaluated on unseen participants. The two algorithms have almost identical silhouette scores and an agreement ARI of 0.9880.

A dendrogram based on 150 training windows illustrates the two major branches of the Ward merging structure.

---

## Cluster-Distance Classification

Two Euclidean distances to training-fitted K-Means centroids are appended to the 63 PCA components. Identical Logistic Regression configurations are compared on the original held-out participants.

| Model | Features | Test accuracy | Test macro F1 |
|---|---:|---:|---:|
| PCA baseline | 63 | 0.9230 | 0.9220 |
| PCA + cluster distances | 65 | 0.9226 | 0.9219 |

Adding centroid distances produces one additional misclassification among 2,947 test windows. This does not demonstrate a reliable performance improvement.

### Participant-Aware Cross-Validation

Five-fold grouped cross-validation uses training participants only. Scaling, PCA, K-Means where applicable, and Logistic Regression are fitted within each fold. PCA component counts are selected within the fold using the 90% variance rule. The cluster count is fixed at the value selected during earlier training-set exploration, so this is not nested model selection.

| Model | Mean validation macro F1 |
|---|---:|
| PCA baseline | 0.8990 |
| PCA + cluster distances | 0.9002 |

The mean paired improvement is approximately 0.0011 before rounding. Statistical significance was not established, and the held-out comparison did not confirm an improvement.

---

## Team Project Results

The complete team project includes additional methods and experiments. The following table summarizes reported team results on the original nine unseen test participants.

| Method | Test accuracy |
|---|---:|
| Tuned SVM | 95.6% |
| Baseline Logistic Regression | 95.5% |
| Baseline SVM | 95.2% |
| Regularized MLP (128, 64) | 94.7% |
| Baseline Gradient Boosting | 93.1% |
| Baseline Random Forest | 92.9% |
| Baseline k-NN | 88.0% |

### Feature Selection

| Features retained | Plain RF ranking accuracy | Decorrelated RF ranking accuracy |
|---|---:|---:|
| 10 | 53.3% | 87.4% |
| 50 | 88.4% | 92.9% |
| 150 | 93.2% | 93.5% |
| 561 | 95.0% | 95.0% |

Decorrelated ranking skips features with absolute correlation above 0.8 with an already selected feature. The 561-feature result here uses the tuned Logistic Regression configuration rather than the baseline configuration.

### Neural Network Comparison

| Feature representation | Test accuracy | Macro F1 |
|---|---:|---:|
| 561 features, regularized MLP | 0.947 | 0.947 |
| 561 features, baseline MLP | 0.944 | 0.944 |
| 150 decorrelated features | 0.932 | 0.931 |
| 63 PCA components | 0.916 | 0.916 |

### Volunteer Error Analysis

Accuracy varied substantially by test participant, from about 83% for volunteer 10 to above 99% for volunteer 24. Sitting and standing were particularly difficult to distinguish for some participants.

These results represent separate team experiments and are not all direct controlled comparisons with the PCA and cluster-distance experiment.

| Team member | Primary contribution |
|---|---|
| Francois Lubin | Classification, volunteer-wise tuning, feature selection, and per-volunteer error analysis |
| Lernik Avetisyan | PCA, K-Means, Ward hierarchical clustering, cluster-distance classification, and participant-aware validation |
| Alex Denbaugh | MLP neural network comparison, final report assembly, and presentation coordination |

The original team repository is credited above. Each notebook retains its original content and attribution.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Language | Python |
| Data processing | NumPy, pandas |
| Visualization | Matplotlib |
| Machine learning | scikit-learn |
| Hierarchical analysis | SciPy |
| Development | Google Colab, Jupyter Notebook |

## Repository Structure

```text
Introduction-to-Artificial-Intelligence-Final-Project/
├── docs/
│   ├── Final-Project-Presentation-Slides-Team-5.pptx
│   └── Final-Project-Report-Team-5.pdf
├── notebooks/
│   ├── 01_baseline_models.ipynb
│   ├── 02_tuning_and_feature_selection.ipynb
│   ├── 02b_volunteer_error_analysis.ipynb
│   ├── 03_clustering_and_pca.ipynb
│   └── 04_neural_network.ipynb
├── data/
│   └── README.md
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Project Documents

| Document | Description |
|---|---|
| [Final Project Report (PDF)](docs/Final-Project-Report-Team-5.pdf) | Original team technical report covering the complete HAR project. |
| [Final Project Presentation (PPTX)](docs/Final-Project-Presentation-Slides-Team-5.pptx) | Final Team 5 presentation slides for the HAR project. |

## Installation and Execution

### Team notebooks

Install the dependencies using `pip install -r requirements.txt`. Download the official UCI HAR dataset, extract the inner archive, and place the dataset in `data/UCI HAR Dataset/`. See [dataset setup](data/README.md) for details. Open the notebooks in Jupyter and follow their individual setup instructions.

### PCA and clustering notebook

The recommended environment is Google Colab because the notebook uses the `/content/uci_har` directory and automatically downloads the official dataset.

1. Open [Google Colab](https://colab.research.google.com/).
2. Open the [executed notebook](notebooks/03_clustering_and_pca.ipynb) from GitHub.
3. Run all cells in order. Internet access is required for dependency installation and dataset retrieval.
4. Review the saved figures, tables, and verification outputs.

The notebook installs scikit-learn 1.8.0 and verifies the execution environment. The saved results were produced using the following versions.

| Package | Version |
|---|---|
| Python | 3.13.18 |
| scikit-learn | 1.8.0 |
| NumPy | 2.1.3 |
| pandas | 2.2.3 |
| SciPy | 1.16.3 |
| Matplotlib | 3.10.0 |

For a local environment, install the dependencies using `pip install -r requirements.txt` and adjust the dataset directory to a writable local path before running the notebook. Saved results can also be viewed without executing it.

---

## Key Skills Demonstrated

- High-dimensional sensor data analysis
- Leakage-aware preprocessing and PCA
- Explained variance analysis and feature-space visualization
- K-Means and Ward hierarchical clustering
- Silhouette scores, inertia, and Adjusted Rand Index
- Participant-separated model evaluation
- Grouped cross-validation and fold-specific transformations
- Controlled comparison of engineered classification features
- Reproducible experimental documentation

## Limitations and Future Work

Sensor windows overlap, and observations within each participant are not independent. PCA variance retention does not guarantee optimal clustering or classification. Ward clustering was evaluated on a training subset only. The two-cluster solution represents broad activity groups rather than all six activities. The cluster-distance comparison uses Logistic Regression and a previously selected cluster count.

Future work could investigate alternative representations, clustering methods, nested participant-aware validation, and generalization to additional participants and sensor collection conditions.

## Resume Summary

Developed a PCA and unsupervised learning pipeline for human activity recognition using 10,299 smartphone sensor windows. Reduced 561 features to 63 components while retaining 90.05% of training variance. Evaluated K-Means and Ward hierarchical clustering, achieving a held-out moving/stationary ARI of 0.9973 with K-Means. Compared centroid-distance features with a PCA-only Logistic Regression baseline using participant-separated testing and grouped cross-validation.

## Reference

Reyes-Ortiz, J., Anguita, D., Ghio, A., Oneto, L., & Parra, X. (2013). *Human activity recognition using smartphones* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C54S4K

## License, Usage, and Academic Integrity Notice

See [LICENSE](LICENSE) for the usage terms covering my original contributions. The notice does not claim ownership of teammates' work, third-party libraries, or the UCI dataset. The original team repository is credited separately. Do not misrepresent authorship or submit this work as your own coursework.

This repository is an academic portfolio project and is not a validated production activity-recognition system.
