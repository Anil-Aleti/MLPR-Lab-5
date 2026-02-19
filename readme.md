# Lab 5: Data Analysis & Machine Learning Study

## Project Overview

This project performs **face detection and clustering** on an image using computer vision and machine learning techniques.

The workflow includes:

- Detecting faces using Haar Cascade classifier
- Extracting color-based features (Hue & Saturation)
- Applying **K-Means clustering**
- Visualizing clusters in feature space
- Identifying similarity with a template image using distance metrics

The implementation is done using **OpenCV, NumPy, Matplotlib, and Scikit-learn**.

## Aim

The aim of this experiment is to:

- Detect human faces in an image.
- Extract meaningful color features (Hue & Saturation).
- Cluster faces based on these features.
- Compare a template face with detected faces using distance-based similarity.
- Understand how distance metrics help in classification tasks.

### Image Loading & Preprocessing

- The input image `Plaksha_Faculty.jpg` is loaded using OpenCV.
- Image is converted from **BGR → Grayscale** for face detection.
- Haar Cascade classifier is used to detect faces.

### Face Feature Extraction

For each detected face:

- Convert image to **HSV color space**
- Extract:
  - Mean Hue value
  - Mean Saturation value
- Store features for clustering

These features represent color characteristics of each detected face.

### K-Means Clustering

- Applied **KMeans (k = 2)** clustering on extracted HSV features.
- Faces are grouped into clusters based on similarity in hue and saturation.

### Visualization of Clusters

The detected faces are plotted in feature space:

- X-axis - Hue
- Y-axis - Saturation
- Different colors represent different clusters

### Cluster Visualization

![output0](output5.png)
![output1](output4.png)
![output2](output3.png)
![output3](output2.png)
![output4](output.png)

### Template Matching using Distance Metrics

- A template image (`Dr_Shashi_Tharoor.jpg`) is loaded.
- HSV features are extracted from the template face.
- Distance between template features and clustered faces is calculated.
- Closest face is identified using distance comparison.

### Computer Vision

- Haar Cascade Face Detection
- HSV Color Space Conversion

### Machine Learning

- K-Means Clustering
- Distance-Based Classification

### Distance Metrics

- Euclidean Distance
- Manhattan Distance
- Minkowski Distance
- Cosine Distance
- Hamming Distance
- Chebyshev Distance
- Mahalanobis Distance

## Key Findings

- HSV color features can be effectively used to differentiate faces.
- K-Means successfully grouped similar faces based on color properties.
- Distance metrics help in identifying the closest matching face to a template.
- Feature selection plays a crucial role in clustering performance.
