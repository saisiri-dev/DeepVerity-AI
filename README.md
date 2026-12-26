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
| -------------- | -------- | ----------- | ---------- |
| E1 | Baseline Custom CNN Performance | Establish baseline detection performance | Completed |
| E2 | Training Behaviour and Overfitting Analysis | Analyze convergence and overfitting | Completed |
| E3 | Compression and Resizing Robustness | Evaluate compression and resizing effects | Completed |
| E4 | Blur and Noise Robustness | Evaluate blur and noise effects | Completed |
| E5 | Data Augmentation Impact | Study augmentation effects on generalization | Completed |
| E6 | CNN Ablation Study | Examine selected architectural components | Completed |
| E7 | False-Positive and False-Negative Analysis | Analyze classification errors | Completed |
| E8 | Confidence Score Analysis | Study raw confidence score behavior | Completed |

All eight core experiments have been conducted and their findings are documented in the V1 results synthesis report.
Completion of the experiments does not imply that the model achieved reliable detection performance.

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

The held-out test split was evaluated using the threshold selected on the validation set, with a fixed threshold of 0.5 also used for comparison. The V1 evaluation did not establish convincing discriminative performance for the Custom CNN.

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

### Current GitHub Repository

```text
DeepVerity-AI/
├── README.md
├── DeepVerity_AI_V1_Results_Synthesis.md
├── 00_Colab_Master_Notebook_20_Cells.ipynb
├── docs/
│   └── dataset_preparation.md
└── .gitignore
```

The repository currently contains the project overview, Colab master notebook,
dataset preparation documentation, and the V1 experimental results synthesis report.

### Planned Organization

The following structure represents the intended organization as the project evolves:

```text
DeepVerity-AI/
├── src/
│   ├── data/
│   ├── models/
│   ├── training/
│   └── evaluation/
├── experiments/
│   ├── E1/
│   ├── E2/
│   ├── E3/
│   ├── E4/
│   ├── E5/
│   ├── E6/
│   ├── E7/
│   └── E8/
└── reports/
    ├── dataset_audits/
    └── experiment_results/
```

These directories are planned and are not represented as existing repository contents.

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

**Current Phase: V1 Experimental Results Analysis and Documentation Completed**

### V1 — Completed

- Dataset preparation and manifest integrity validation.
- Source-group-aware train, validation, and test split verification.
- Cross-split source-group overlap audit.
- Custom CNN implementation and architecture validation.
- Model parameter count and forward-pass validation.
- Corrected manifest read-back and DataLoader compatibility checks.
- E1 baseline training and evaluation.
- Completion of all eight core experiments (E1–E8).
- Controlled compression, resizing, blur, noise, and augmentation experiments.
- CNN ablation analysis.
- False-positive and false-negative analysis.
- Raw confidence-score analysis.
- V1 results synthesis and documentation.

### V1 Research Outcome

The V1 Custom CNN did not demonstrate convincing discrimination between authentic and manipulated images on the held-out test split.

At the validation-selected threshold of 0.82, the baseline achieved:

- Accuracy: 23.57%
- Balanced accuracy: 49.82%
- Recall: 6.07%
- Specificity: 93.57%
- ROC-AUC: 0.5187

At a fixed threshold of 0.50, the baseline predicted every test sample as manipulated, yielding 80% accuracy but 50% balanced accuracy. This demonstrates why accuracy must be interpreted in the context of the class imbalance.

The experiments are documented as empirical findings. Completion of V1 does not imply successful or reliable detection.

### Next Phases

- **V2:** Compare the Custom CNN with ResNet18 and EfficientNet-B0.
- **V3:** Develop and evaluate a separate prediction-error-risk/reliability estimator.

Detailed experiment-level findings are documented in
`DeepVerity_AI_V1_Results_Synthesis.md`.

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

## V1 Experimental Results

### Experiment Status

