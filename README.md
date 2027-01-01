# DeepVerity AI

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/saisiri-dev/DeepVerity-AI/blob/main/00_Colab_Master_Notebook_20_Cells.ipynb)

### A Deep Learning Approach for Still-Image Facial Manipulation Detection and Prediction Reliability Analysis

**AI-Powered Facial Manipulation Detection • Deep Learning • Reliability Analysis**

---

## 📌 Overview

> **Reproducibility note:** The Colab notebook contains the legacy V1 guided workflow and supplementary dataset-audit cells. It is not a self-contained implementation of all three phases. The legacy V1 workflow expects a separate `DeepVerity_AI_V1_Complete_Project.zip` package (including `src/`, configuration, and dependency files) that is not currently tracked in this repository. The full V2 and V3 execution pipelines are also not included as runnable source code; their results are documented in the artifacts linked below. A fresh clone alone is therefore not sufficient to reproduce every experiment.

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

The project was organized into three experimental versions. V1 and V2 were completed, and V3 was conducted as an exploratory prediction-reliability study.

### V1 — Custom CNN-Based Facial Manipulation Detection

The first version establishes the core detection framework.

**Implemented and evaluated components:**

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

**Architectures evaluated:**

- Custom CNN
- ResNet18
- EfficientNet-B0

The comparison was completed under a standardized configuration. All three models exhibited majority-class prediction collapse; none was established as a successful detector.

### V3 — Prediction Reliability Assessment

The third version investigated a separate reliability assessment component. Controlled image-quality transformations were applied to sampled images, and detector-response features were evaluated as signals for estimating whether an original prediction was incorrect. The study is exploratory: it did not establish a dependable or production-ready reliability estimator.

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

The original `manifest.csv` was preserved during this particular compatibility check. This note describes that corrected-manifest workflow only; it should not be read as a statement that every later manifest audit used the same file or path. Dataset manifests and image files are stored outside GitHub, so the exact Drive copy and version must be checked before reproducing an audit.

### Dataset Split

| **Split** | **Authentic** | **Manipulated** | **Total** |
| ---------- | ------------: | --------------: | --------: |
| Training | 620 | 2,480 | 3,100 |
| Validation | 140 | 560 | 700 |
| Test | 140 | 560 | 700 |
| **Total** | **900** | **3,600** | **4,500** |

Each split contains 20% authentic and 80% manipulated samples. This class imbalance was considered during model evaluation and result interpretation.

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

**Configuration distinction:** This E1 table records the 128 × 128 configuration stated for that experiment. Other V1 preparation/evaluation records and the notebook's standalone model smoke test refer to 224 × 224 inputs. These are not to be treated as one identical run configuration; the resolution used for each archived experiment must be taken from its corresponding run record.

**Architecture-count distinction:** The E1 table records 421,921 parameters, the V2 comparison reports 421,570 for its Custom CNN, and the notebook smoke-test implementation reports 422,530. These counts refer to recorded model implementations/configurations that have not yet been reconciled to one canonical source definition. Do not quote them interchangeably or assume the model variants are identical.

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
├── .gitignore
├── 00_Colab_Master_Notebook_20_Cells.ipynb
├── DeepVerity_AI_V1_Results_Synthesis.md
├── docs/
│   └── dataset_preparation.md
├── reports/
│   └── DeepVerity_AI_Final_Academic_Report_Draft6.md
└── outputs/
    ├── V2_Architecture_Comparison/
    │   ├── logs/
    │   │   └── V2_training_config.json
    │   └── comparison/
    │       ├── V2_consolidated_architecture_comparison.csv
    │       └── V2_Final_Research_Conclusion.md
    └── V3_Prediction_Reliability/
        └── V3_Prediction_Reliability_Results.md
