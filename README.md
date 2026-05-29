# Anomaly Detection on the Hypothyroidism Dataset — Unsupervised Learning

**A.Y. 2023-2024**  
*Alessio De Luca — Camilla Tomasoni*  
*Università degli Studi di Milano-Bicocca*

---

## Project Description

The goal of this project is to identify anomalous patients within a hypothyroidism dataset using unsupervised learning techniques. Since no ground-truth labels are available for the anomalies, the problem is framed as unsupervised anomaly detection: algorithms assign an anomaly score to each data point, and thresholding strategies are then used to separate normal from anomalous samples.
The clinical motivation is to detect patients whose combination of thyroid-related measurements deviates significantly from the majority of the population, which may correspond to pathological conditions or measurement errors. The dataset contains 7200 patient records described by 21 features of mixed type — both continuous (float, in range [0,1]) physiological measurements and boolean clinical indicators, requiring a mixed-type distance measure throughout the analysis.

---

## Dataset

The dataset contains features of two types:
- **Continuous features** (float, range [0,1]) — distributions tend to be skewed toward lower values; highest values are candidate anomalies
- **Boolean features** — binary indicators

Key observations from EDA:
- Dimensions 18 and 20 show the highest correlation (0.788), but both were retained as the correlation was not deemed high enough to justify removal
- Since the dataset contains both float and boolean variables, **Gower distance** was used as the dissimilarity measure to handle mixed variable types

---

## Pipeline

### 1. Data Loading & Preprocessing
- Drop of useless columns
- Type conversion: object columns to float, integer columns to boolean
- Duplicate check (71 duplicates found; retained as no identifier column was available to determine whether they were errors)
- Correlation analysis via heatmap

### 2. Distance Definition
Gower distance matrix computed over the full dataset to handle mixed variable types.

### 3. Anomaly Detection Techniques

Four unsupervised anomaly detection algorithms were applied:

| Algorithm | Description |
|---|---|
| **COF** | Connectivity-based Outlier Factor |
| **PCA** | Anomaly detection via reconstruction error |
| **KNN** | K-Nearest Neighbors average distance as anomaly score |
| **DBSCAN** | Density-based clustering; points not assigned to any cluster treated as anomalies |

For COF, PCA, and KNN, two thresholding strategies were used to identify anomalies:
- **95th percentile** of anomaly scores
- **KneeLocator** — automatic knee detection on the sorted anomaly score curve

### 4. Comparison
Results across methods were compared using **Intersection over Union (IoU)** of the detected anomaly index sets:
- IoU = 1.0 → identical anomaly lists
- IoU = 0.0 → no overlap between anomaly lists

Key findings:
- Top 5% anomalies from KNN and anomalies from DBSCAN show high overlap
- Top 5% anomalies from COF and KNN also show notable similarity

### 5. Conversion to Anomaly Probability
The final submitted anomaly scores were those produced by **PCA with KneeLocator thresholding**, selected because PCA showed one of the lowest overlapping percentages in the radial graph comparison, suggesting it identifies a more distinct set of anomalies.

---

## Visualization Tools

The notebook includes custom visualization functions:
- **Radial plots** — compare mean feature values of normal vs anomaly points, including an overlap percentage (IoU-based)
- **Scatterplots + 2D/3D t-SNE** — visualize anomalies in reduced feature space
- **Anomaly score plots** — sorted and unsorted anomaly score curves with threshold lines
- **Gower distance matrix heatmap**
- **PCA explained variance curve**

---
| `UNSUPERVISED_DeLuca_Tomasoni_.ipynb` | Main notebook |
| `Unsupervised Learning 23-24 - Project Dataset.csv` | Input dataset |
| `gower_distance_matrix.npy` | Precomputed Gower distance matrix (saved to avoid recomputation) |