- V1 Custom CNN baseline and experiments E1–E8 completed.
- Dataset: FaceForensics++ C23 prepared image dataset.
- Total dataset images: 4,500.
- Training images: 3,100.
- Validation images: 700.
- Testing images: 700.
- Input resolution: 128 × 128 RGB.
- Dataset splitting was performed using source groups to reduce leakage risk.
- No source-group overlap was detected across the train, validation, and test splits.

### Test Evaluation Summary

The E1 baseline showed limited discriminative performance on the held-out test set. It was evaluated using both the validation-selected threshold (0.82) and the fixed threshold (0.50).

| Metric | Selected threshold (0.82) | Fixed threshold (0.50) |
|---|---:|---:|
| Accuracy | 0.2357 | 0.8000 |
| Balanced Accuracy | 0.4982 | 0.5000 |
| Manipulated Recall | 0.0607 | 1.0000 |
| Specificity | 0.9357 | 0.0000 |
| ROC-AUC | 0.5187 | 0.5187 |

At the fixed threshold of 0.50, the model predicted every test image as manipulated. The resulting 80% accuracy reflects the dataset's class distribution rather than meaningful discrimination.

At the selected threshold of 0.82, manipulated-image recall was very low (0.0607), while specificity was 0.9357. Balanced accuracy of approximately 0.50 and ROC-AUC of 0.5187 indicate near-chance discrimination.

The test set contains 20% authentic images and 80% manipulated images. Average Precision (0.8090) must also be interpreted in the context of this class imbalance and does not, by itself, establish strong detector performance.

**Conclusion:** E1 is a diagnostic baseline, not a reliable facial manipulation detector. Threshold adjustment alone did not resolve the underlying discrimination problem.

### E1–E8 Experimental Findings

- **E1 – Baseline:** The model did not demonstrate convincing discrimination between authentic and manipulated images.
- **E2 – Training and Early Stopping:** The best validation checkpoint was selected at epoch 7; performance did not establish reliable discrimination.
- **E3 – Compression and Resizing:** Image-quality changes affected the false-positive and false-negative balance, but did not demonstrate a convincing improvement in discrimination.
- **E4 – Blur and Noise:** Strong blur reduced false negatives while increasing false positives. Noise showed limited effect.
- **E5 – Augmentation:** Augmentation did not demonstrate a proven improvement in performance.
- **E6 – Ablation Study:** Ablation results did not show convincing performance improvements.
- **E7 – Error Analysis:** False negatives were a major error category. Per-manipulation and per-video analyses were exploratory.
- **E8 – Confidence and Calibration Analysis:** No predictions met the selected confidence threshold of 0.90. Raw model scores were not established as calibrated probabilities.

### Research Interpretation

The completed V1 experiments do not establish that the custom CNN is a reliable facial manipulation detector.
The results are treated as empirical findings rather than successful-performance claims.

The V1 findings provide the basis for future comparison with ResNet18 and EfficientNet-B0 in V2, and for the separate prediction reliability assessment planned in V3.

Detailed experimental results and interpretation are documented in:
`DeepVerity_AI_V1_Results_Synthesis.md`

---

## Dataset Integrity Audit — Corrected Manifest (2026-12-26)

The corrected FaceForensics++ C23 prepared manifest was audited for
identifier uniqueness, duplicate records, source-group split leakage,
and image-file availability.

- **Dataset size:** 4,500 images (3,100 train, 700 validation, 700 test).
- **Sample IDs:** 4,500 unique IDs in the corrected manifest.
- **Image paths:** 4,500 unique paths; no missing files.
- **Video-frame duplicates:** None found using
  `(split, video_id, method, frame_index)`.
- **Source-group split leakage:** None detected across 45 source groups.
- **Class distribution:** 900 authentic (label 0) and 3,600 manipulated
  (label 1), consistently distributed across the splits.

The 638 repeated group-key groups each consist of two distinct
directional video records with distinct video IDs, sample IDs, and image
paths. They are not duplicate image paths and were retained.

The original and corrected manifests were identical in row order and
all non-ID metadata. The corrected manifest resolves the sample-ID
uniqueness issue.

These results describe the integrity checks performed; they do not
prove the absence of every possible dataset bias or leakage source.
