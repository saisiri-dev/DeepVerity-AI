# DeepVerity AI

### A Deep Learning Approach for Still-Image Facial Manipulation Detection and Prediction Reliability Analysis

**AI-Powered Facial Manipulation Detection • Deep Learning • Reliability Analysis**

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

The current prepared dataset subset uses five categories:

| **Category** | **Description** |
| ------------ | --------------- |
| Original | Authentic facial images |
| Deepfakes | Face manipulation category |
| Face2Face | Face manipulation category |
| FaceShifter | Face manipulation category |
| FaceSwap | Face manipulation category |

### Current Dataset Preparation Status

- 45 source groups selected for the prepared dataset workflow.
- 450 videos included in the selected dataset subset.
- 10 uniformly sampled frames per video.
- 4,500 prepared images.
- Image paths verified to exist.
- Authentic and manipulated labels validated.
- Source-group-aware train, validation, and test split verified.
- Cross-split source-group leakage: 0.
- Original manifest preserved.
- A corrected manifest copy created after duplicate `sample_id` values were identified in the original manifest.
- Corrected manifest read-back validation completed successfully.
- Corrected manifest compatibility validated with the existing dataset and DataLoader functions.

### Manifest Integrity Validation

During manifest integrity checking, duplicate `sample_id` values were identified in the original manifest. The duplicated IDs corresponded to different manipulation variants and image paths.

A corrected manifest copy was generated using `video_id` and `frame_index` to establish unique sample identifiers.

**Corrected manifest:**

`datasets/FaceForensics++/prepared_compat/manifest_corrected.csv`

| Validation | Result |
| ---------- | ------ |
| Total rows | 4,500 |
| Unique sample IDs | 4,500 |
| Duplicate sample IDs | 0 |
| Unique image paths | 4,500 |
| Missing image paths | 0 |
| Other manifest metadata preserved | Yes |
| Original manifest modified | No |

The corrected manifest was validated by:

- Reading the saved corrected manifest back from Drive.
- Comparing its non-ID columns with the original manifest.
- Testing the existing `load_manifest()` function using a temporary test directory.
- Testing `FaceDataset` compatibility for all three splits.
- Testing the actual `build_loaders()` function with the corrected manifest in memory.

The original `manifest.csv` remains unchanged. The corrected manifest has not yet been permanently integrated into the main experiment pipeline.

### Dataset Split

| **Split** | **Authentic** | **Manipulated** | **Total** |
| ---------- | ------------: | --------------: | --------: |
| Training | 620 | 2,480 | 3,100 |
| Validation | 140 | 560 | 700 |
| Test | 140 | 560 | 700 |
| **Total** | **900** | **3,600** | **4,500** |

Each split contains 20% authentic and 80% manipulated samples. This class imbalance will be considered during model evaluation and result interpretation.

The prepared image dataset and manifest are maintained separately in Google Drive to avoid committing large dataset files to GitHub.

## 🧪 Experimental Framework

V1 contains exactly eight core experiments:

| **Experiment** | **Name** | **Purpose** | **Status** |
| -------------- | ------------------------------------------- | -------------------------------------------- | -------------------- |
| E1 | Baseline Custom CNN Performance | Establish baseline detection performance | Pending GPU training |
| E2 | Training Behaviour and Overfitting Analysis | Analyze convergence and overfitting | Pending E1 |
| E3 | Compression and Resizing Robustness | Evaluate compression and resizing effects | Pending E1 |
| E4 | Blur and Noise Robustness | Evaluate blur and noise effects | Pending E1 |
| E5 | Data Augmentation Impact | Study augmentation effects on generalization | Pending |
| E6 | CNN Ablation Study | Examine selected architectural components | Pending |
| E7 | False-Positive and False-Negative Analysis | Analyze classification errors | Pending E1 |
| E8 | Confidence Score Analysis | Study raw confidence score behavior | Pending E1 |

