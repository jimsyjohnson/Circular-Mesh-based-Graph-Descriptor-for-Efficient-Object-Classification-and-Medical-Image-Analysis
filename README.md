## 🔬 Research Project
# Circular Mesh based Graph Descriptor for Efficient Object Classification and Medical Image Analysis
Graphi-Mesh: Circular Mesh-based Graph Descriptor for Efficient Object Classification and Medical Image Analysis

Developed a novel Circular Mesh-based Graph Descriptor (CGD) for graph representation, feature extraction, and object classification. The proposed framework converts images into weighted graph representations using Circular Mesh Vertex Labeling (CVL), preserving structural information while enabling efficient graph analysis.

**Key Contributions**
- Designed an automated image-to-graph conversion framework.
- Developed the Circular Mesh Vertex Labeling (CVL) algorithm.
- Proposed a compact graph descriptor preserving object shape during reconstruction.
- Extracted graph-theoretic features including:
  - Graph characteristics
  - Shortest paths
  - Spanning trees
  - Bipartite graph properties
  - Centrality measures
- Applied the framework to multiple biomedical and computer vision tasks.

- ## Methodology

The proposed Circular Mesh-based Graph Descriptor (CGD) framework transforms images into graph representations through automated preprocessing, segmentation, boundary extraction, graph generation, structural feature extraction, and classification.

<p align="center">
  <img src="CGD_architecture.png" alt="Circular Mesh-based Graph Descriptor Workflow" width="900"/>
</p>

**Figure 1.** Overall workflow of the proposed Circular Mesh-based Graph Descriptor (CGD) framework.
### Workflow

The proposed framework consists of the following stages:

1. Image acquisition and preprocessing.
2. Object segmentation and boundary extraction.
3. Circular Mesh generation using Circular Mesh Vertex Labeling (CVL).
4. Automated graph construction and descriptor generation.
5. Structural feature extraction using graph-theoretic measures.
6. Machine learning-based object classification.

The framework was evaluated on multiple datasets, including breast DCE-MRI, Alzheimer's structural MRI, fish species, and leaf image datasets.
**Applications**
- Breast DCE-MRI malignant lesion detection
- Alzheimer's disease diagnosis using structural MRI
- Fish species classification
- Leaf image classification

**Technologies**
MATLAB • Python • Machine Learning • Graph Theory • Medical Imaging • Computer Vision • Image Processing
