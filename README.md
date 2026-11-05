# Chiller Anomaly Detection via K-Means Clustering

Unsupervised anomaly detection pipeline for multi-sensor industrial chiller operating data using K-Means clustering, PCA, and distance-to-centroid anomaly scoring.

---

## Overview

Industrial chillers operate across distinct functional regimes (such as full load vs. part load) depending on cooling demands. This project explores whether clustering multi-sensor telemetry can effectively baseline normal chiller operations and flag anomalous plant-wide events or sensor discrepancies without requiring pre-labeled training faults.

Key highlights of the methodology:
- **Data Preprocessing & Validation**: Rigorous range and sensor plausibility screening across 50+ operating telemetry points (temperatures, pressures, flow rates, and electrical metrics).
- **Regime Identification**: Unsupervised discovery of operational regimes (full-load ~98% capacity vs. part-load ~72% capacity) using K-Means ($k=2$).
- **Anomaly Scoring**: Continuous anomaly scores derived from Euclidean distance to assigned cluster centroids in standardized feature space, evaluated against statistical thresholds (95th percentile).
- **Synthetic Fault Sensitivity Testing**: Benchmarked detection sensitivity against simulated mechanical and thermodynamic anomalies (condenser water temperature surges, compressor stage drops).

---

## Visualizations & Results

### 1. Operating Regimes & Anomaly Flags (PCA Projection)
Dimensionality reduction via PCA ($n=2$) highlighting the separation between full-load and part-load clusters along with anomalous outliers flagged by centroid distance.

![PCA Clusters](figures/fig1_pca_clusters.png)

### 2. Anomaly Score Timeline
Historical anomaly score trajectory across training and test temporal splits with the 95th-percentile anomaly threshold.

![Score Timeline](figures/fig2_score_timeline.png)

### 3. Cluster Operating Profiles
Standardized feature profiles illustrating operational differences (temperatures, motor load, pressures) defining the two operating regimes.

![Cluster Profiles](figures/fig3_cluster_profile.png)

### 4. Event Deep-Dive & Detection Sensitivity
Inspection of flagged plant-wide condenser water temperature events and empirical detection curves across varying anomaly magnitudes.

| Flagged Plant Event | Fault Sensitivity Curve |
| :---: | :---: |
| ![Flagged Events](figures/fig4_flagged_events.png) | ![Detection Curve](figures/fig5_detection_curve.png) |

---

## Repository Structure

```text
├── chiller_anomaly_kmeans.ipynb      # Main analysis notebook (clean pipeline & visualizations)
├── Analyse Chillers_AI Course.xls     # Industrial chiller sensor telemetry dataset
├── figures/                          # Exported figures and charts
│   ├── fig1_pca_clusters.png
│   ├── fig2_score_timeline.png
│   ├── fig3_cluster_profile.png
│   ├── fig4_flagged_events.png
│   └── fig5_detection_curve.png
├── requirements.txt                  # Python dependencies
├── .gitignore                        # Git ignore patterns
└── README.md                         # Project documentation
```

---

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/Kartikeya-Behl/chiller-anomaly-kmeans.git
cd chiller-anomaly-kmeans
```

### 2. Set up virtual environment
```bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the notebook
Launch Jupyter and open `chiller_anomaly_kmeans.ipynb`:
```bash
jupyter notebook chiller_anomaly_kmeans.ipynb
```

---

## Tech Stack & Tools
- **Language**: Python 3.10+
- **Data Handling**: `pandas`, `numpy`, `openpyxl`, `xlrd`
- **Machine Learning**: `scikit-learn` (K-Means, PCA, StandardScaler)
- **Plotting & Visualization**: `matplotlib`, `seaborn`
