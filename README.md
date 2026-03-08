# 3D Cattle Weight Estimation

## Overview

This project estimates the **body weight of cattle using 3D point cloud data**. By analyzing the geometric structure of the cow’s body, the system computes measurements such as **body volume and body dimensions**, which are then used to estimate cattle weight.

Traditional livestock weighing requires physical scales, which can be expensive and stressful for animals. This project demonstrates a **computer vision–based alternative** that estimates weight automatically using 3D data.

---

## Key Features

* Processing and analysis of **3D point cloud data**
* **DBSCAN clustering** to isolate the cow body from background noise
* **Ground removal** for clean body point extraction
* **Convex Hull–based volume estimation**
* **PCA alignment** for extracting body measurements
* **Random Forest regression** for machine learning–based weight prediction
* Fusion of geometric and machine learning estimates for improved accuracy

---

## Project Pipeline

```
Raw Point Cloud
        ↓
DBSCAN Clustering
        ↓
Cow Body Extraction
        ↓
Ground Removal
        ↓
Clean Cow Point Cloud
        ↓
        ├──────── Geometric Branch ────────┐
        ↓                                  ↓
    Convex Hull                      PCA Alignment
        ↓                                  ↓
    Volume Estimation              Mid-body Slice Extraction
        ↓                                  ↓
Density-based Weight            3D Measurement Extraction
        ↓                                  ↓
Weight Estimate (~374 kg)       Random Forest Regression
                                             ↓
                                   Weight Estimate (~357 kg)
                                             ↓
                               Fusion of Both Estimates
                                             ↓
                           Final Estimated Weight (~366 kg)
```

---

## Methodology

### 1. Point Cloud Processing

* Remove noise and background using **DBSCAN clustering**
* Extract the cow body from the scene
* Remove ground plane points

### 2. Geometric Weight Estimation

* Apply **Convex Hull** to approximate the body surface
* Estimate body **volume**
* Convert volume to weight using density-based estimation

### 3. Measurement-Based Weight Estimation

* Align point cloud using **Principal Component Analysis (PCA)**
* Extract mid-body slices and body measurements
* Use **Random Forest regression** to predict weight

### 4. Fusion of Estimates

The final weight estimate is obtained by combining:

* geometric estimation
* machine learning prediction

---

## Applications

* Precision livestock farming
* Automated cattle monitoring
* Health and growth tracking
* Smart agriculture systems

---

## Technologies Used

* Python
* NumPy
* SciPy
* Open3D / 3D point cloud processing
* Scikit-learn
* Matplotlib

---

## Project Structure

```
3d-cattle-weight-estimation
│
├── cattle_weight_estimation.ipynb
├── sample_point_cloud_data/
├── README.md
└── requirements.txt
```

---

## Future Improvements

* Use **depth cameras or LiDAR sensors** for real-time data collection
* Improve accuracy with **deep learning–based regression models**
* Extend the system to support **multiple cattle detection**

---

## Author

**Bhavana Shree N**
B.E. Artificial Intelligence & Data Science