```

The current GitHub repository contains the project overview, Colab notebook, V1 experimental results synthesis, dataset preparation documentation, V2 architecture-comparison artifacts, V3 prediction-reliability results, and the academic report in Markdown. The Word-format submission draft is separate and is not stored in this repository. The notebook's saved execution outputs have been cleared; run the relevant cells in a configured Colab runtime to regenerate outputs.

### Planned Organization

The following structure is illustrative only and represents a possible future organization; these source-code directories are not currently present in the GitHub repository:

```text
DeepVerity-AI/
├── src/
│   ├── data/
│   ├── models/
│   ├── training/
│   └── evaluation/
└── experiments/
    ├── E1/
    ├── E2/
    ├── E3/
    ├── E4/
    ├── E5/
    ├── E6/
    ├── E7/
    └── E8/
```

These directories are planned and are not represented as existing repository contents.

## 📊 Evaluation Metrics

The V1 framework evaluated detection performance using:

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

V3 additionally examined Prediction Consistency (PC), Confidence Shift (CS), Feature Similarity (FS), and Quality Sensitivity (QS), alongside held-out ROC-AUC and balanced accuracy for the separate error-risk estimator.

## 🔬 Research Focus

DeepVerity AI focuses on the following research themes:

- Still-image facial manipulation detection
- Deep learning-based image classification
- Robustness under image-quality changes
- Leakage-aware evaluation
- Prediction confidence analysis
- Prediction reliability assessment

## 🚧 Project Status

**Current Phase: V1 and V2 completed; V3 exploratory prediction-reliability assessment completed**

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

### V2 — Completed

The Custom CNN, ResNet18, and EfficientNet-B0 were compared under a standardized configuration. All three models exhibited majority-class prediction collapse. Their 80% test accuracy reflected the 80% manipulated-class prevalence; balanced accuracy was 0.50 and ROC-AUC was approximately 0.50. No architecture was established as a successful detector.

### V3 — Exploratory Study Completed

V3 evaluated detector responses to controlled JPEG compression, blur, Gaussian noise, and resizing at three severity levels. The study used 50 sampled source images and generated 600 altered-image response records (12 variants per source image).

- The frozen detector's predicted class remained unchanged across the tested degradations (100% prediction consistency).
- Confidence changes were negligible and feature similarity remained approximately 1, indicating that the frozen detector's responses were largely insensitive to the tested transformations.
- Held-out reliability-estimator configurations did not demonstrate dependable discrimination, and adding dynamic response features did not establish a robust improvement on the held-out split.
- A supplementary repeated stratified 5-fold cross-validation analysis (10 repeats) produced a mean ROC-AUC of 0.6016 for the dynamic-feature configuration versus 0.5124 for confidence-only. Because the analysis used only 50 source images and repeated folds are correlated, this is exploratory evidence, not independent validation.

**Overall outcome:** the project completed its planned experimental phases, but neither the detector nor the separate reliability estimator was established as reliable or production-ready. The negative findings and limitations are retained explicitly rather than presenting the work as a successful detector.

Detailed V1 findings are documented in `DeepVerity_AI_V1_Results_Synthesis.md`; V2 comparison artifacts remain under `outputs/V2_Architecture_Comparison/`; the consolidated V3 results are available in [`outputs/V3_Prediction_Reliability/V3_Prediction_Reliability_Results.md`](outputs/V3_Prediction_Reliability/V3_Prediction_Reliability_Results.md); and the consolidated academic report Markdown draft is available at [`reports/DeepVerity_AI_Final_Academic_Report_Draft6.md`](reports/DeepVerity_AI_Final_Academic_Report_Draft6.md).

## 👥 Team

DeepVerity AI is being developed collaboratively.

Team member profiles and contributions will be added as collaborators are finalized.

## 📌 Disclaimer

This project is intended for academic research and educational purposes. Detection predictions should not be treated as definitive proof that an image is authentic or manipulated.

## 📜 License

A license has not yet been selected; repository reuse and redistribution should therefore be treated as subject to the authors' permission until a license is added.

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
- Input resolution: 224 × 224 RGB.
- Dataset splitting was performed using source groups to reduce leakage risk.
- No source-group overlap was detected across the train, validation, and test splits.

### Test Evaluation Summary

The baseline model showed limited discriminative performance on the held-out test set.

| Metric | Result |
|---|---:|
| Accuracy at selected threshold (0.82) | 0.2357 |
| Balanced Accuracy | 0.4982 |
| Recall | 0.0607 |
| Specificity | 0.9357 |
| ROC-AUC | 0.5187 |
| Average Precision | 0.8090 |

The dataset is imbalanced, with 20% authentic images and 80% manipulated images.
Therefore, accuracy and average precision must be interpreted in the context of class distribution.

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

The completed V1 experiments do not establish that the custom CNN is a reliable facial manipulation detector. The results are treated as empirical findings rather than successful-performance claims. V2 architecture comparison and the exploratory V3 prediction-reliability assessment have also been completed; their negative and limited findings are documented below.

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

---

## Additional Dataset Integrity Verification — 2026-12-27

A further integrity verification was performed on the prepared
FaceForensics++ C23 manifest at `prepared/ffpp_c23/manifest.csv`.

### Record Uniqueness and File Integrity

| Validation | Result |
|---|---:|
| Total manifest records | 4,500 |
| Unique video IDs | 450 |
| Duplicate `(video_id, frame_index)` records | 0 |
| Duplicate sample IDs | 0 |
| Missing image files | 0 |
| Unreadable image files | 0 |
| File integrity check | PASS |

### Method and Label Consistency

The expected binary label mapping was validated:

| Method | Label | Class |
|---|---:|---|
| original | 0 | Authentic |
| Deepfakes | 1 | Manipulated |
| Face2Face | 1 | Manipulated |
| FaceShifter | 1 | Manipulated |
| FaceSwap | 1 | Manipulated |

Each method contains 900 records. The dataset contains 900 authentic
images and 3,600 manipulated images.

### Split-Level Label Distribution

| Split | Authentic | Manipulated | Total |
|---|---:|---:|---:|
| Training | 620 | 2,480 | 3,100 |
| Validation | 140 | 560 | 700 |
| Test | 140 | 560 | 700 |
| **Total** | **900** | **3,600** | **4,500** |

The method-label mapping and split-label consistency checks passed.

Together with the previously performed source-group split audit, these
checks support the integrity of the prepared dataset's manifest records,
labels, split organization, and image-file availability.

These checks do not establish the absence of every possible form of
visual correlation, dataset bias, or leakage.



---

## V2 Architecture Comparison — Completed (2026-12-27)

### Objective

V2 compared three deep learning architectures for still-image facial manipulation detection:

- Custom CNN
- ResNet18
- EfficientNet-B0

The objective was to evaluate their classification behavior and compare their performance under a standardized training configuration.

### Standardized Experimental Configuration

| Parameter | Configuration |
|---|---|
| Dataset | FaceForensics++ C23 prepared still-image dataset |
| Training images | 3,100 |
| Validation images | 700 |
| Test images | 700 |
| Input resolution | 128 × 128 |
| Batch size | 16 |
| Epochs | 10 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Weight decay | 0.0001 |
| Loss function | Weighted CrossEntropyLoss |
| Class weights | Authentic = 2.5, Manipulated = 0.625 |
| Random seed | 42 |
| Device | CPU |

### Architecture Comparison Results

| Model | Parameters | Validation Accuracy | Validation Balanced Accuracy | Test Accuracy | Test Balanced Accuracy | Test ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Custom CNN | 421,570 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.4968 |
| ResNet18 | 11,177,538 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.5049 |
| EfficientNet-B0 | 4,010,110 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.4980 |

### Prediction Behavior Analysis

Validation prediction audits showed that all three models predicted all 700 validation samples as Manipulated.

The test-set audits showed the same behavior:

- Authentic predictions: 0
- Manipulated predictions: 700
- Accuracy: 80%
- Balanced accuracy: 50%

The 80% accuracy corresponds to the manipulated-class prevalence in the prepared dataset. It does not demonstrate effective discrimination between authentic and manipulated images.

The test ROC-AUC values were approximately 0.50, indicating near-chance discrimination.

The Custom CNN parameter count in the V2 comparison (421,570) differs from the V1 E1 record (421,921) and the notebook smoke-test model (422,530). The repository does not yet contain a single canonical model-definition file that reconciles these variants; the counts are therefore reported in their respective experiment contexts.

### Probability Variability Analysis

| Model | Mean P(Manipulated) | Standard Deviation |
|---|---:|---:|
| Custom CNN | 0.594519 | 0.006459 |
| ResNet18 | 0.553515 | 0.016504 |
| EfficientNet-B0 | 0.549192 | 0.003541 |

The mean predicted manipulated probabilities were nearly identical for the actual Authentic and Manipulated validation classes. This indicates that the predicted scores did not meaningfully separate the two classes.

### V2 Research Conclusion

The V2 architecture comparison was completed operationally, including model training, checkpoint verification, validation and test evaluation, prediction behavior diagnostics, and consolidated comparison reporting.

However, all three models exhibited majority-class prediction collapse under the current experimental setup. No architecture was established as a successful facial manipulation detector or a reliable winning model.

These results are documented transparently as a negative experimental finding. Further investigation of training behavior and class discrimination is needed before making performance claims.

### V2 Artifacts

The following artifacts were generated in the Google Drive project output directory:

- `V2_consolidated_architecture_comparison.csv`
- `V2_Final_Research_Conclusion.md`

Directory:

`outputs/V2_Architecture_Comparison/comparison/`

### V3 Completion

The exploratory V3 study applied JPEG compression, blur, Gaussian noise, and resizing at three severity levels to 50 sampled source images, producing 600 altered-image response records. Prediction consistency was 100%, confidence shifts were negligible, and feature similarity remained approximately 1. The held-out reliability estimator did not demonstrate dependable discrimination. A supplementary repeated cross-validation signal (mean ROC-AUC 0.6016 for dynamic features versus 0.5124 for confidence-only) is exploratory because it is based on only 50 source images and correlated repeated folds; it is not independent validation.


---

## V3 Prediction Reliability Assessment — Exploratory Results

### Objective and Protocol

V3 investigated whether changes in a frozen detector's response to controlled image-quality transformations could provide signals about the risk that its original prediction was incorrect. The transformations were JPEG compression, blur, Gaussian noise, and resizing, each evaluated at Low, Medium, and High severity.

The response study used 50 sampled source images. Each source image generated 12 altered versions, producing 600 altered-image response records in addition to the original-image responses. The detector was frozen during this analysis.

### Detector Response Findings

- **Prediction Consistency (PC):** predicted classes remained unchanged across the tested degradation variants (100% consistency).
- **Confidence Shift (CS):** confidence changes were negligible.
- **Feature Similarity (FS):** internal feature similarity remained approximately 1.
- **Quality Sensitivity (QS):** the detector showed little measurable response variation under the tested transformations.

These results indicate limited response variation in this particular frozen detector and test protocol. They do not establish robustness or correctness; a detector that consistently repeats an incorrect prediction is not reliable.

### Reliability Estimator Findings

The separate estimator was evaluated using original detector confidence and additional static/dynamic response features. Held-out configurations did not demonstrate dependable discrimination, and the addition of dynamic features did not establish a robust improvement on the held-out split.

A supplementary repeated stratified 5-fold cross-validation analysis with 10 repeats reported mean ROC-AUC values of 0.6016 for the dynamic-feature configuration and 0.5124 for confidence-only. The analysis involved only 50 source images; repeated folds are correlated and should not be interpreted as independent statistical validation. This result is exploratory and requires confirmation on a substantially larger, independently grouped dataset.

### V3 Conclusion and Limitations

V3 was completed as an exploratory investigation, not as a validated reliability system. The detector's responses were largely unchanged by the tested degradations, while the held-out estimator did not demonstrate dependable prediction-error discrimination. Neither the detector nor the reliability estimator should be used for real-world authenticity decisions.

Future work would require a stronger detector, more diverse and independently sourced data, larger source-level evaluation, calibrated uncertainty measures, and external validation.

## Project Inventory and Submission Status

See [PROJECT_INVENTORY.md](PROJECT_INVENTORY.md) for the verified Drive/GitHub artifact inventory, reproducibility boundaries, research status, and remaining academic-submission requirements.
