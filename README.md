# FireScope: Multimodal Wildfire Intelligence

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Databricks](https://img.shields.io/badge/Databricks-Lakehouse-red)
![Computer Vision](https://img.shields.io/badge/CV-Semantic%20Segmentation-orange)
![MLflow](https://img.shields.io/badge/MLOps-MLflow-blue)
![Tableau](https://img.shields.io/badge/BI-Tableau-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

---

## 1. Project Overview

FireScope is a cloud-based wildfire intelligence platform integrating
satellite imagery, statistical modelling, geospatial analytics and
classical machine learning.

The project combines two complementary satellite datasets to develop
a computer vision pipeline for smoke segmentation and a predictive
analytics pipeline for fire intensity classification.

Using Databricks, MLflow and Tableau, FireScope connects cloud data
engineering, machine learning and interactive business intelligence
within a reproducible analytical workflow.

---

## 2. Problem Statement

Wildfires pose significant challenges to environmental monitoring,
emergency response and resource allocation.

Although satellite systems continuously collect observations of
active fires and smoke plumes, these observations are often
analysed independently, limiting the ability to derive integrated
spatial and statistical insights.

Traditional fire monitoring approaches primarily focus on
identifying active fire locations. However, understanding the
geographical distribution of smoke, historical fire activity and
fire intensity requires a combination of visual intelligence,
statistical analysis and machine learning.

FireScope addresses this challenge by developing a unified
analytical platform that transforms raw satellite observations
into interpretable geospatial intelligence.

### Research Questions

- Can computer vision identify wildfire smoke at pixel-level resolution?
- Can classical ML models classify fire intensity using historical,
  geographical and temporal features?
- What spatial and statistical patterns characterise wildfire activity?
- How can satellite-derived observations be translated into
  interactive decision-support insights?

---

## 3. Target Users

| Target User | Application |
|---|---|
| Environmental Agencies | Monitoring regional wildfire activity |
| Wildfire Researchers | Analysing spatial and temporal fire patterns |
| Emergency Management Analysts | Supporting situational awareness |
| Satellite Monitoring Teams | Identifying and analysing smoke plumes |
| Environmental Data Scientists | Evaluating predictive models and satellite-derived features |

---

## 4. Project Impact

FireScope aims to demonstrate how satellite observations can be
transformed into actionable environmental intelligence.

### Environmental Monitoring
- Identify geographical concentrations of active fire detections.
- Analyse seasonal and regional wildfire patterns.
- Quantify smoke coverage through semantic segmentation.

### Decision Support
- Visualise regional fire intensity distributions.
- Identify historically high-activity geographical areas.
- Support prioritisation of further investigation and monitoring.

### Machine Learning
- Evaluate classical ML models for fire intensity classification.
- Extract interpretable visual and geospatial features.
- Investigate relationships between geographical, temporal
  and fire intensity characteristics.

### Cloud Analytics
- Develop reproducible cloud-based data pipelines.
- Enable scalable data processing and model experimentation.
- Deliver interactive analytical insights through business intelligence.

The platform is intended as a research and analytical
decision-support prototype rather than an operational
emergency warning system.

---

## 5. Project Objectives

- Detect wildfire smoke using semantic segmentation.
- Perform statistical and geospatial analysis of wildfire activity.
- Classify fire intensity using classical machine learning.
- Integrate satellite-derived observations through spatial analysis.
- Build cloud-based data pipelines using Databricks.
- Track model experiments and evaluation using MLflow.
- Develop an interactive Tableau intelligence dashboard.

---

## 6. Datasets

### Dataset 1: SmokeViz

Satellite imagery and pixel-level smoke annotations for
computer vision modelling.

**Features:**
- RGB satellite imagery
- Smoke segmentation masks
- Smoke density annotations
- Image acquisition metadata

**Purpose:** Semantic segmentation and visual feature extraction.

Source: [SmokeViz](https://github.com/reykoki/SmokeViz)

### Dataset 2: NASA FIRMS

Historical satellite-derived active fire and thermal anomaly
observations.

**Features:**
- Latitude and longitude
- Acquisition date and time
- Fire radiative power (FRP)
- Brightness temperature
- Detection confidence
- Satellite and instrument information

**Purpose:** Statistical analysis, geospatial analytics and
fire intensity classification.

Source: [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/download/)

### Geographical Scope

California, USA.

A geographically restricted subset of both datasets will be
used to maintain computational feasibility.

---

## 7. System Architecture

```mermaid
flowchart TD
    A[SmokeViz] --> C[Databricks Lakehouse]
    B[NASA FIRMS] --> C

    C --> D[Bronze - Raw Data]
    D --> E[Silver - Cleaned Data]
    E --> F[Gold - Feature Tables]

    F --> G[U-Net Smoke Segmentation]
    F --> H[Statistical and Spatial Analysis]

    H --> I[Classical ML Classification]
    G --> J[Visual Feature Extraction]

    J --> K[Geospatial Intelligence]
    I --> K

    G --> L[MLflow]
    I --> L

    K --> M[Tableau Dashboard]
    L --> M
```

---

## 8. Computer Vision

### Satellite Smoke Segmentation

A semantic segmentation model will identify smoke regions
within satellite imagery at pixel-level resolution.

Unlike conventional image classification, semantic segmentation
provides spatial information about the extent and distribution
of smoke.

### Model Architecture

| Component | Technology |
|---|---|
| Architecture | U-Net |
| Encoder | ResNet18 |
| Framework | PyTorch |
| Learning | Transfer Learning |
| Loss | Binary Cross-Entropy + Dice Loss |
| Tracking | MLflow |

### Image Preprocessing

- Image normalisation
- Image resizing
- Binary mask generation
- Data augmentation
- Class imbalance handling
- Event-based dataset splitting

### Visual Feature Extraction

- Smoke-covered area
- Smoke coverage percentage
- Spatial distribution of smoke
- Predicted segmentation masks

### Evaluation Metrics

- Intersection over Union (IoU)
- Dice coefficient
- Precision
- Recall
- F1-score

### Expected Outputs

- Original satellite image
- Ground-truth segmentation mask
- Predicted segmentation mask
- Smoke segmentation overlay
- Estimated smoke coverage percentage

---

## 9. Statistical and Geospatial Analytics

Historical fire observations will be analysed to identify
spatial, temporal and intensity-related patterns.

### Exploratory Data Analysis

- Seasonal wildfire activity
- Monthly fire detection frequency
- Regional fire intensity distribution
- Daytime versus nighttime detections
- Fire radiative power distribution
- Geographical hotspot concentration

### Statistical Modelling

- Descriptive statistics
- Pearson and Spearman correlation
- Hypothesis testing
- Distribution analysis
- Feature selection
- Regional intensity comparisons

### Geospatial Analytics

- Geographical grid aggregation
- Spatial hotspot analysis
- DBSCAN clustering
- Regional fire activity mapping

---

## 10. Classical Machine Learning

### Fire Intensity Classification

The objective is to classify observed fire detections into
low, medium and high intensity categories.

Intensity categories will be defined using training-set
fire radiative power (FRP) thresholds.

### Feature Engineering

- Latitude and longitude
- Month and day of year
- Day/night indicator
- Historical regional detection frequency
- Historical regional FRP statistics
- Spatial hotspot density

Current FRP and other target-defining measurements will be
excluded from model predictors to prevent target leakage.

Historical features will use only observations available
before the prediction timestamp.

### Model Benchmarking

| Model | Purpose |
|---|---|
| Logistic Regression | Interpretable baseline |
| Random Forest | Nonlinear relationship modelling |
| XGBoost | Gradient boosting benchmark |

### Evaluation Metrics

- Macro F1-score
- Balanced accuracy
- Precision
- Recall
- Confusion matrix

### Validation Strategy

- Temporal holdout validation
- Training-only feature transformations
- Class imbalance assessment
- Historical feature construction

### Explainable Machine Learning

SHAP will be used to investigate:

- Global feature importance
- Individual prediction explanations
- Geographical feature contributions
- Temporal and historical feature contributions

---

## 11. Multimodal Intelligence

Satellite-derived smoke features and historical fire
observations will be aligned using geographical coordinates
and acquisition timestamps where available.

The integration will support:

- Smoke and fire hotspot visualisation
- Spatial comparison of smoke and fire detections
- Regional wildfire activity analysis
- Joint visual and statistical intelligence

Computer vision and tabular models will be evaluated
independently to maintain methodological reliability.

---

## 12. Cloud Data Engineering

The data pipeline will be implemented using Databricks
Free Edition and Delta Lake.

### Medallion Architecture

#### Bronze Layer — Raw Data
- Raw FIRMS observations
- Satellite image metadata
- Source data preservation

#### Silver Layer — Processed Data
- Data cleaning
- Timestamp standardisation
- Coordinate validation
- Duplicate removal
- Spatial alignment

#### Gold Layer — Analytical Data
- Engineered features
- Aggregated geographical observations
- Model-ready datasets
- Dashboard-ready tables

### Technologies

- Databricks
- PySpark
- Spark SQL
- Delta Lake
- Python

---

## 13. MLOps

MLflow will support reproducible experimentation and
model lifecycle tracking.

### Implementation

- Experiment tracking
- Hyperparameter logging
- Evaluation metric logging
- Model artifact storage
- Model versioning
- Batch inference
- Data quality validation

---

## 14. Business Intelligence

An interactive Tableau Public dashboard will communicate
wildfire observations and model outputs.

### Wildfire Overview
- Geospatial fire detection map
- Monthly activity trends
- Regional intensity distribution
- Fire radiative power analysis

### Computer Vision Insights
- Satellite imagery
- Smoke segmentation overlays
- Smoke coverage statistics
- Segmentation performance

### Model Intelligence
- Model benchmarking
- Feature importance
- Classification performance
- Observed versus predicted intensity

---

## 15. Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python, SQL |
| Cloud | Databricks Free Edition |
| Data Engineering | PySpark, Delta Lake |
| Statistical Modelling | SciPy, Statsmodels |
| Classical ML | Scikit-learn, XGBoost |
| Computer Vision | PyTorch, U-Net, ResNet18 |
| Geospatial Analytics | GeoPandas, DBSCAN |
| Explainable AI | SHAP |
| MLOps | MLflow |
| Business Intelligence | Tableau Public |
| Version Control | Git, GitHub |

---

## 16. Repository Structure

```text
firescope/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── configs/
│   └── config.yaml
│
├── data/
│   └── samples/
│
├── notebooks/
│   ├── 01_data_ingestion.ipynb
│   ├── 02_statistical_analysis.ipynb
│   ├── 03_geospatial_analysis.ipynb
│   ├── 04_smoke_segmentation.ipynb
│   ├── 05_feature_engineering.ipynb
│   └── 06_ml_benchmarking.ipynb
│
├── src/
│   ├── ingestion/
│   ├── preprocessing/
│   ├── computer_vision/
│   ├── features/
│   ├── models/
│   └── evaluation/
│
├── pipelines/
│   ├── data_pipeline.py
│   ├── training_pipeline.py
│   └── inference_pipeline.py
│
├── dashboards/
│   └── screenshots/
│
├── artifacts/
│   └── figures/
│
└── tests/
```

---

## 17. Model Results

### Computer Vision

| Model | IoU | Dice | Precision | Recall |
|---|---|---|---|---|
| U-Net + ResNet18 | TBD | TBD | TBD | TBD |

### Classical Machine Learning

| Model | Macro F1 | Balanced Accuracy |
|---|---|---|
| Logistic Regression | TBD | TBD |
| Random Forest | TBD | TBD |
| XGBoost | TBD | TBD |

Results will be updated following model training
and independent evaluation.

---

## 18. Implementation Roadmap

- [ ] Databricks workspace configuration
- [ ] Dataset ingestion and validation
- [ ] Statistical and geospatial analysis
- [ ] U-Net smoke segmentation
- [ ] Feature engineering
- [ ] Classical ML benchmarking
- [ ] MLflow experiment tracking
- [ ] Geospatial data integration
- [ ] Tableau dashboard development
- [ ] Final documentation

---

## 19. Limitations

- Satellite detections are affected by observation frequency,
  cloud cover and sensor limitations.
- Smoke and active fire detections may differ in spatial
  and temporal resolution.
- Fire intensity classification does not represent
  future wildfire occurrence probability.
- Results are restricted to the selected geographical region.
- Cloud training is subject to free-tier compute limits.

---

## 20. Expected Deliverables

- Cloud-based wildfire data pipeline
- Satellite smoke segmentation model
- Statistical and geospatial analysis
- Classical ML classification benchmarks
- MLflow experiment tracking
- Interactive Tableau dashboard
- Reproducible GitHub repository

---

## 21. Disclaimer

FireScope is an independent educational and research project.

It is not an operational wildfire detection or emergency
warning system and should not be used for emergency
decision-making.

All datasets belong to their respective providers.

---

## 22. Author

**Disha Ghosh**

Data Science | Statistical Modelling | Machine Learning |
Computer Vision | Cloud Analytics

---

## 23. Project Timeline

**Project Status:** In Development

**Tentative Project Completion Date:** 31st December 2026

---

*From satellite observations to actionable wildfire intelligence.*
