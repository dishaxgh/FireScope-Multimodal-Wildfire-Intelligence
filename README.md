# FireScope: Multimodal Wildfire Intelligence
![Python](https://img.shields.io/badge/Python-3.11-blue)
![Databricks](https://img.shields.io/badge/Databricks-Lakehouse-red)
![Machine Learning](https://img.shields.io/badge/ML-LightGBM%20%7C%20Random%20Forest-green)
![Computer Vision](https://img.shields.io/badge/CV-U--Net%20%7C%20ResNet34-orange)
![MLflow](https://img.shields.io/badge/MLOps-MLflow-blue)
![Delta Lake](https://img.shields.io/badge/Storage-Delta%20Lake-blue)
![Unity Catalog](https://img.shields.io/badge/Governance-Unity%20Catalog-purple)
![Dashboard](https://img.shields.io/badge/BI-Databricks%20Dashboard-red)

## Project Overview

Wildfire monitoring extends beyond detecting active fires. Understanding
fire intensity, identifying smoke-affected regions, and analysing
historical patterns are essential for developing more comprehensive
wildfire intelligence systems. However, extracting meaningful insights
from large-scale satellite observations and imagery requires scalable
data processing and complementary machine learning techniques.

**FireScope** is an end-to-end, cloud-based wildfire intelligence
project built on Databricks. Using NASA FIRMS and NOAA SmokeViz
datasets, the project explores fire radiative power prediction and
smoke segmentation through machine learning and computer vision.

The project integrates data engineering, predictive modelling,
MLOps, and interactive visualisation within a unified cloud
architecture. It provides a reproducible foundation for researchers
and practitioners to explore satellite-based wildfire modelling,
evaluate complementary analytical approaches, and extend the pipeline
towards more advanced wildfire intelligence applications.

## Project Objectives

- Model fire radiative power using satellite-derived observations.
- Segment smoke regions using deep learning and satellite imagery.
- Establish a scalable and reproducible cloud-based ML pipeline.
- Translate model outputs into interpretable visual analytics.

## End-to-End Project Workflow

```mermaid
flowchart TD

    subgraph DS["1. Data Sources"]
        A["NASA FIRMS<br/>VIIRS Satellite Observations<br/>California | 2020–2023<br/>503,872 records"]
        B["NOAA SmokeViz<br/>Satellite Images and Masks<br/>2020–2023 | 1,500 image-mask pairs<br/>Light, Medium, Heavy Smoke"]
    end

    subgraph DE["2. Data Engineering | Databricks Lakehouse"]
        C["Bronze Layer<br/>Raw Data Ingestion<br/>Apache Spark + Delta Lake"]
        D["Silver Layer<br/>Data Validation and Cleaning<br/>Standardised Schema"]
        E["Gold Layer<br/>Aggregated Analytical Tables<br/>Monthly and Seasonal Fire Activity"]
        C --> D --> E
    end

    A --> C
    B --> C

    subgraph ML["3A. Machine Learning | Fire Radiative Power Prediction"]
        F["Feature Engineering<br/>Structured FIRMS Observations<br/>Log-transformed FRP Target"]
        G["Train and Test Split<br/>Shared Data Splits Across Models"]
        H["Random Forest Regressor"]
        I["LightGBM Regressor"]
        J["Model Evaluation<br/>Mean Absolute Error"]
        K["Best Model: LightGBM<br/>Test MAE: 5.0713 MW"]

        F --> G
        G --> H
        G --> I
        H --> J
        I --> J
        J --> K
    end

    subgraph CV["3B. Computer Vision | Smoke Segmentation"]
        L["Image and Mask Preparation<br/>256 x 256 x 3 Images<br/>1,500 Labelled Pairs"]
        M["Dataset Split<br/>Training: 1,050<br/>Validation: 225<br/>Testing: 225"]
        N["U-Net Architecture<br/>Pretrained ResNet34 Encoder<br/>Frozen Encoder + Trainable Decoder"]
        O["Model Training<br/>3 Epochs | Batch Size: 8<br/>Learning Rate: 0.0001<br/>BCEWithLogitsLoss"]
        P["Model Evaluation<br/>IoU: 0.4761<br/>Dice Score: 0.6451"]

        L --> M --> N --> O --> P
    end

    D --> F
    D --> L

    subgraph MO["4. MLOps | MLflow and Unity Catalog"]
        Q["Experiment Tracking<br/>Parameters, Metrics and Artifacts"]
        R["Model Registry<br/>Versioned Model Registration"]
        S["Batch Inference<br/>Registered Models"]
        T["Delta Tables<br/>Prediction Outputs"]

        Q --> R --> S --> T
    end

    K --> Q
    P --> Q

    subgraph VI["5. Visualisation and Intelligence"]
        U["Databricks Dashboard"]
        V["Historical Fire Activity"]
        W["Geographical Fire Distribution"]
        X["Seasonal and Monthly Trends"]
        Y["Model Prediction Insights"]

        U --> V
        U --> W
        U --> X
        U --> Y
    end

    E --> U
    T --> U

    classDef source fill:#e3f2fd,stroke:#1976d2,color:#111;
    classDef engineering fill:#fff3e0,stroke:#ef6c00,color:#111;
    classDef ml fill:#e8f5e9,stroke:#388e3c,color:#111;
    classDef cv fill:#f3e5f5,stroke:#8e24aa,color:#111;
    classDef ops fill:#e0f2f1,stroke:#00897b,color:#111;
    classDef viz fill:#fce4ec,stroke:#c2185b,color:#111;

    class A,B source;
    class C,D,E engineering;
    class F,G,H,I,J,K ml;
    class L,M,N,O,P cv;
    class Q,R,S,T ops;
    class U,V,W,X,Y viz;
```

### Workflow Summary

| Stage | Technologies | Output |
|---|---|---|
| Data Ingestion | Apache Spark, Databricks | Raw satellite observations and imagery |
| Data Engineering | Delta Lake, PySpark | Cleaned and aggregated datasets |
| Machine Learning | Random Forest, LightGBM | Fire radiative power predictions |
| Computer Vision | U-Net, ResNet34, PyTorch | Smoke segmentation masks |
| MLOps | MLflow, Unity Catalog | Registered models and batch predictions |
| Visualisation | Databricks Dashboard | Interactive wildfire intelligence |

### Architectural Design

FireScope follows a **multimodal architecture** with two independent
modelling pipelines. Structured satellite observations are used
for fire radiative power regression, while satellite imagery is
used for pixel-level smoke segmentation.

Both pipelines share a cloud-based data engineering and MLOps
infrastructure. The datasets are not directly joined at the
wildfire-event level, as a verified common event identifier is
not available.

The architecture provides a foundation for future spatiotemporal
data fusion and integrated wildfire intelligence research.

- **Production-Oriented ML:** Integrates experiment tracking, model
  registration, batch inference, and interactive visualisation into
  an end-to-end MLOps workflow.

- **Decision Support:** Presents historical wildfire patterns and
  model-generated insights through an interactive dashboard.