All experiment hypotheses are expectations to be tested and are not treated as results.

### E1 — Baseline Custom CNN Configuration

The E1 baseline establishes the reference model for the V1 experimental framework.

| **Parameter** | **Configuration** |
| ----------------------- | ---------------------------- |
| Model | CustomCNN |
| Framework | PyTorch |
| Input resolution | 128 × 128 |
| Input channels | 3 |
| Convolutional blocks | 4 |
| Channels | 32, 64, 128, 256 |
| Hidden layer | 128 units |
| Dropout | 0.5 |
| Trainable parameters | 421,921 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Weight decay | 0.0001 |
| Batch size | 64 |
| Maximum epochs | 30 |
| Scheduler | ReduceLROnPlateau |
| Early stopping patience | 7 |
| Monitored metric | Validation loss |
| Training augmentation | None |
| Random seed | 42 |
| Threshold selection | Validation balanced accuracy |

The held-out test split will be evaluated using the selected validation threshold. A fixed threshold of 0.5 will also be used for comparison.

## 🛠️ Technology Stack

| **Technology** | **Purpose** |
| -------------- | ------------------------------------- |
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
└── requirements.txt
```

The structure represents the planned organization. Directories and files will be added as implementation progresses.

## 📊 Evaluation Metrics

The V1 framework is planned to evaluate detection performance using:

- Accuracy
- Balanced accuracy
- Precision
- Recall
- F1-score
- Specificity
- False-positive rate (FPR)
- False-negative rate (FNR)
- ROC-AUC
- Average precision
- Confusion matrix
- Prediction confidence
- False-positive and false-negative analysis

Reliability assessment metrics will be specified as the V3 methodology is finalized.

## 🔬 Research Focus

DeepVerity AI focuses on the following research themes:

- Still-image facial manipulation detection
- Deep learning-based image classification
- Robustness under image-quality changes
- Leakage-aware evaluation
- Prediction confidence analysis
- Prediction reliability assessment

## 🚧 Project Status

**Current Phase: V1 Implementation and Pre-Training Validation**

### Completed

- Dataset preparation and manifest validation.
- Image path integrity verification.
- Source-group-aware train, validation, and test split verification.
- Cross-split leakage validation.
- Custom CNN implementation and architecture validation.
- Model parameter count verification.
- Model forward-pass validation.
- E1 training configuration audit.
- Checkpoint and output-directory safety audit.
- Identification of duplicate sample IDs in the original manifest.
- Creation and read-back validation of a corrected manifest copy.
- Validation of corrected manifest compatibility with `load_manifest()`.
- `FaceDataset` compatibility checks for train, validation, and test splits.
- `build_loaders()` compatibility checks for all three splits.
- First-batch tensor shape and label checks for train, validation, and test loaders.

### In Progress / Pending

- Safe integration of the corrected manifest into the main experiment pipeline.
- E1 baseline training and evaluation.
- E2–E8 controlled experiments.
- Experiment metrics, plots, and research analysis.
- Final conclusions and documentation.

**Current training status:** E1 real research training has not started. The current Google Colab runtime is CPU-only because the T4 GPU usage limit has been reached. GPU-based E1 training is pending GPU availability.

No synthetic smoke-test outputs are reported as research results.

The corrected manifest has been tested in memory through the existing loader functions. The original manifest remains unchanged.

This repository is under active research and development. Experimental results and conclusions will be added after implementation and evaluation.

## 👥 Team

DeepVerity AI is being developed collaboratively.

Team member profiles and contributions will be added as collaborators are finalized.

## 📌 Disclaimer

This project is intended for academic research and educational purposes. Detection predictions should not be treated as definitive proof that an image is authentic or manipulated.

## 📜 License

A license will be added once the project licensing decision is finalized.

<p align="center">
  <strong>DeepVerity AI — Towards More Reliable Facial Manipulation Detection</strong>
</p>
