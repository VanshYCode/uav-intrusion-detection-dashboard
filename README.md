# UAV intrusion detection and traffic analysis

**Vansh Yadav** - Artificial Intelligence and Machine Learning

How well can network flow features distinguish normal UAV traffic from attacks once the flow identifier is excluded? This [Colab notebook](AI_ML_cybersecurity.ipynb) explores 122,171 UAVIDS-2025 records across 23 columns. It compares five-class traffic classification, throughput regression and clustering.

## Results reported in the notebook

| Decision tree | Accuracy | Macro F1 |
|---|---:|---:|
| Before tuning | 95.17% | 0.9543 |
| After tuning | 95.22% | 0.9547 |

Three-fold grid search optimizes macro F1, which weights each class equally. The reported gain is 0.05 percentage points in accuracy. Inspect the per-class reports and confusion matrices to see which classes the model confuses.

MiniBatch K-Means groups traffic into five clusters without training on attack labels. The notebook reports a silhouette score of 0.2595, adjusted Rand index of 0.2623 and normalized mutual information of 0.3598. These measure cluster separation and agreement with labels. The figures above come from the original author's written analysis.

## Run in Google Colab

1. Obtain the original UAVIDS-2025 CSV from your dataset provider. Place it in My Drive as `UAVIDS-2025.csv`. The data is distributed separately.
2. Open [Colab](https://colab.research.google.com/), choose File > Upload notebook and select the downloaded notebook.
3. Use a Python 3 runtime. If needed, run `%pip install -r requirements.txt` after uploading the requirements file to the runtime.
4. Run the Drive mount cell, authorize access and adjust `file_path` if necessary. Execute the remaining cells in order.
5. The final cell packages tables and predictions as `UAVIDS_Final_Results.zip`. Keep generated files separate from source control.

## Analysis workflow

- Inspect missing values, class balance and distributions. Check train/test overlap and investigate the effect of FlowID.
- Use pandas and NumPy for feature preparation, scikit-learn pipelines for transformations, and Matplotlib and Seaborn for plots.
- Compare logistic regression, nearest neighbors, Gaussian Naive Bayes and a decision tree. Tune the tree and inspect errors by class.
- Predict throughput as a continuous variable and compare cluster assignments with held-out labels.

The notebook is the entry point for analysis and visualization. A separate Streamlit application is not included.
