# 🔬 Graphi-Mesh: Circular Mesh-based Graph Descriptor for Efficient Object Classification and Medical Image Analysis

> **Project Status:** Research Completed | Manuscript Completed (Not Yet Submitted)

## 📖 Overview

Graphi-Mesh is a novel graph-based framework for image representation, structural feature extraction, and object classification. The proposed **Circular Mesh-based Graph Descriptor (CGD)** transforms segmented image objects into weighted graph representations using the proposed **Circular Mesh Vertex Labeling (CVL)** algorithm.

Unlike conventional graph representations, the proposed descriptor preserves both geometric and structural information, enabling efficient graph analysis while maintaining the original shape of the reconstructed graph. The framework supports extraction of rich graph-theoretic features for machine learning-based classification and has been successfully applied to biomedical imaging and computer vision tasks.

---

## 🏗️ System Architecture

<p align="center">
  <img src="CGD_architecture.png" alt="Circular Mesh-based Graph Descriptor Workflow" width="900"/>
</p>

**Figure 1.** Overall workflow of the proposed Circular Mesh-based Graph Descriptor (CGD) framework.

---

## ⚙️ Methodology

The Graphi-Mesh framework consists of the following stages:

1. Image acquisition
2. Image preprocessing
3. Object segmentation
4. Boundary extraction
5. Circular Mesh generation
6. Circular Mesh Vertex Labeling (CVL)
7. Automated graph generation
8. Circular Mesh-based graph representation
9. Structural feature extraction
10. Machine learning-based classification

The proposed graph representation converts image objects into weighted graph structures while preserving their spatial topology. A linked-list graph representation was developed to reduce storage complexity and enable efficient extraction of structural graph features.

---

## ✨ Key Contributions

- Developed a novel **Circular Mesh-based Graph Descriptor (CGD)** for graph representation.
- Proposed the **Circular Mesh Vertex Labeling (CVL)** algorithm for preserving spatial relationships between graph vertices.
- Designed an automated image-to-graph conversion framework.
- Introduced a shape-preserving weighted graph representation.
- Developed an efficient linked-list graph representation with reduced computational complexity.
- Derived over **110 structural graph features** from graph-theoretic properties.
- Applied the framework to both biomedical imaging and general computer vision problems.

---

## 🔍 Graph Features Extracted

The proposed descriptor supports extraction of numerous graph-based features, including:

- Graph characteristics
- Vertex degree
- Edge weights
- Breadth-First Search (BFS)
- Depth-First Search (DFS)
- Minimum Spanning Tree
- Shortest Path
- Bipartite Graph Features
- Degree Centrality
- Closeness Centrality
- Harmonic Centrality
- Betweenness Centrality

---

## 🩺 Applications

The proposed framework has been evaluated on multiple datasets, including:

- Breast DCE-MRI malignant lesion detection
- Alzheimer's disease diagnosis using structural MRI
- Fish species classification
- Leaf image classification

These experiments demonstrate the versatility of the proposed descriptor across both biomedical imaging and general object recognition tasks.

---

## 📊 Experimental Results

| Dataset | Classification Accuracy |
|----------|------------------------:|
| Fish Species Classification | **99.63%** |
| Alzheimer's Disease Diagnosis (MRI) | **99.33%** |
| Breast DCE-MRI Malignancy Detection | **99.23%** |
| Leaf Image Classification | **99.14%** |

---

## 🛠️ Technologies

- MATLAB
- Python
- Machine Learning
- Graph Theory
- Medical Image Analysis
- Computer Vision
- Digital Image Processing

---

## 🎯 Potential Applications

- Biomedical AI
- Medical Imaging
- Disease Diagnosis
- Healthcare Analytics
- Object Recognition
- Pattern Recognition
- Graph-based Machine Learning
- Explainable AI

---

## 📌 Project Note

This repository showcases the methodology and implementation developed as part of my research on graph-based image representation and medical image analysis. The associated research manuscript has been completed but has **not yet been submitted for publication**.

The code and documentation included here are intended to demonstrate the underlying methodology and technical contributions of the project.
