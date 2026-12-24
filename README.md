# DeepVerity AI

### A Deep Learning Approach for Still-Image Facial Manipulation Detection and Prediction Reliability Analysis

<p align="center">
  <strong>AI-Powered Facial Manipulation Detection • Deep Learning • Reliability Analysis</strong>
</p>

---

## 📌 Overview

**DeepVerity AI** is a research-oriented deep learning project focused on detecting facial manipulations in still images and analyzing the reliability of the detector's predictions.

The project aims to build a facial manipulation detection framework that classifies images as authentic or manipulated, evaluates its behavior under different image-quality conditions, and investigates whether a model's predictions can be trusted.

Beyond classification accuracy, DeepVerity AI emphasizes controlled experimentation, data integrity, leakage-aware dataset splitting, and prediction reliability assessment.

## 🎯 Project Objectives

- Develop a custom Convolutional Neural Network (CNN) for still-image facial manipulation detection.
- Classify facial images into authentic and manipulated categories.
- Evaluate model performance under controlled image-quality variations.
- Analyze false positives, false negatives, and prediction confidence.
- Compare different deep learning architectures.
- Investigate prediction reliability through a separate prediction-error-risk estimator.
- Maintain reproducible experiments and carefully documented research workflows.

## 🧠 Research Roadmap

The project is organized into three planned versions.

### V1 — Custom CNN-Based Facial Manipulation Detection

The first version establishes the core detection framework.

**Planned components:**
- Custom CNN implementation using PyTorch.
- Dataset preparation and integrity validation.
- Leakage-aware source-pair-grouped train, validation, and test splitting.
- Image preprocessing and augmentation.
- Controlled image-quality experiments.
- Exactly eight core experiments (E1–E8).
- Performance evaluation using classification metrics.
- Analysis of confidence scores, false positives, and false negatives.

### V2 — Architecture Comparison

The second version extends V1 through comparative architecture evaluation.

**Architectures planned:**
- Custom CNN
- ResNet18
- EfficientNet-B0

The goal is to study differences in detection performance and generalization behavior.

### V3 — Prediction Reliability Assessment

The third version introduces a separate reliability assessment component.

It aims to estimate whether the detector's original prediction is likely to be incorrect, using reliability-related signals.

This component is intended to complement the primary detection model rather than replace it.

## 📂 Dataset

The primary dataset selected for the research is **FaceForensics++ (C23)**.

The current remote dataset preparation workflow uses five categories:

| Category | Description |
|---|---|
| Original | Authentic facial images |
| Deepfakes | Face manipulation category |
| Face2Face | Face manipulation category |
| FaceShifter | Face manipulation category |
| FaceSwap | Face manipulation category |

### Current Dataset Preparation Status

- 45 source pairs selected for the remote dataset workflow.
- 450 videos included in the selected dataset subset.
- 10 uniformly sampled frames per video.
- 4,500 extracted frames.
- Source-pair-grouped train, validation, and test split.
- Dataset manifest standardized.
- Image integrity and label validation completed.

The processed image dataset is maintained separately in Google Drive to avoid committing large dataset files to GitHub.

## 🧪 Experimental Framework

The planned experiments investigate the detector under controlled conditions, including:

- Image resizing
- Image compression
- Blur
- Noise
- Data augmentation
- Image integrity and preprocessing
- Detection performance and confidence behavior
- False-positive and false-negative analysis

The eight core experiments will be documented with their configurations, evaluation metrics, and results as they are completed.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| PyTorch | Deep learning framework |
| Google Colab | Development and experimentation |
| Google Drive | Dataset and experiment storage |
| Git & GitHub | Version control and collaboration |
| NumPy | Numerical operations |
| Pandas | Dataset manifests and analysis |
| OpenCV | Image and video processing |
| scikit-learn | Evaluation metrics and data utilities |

## 📁 Repository Structure

```text
DeepVerity-AI/
│
├── README.md
│
├── 00_Colab_Master_Notebook_20_Cells.ipynb
│
├── docs/
│   ├── project_overview.md
│   ├── research_roadmap.md
│   └── experiment_protocol.md
│
├── src/
│   ├── data/
│   ├── models/
│   ├── training/
│   └── evaluation/
│
├── experiments/
│   ├── E1/
│   ├── E2/
│   ├── E3/
│   ├── E4/
│   ├── E5/
│   ├── E6/
│   ├── E7/
│   └── E8/
│
├── reports/
│   ├── dataset_audits/
│   └── experiment_results/
│
└── requirements
The structure represents the planned organization. Directories will be added as implementation progresses.

📊 Evaluation Metrics

The framework is planned to evaluate detection performance using:

Accuracy

Precision

Recall

F1-score

Confusion matrix

Prediction confidence

False-positive and false-negative analysis

Reliability assessment metrics will be specified as the V3 methodology is finalized.

🔬 Research Focus

DeepVerity AI focuses on the following research themes:

Still-image facial manipulation detection

Deep learning-based image classification

Robustness under image-quality changes

Leakage-aware evaluation

Prediction confidence analysis

Prediction reliability assessment

🚧 Project Status

Current phase: Dataset preparation and validation completed; model implementation and controlled experiments are planned next.

This repository is under active research and development. Experimental results and conclusions will be added after implementation and evaluation.

👥 Team

DeepVerity AI is being developed collaboratively.

Team member profiles and contributions will be added as collaborators are finalized.

📌 Disclaimer

This project is intended for academic research and educational purposes. Detection predictions should not be treated as definitive proof that an image is authentic or manipulated.

📜 License

A license will be added once the project licensing decision is finalized.

<p align="center">
  <strong>DeepVerity AI — Towards More Reliable Facial Manipulation Detection</strong>
</p>
