# FRONT MATTER — COMPLETE USING THE DEPARTMENT’S APPROVED FORMAT

> **Draft 6 working copy.** Replace the placeholders below with the official departmental template and authorized details. Do not insert fabricated signatures, dates, or approvals.

## Title Page

**DeepVerity AI: A Deep Learning Approach for Still-Image Facial Manipulation Detection and Prediction Reliability Analysis**

A project report submitted in partial fulfillment of the requirements for the degree of  
**Bachelor of Technology in Computer Science and Engineering**

**Student:** Kudaravalli Sai Siri  
**Institution:** KKR & KSR Institute of Technology and Sciences (Autonomous), Guntur, Andhra Pradesh  
**Academic Batch:** 2027  
**Project Guide:** [Insert guide’s name and designation as approved]  
**Department:** [Insert department-approved wording]  
**Academic Year:** [Insert official academic year]

## Certificate

[Insert the department’s official certificate page after guide/department approval.]

## Declaration

[Insert the student declaration in the institution-prescribed wording and sign only when appropriate.]

## Acknowledgment

[Add acknowledgment text after confirming the names and roles to acknowledge.]

## Table of Contents / List of Figures / List of Tables

[Generate these automatically after final document formatting and pagination.]

---


# DeepVerity AI

## A Deep Learning Approach for Still-Image Facial Manipulation Detection and Prediction Reliability Analysis

**B.Tech – Computer Science and Engineering**  
**Academic Project Final Report**

**Institution:** KKR & KSR Institute of Technology and Sciences (Autonomous), Guntur, Andhra Pradesh  
**Academic Batch:** 2027  
**Project Domain:** Deep Learning, Computer Vision, Image Forensics

---

# Abstract

Highly realistic facial manipulations generated using deep learning pose
challenges to digital authenticity and media integrity. This project,
DeepVerity AI, investigates still-image facial manipulation detection
and the assessment of prediction reliability.

The study was organized into three experimental phases. V1 developed
and evaluated a custom Convolutional Neural Network (CNN) using a
prepared FaceForensics++ C23 still-image dataset and eight core
experiments. V2 compared the Custom CNN with ResNet18 and EfficientNet-B0.
V3 explored whether controlled image-quality transformations and detector
response features could provide information about the risk that an
original detector prediction was incorrect.

The prepared dataset contained 4,500 images, divided into training,
validation, and test sets using source-group-aware separation. The
experiments examined classification performance, compression, resizing,
blur, noise, augmentation, architectural ablations, prediction errors,
confidence behavior, and exploratory reliability estimation.

The evaluated detectors exhibited majority-class prediction behavior
and near-chance balanced accuracy and ROC-AUC. The reliability estimator
did not demonstrate dependable prediction-correctness discrimination
under the original held-out evaluation. Supplementary source-level
repeated cross-validation showed exploratory evidence of a modest signal
from dynamic degradation-response features, but the analysis was limited
by the small number of independent source images and repeated use of the
same sample.

The project therefore documents a completed experimental investigation
with negative and exploratory findings. It does not establish a
production-ready facial manipulation detector or a validated reliability
assessment system.

**Keywords:** Deepfake Detection, Facial Manipulation, CNN, FaceForensics++,
Prediction Reliability, Error Estimation, Image Quality, Deep Learning

---

# 1. Introduction

## 1.1 Background

Advances in deep learning have made it possible to generate or manipulate
facial images with increasingly realistic visual characteristics.
Facial manipulation detection is an image-forensics task that aims to
distinguish authentic facial images from manipulated ones.

A detector generally produces a class prediction and a score. However,
the presence of a prediction score does not necessarily mean that the
prediction is correct or that the score is a calibrated probability.
A detector may fail under changes in image quality, manipulation method,
or data distribution.

DeepVerity AI investigates two related tasks:

1. Still-image facial manipulation classification.
2. Estimation of the risk that the detector's original prediction is
   incorrect.

The reliability assessment is designed as a separate component. It
assesses the original detector output rather than replacing the
classification task.

## 1.2 Problem Statement

A still-image facial manipulation detector may exhibit weak class
discrimination or produce incorrect predictions under image-quality
changes. Accuracy alone may conceal such behavior, particularly when
the dataset is imbalanced.

The project investigates the behavior of a custom CNN and alternative
architectures on a prepared FaceForensics++ C23 dataset. It also explores
whether controlled degradation-response features can contribute to
estimating prediction-error risk.

## 1.3 Objectives

The objectives of DeepVerity AI are:

- Develop a Custom CNN for binary still-image facial manipulation
  detection.
- Evaluate the detector using a leakage-aware dataset split.
- Conduct eight core experiments (E1–E8).
- Analyze the effects of compression, resizing, blur, noise, augmentation,
  and CNN architectural components.
- Examine false-positive and false-negative behavior.
- Compare the Custom CNN with ResNet18 and EfficientNet-B0.
- Explore a separate prediction-reliability estimator.
- Document the experimental findings, limitations, and future research
  directions transparently.

## 1.4 Research Question

For a frozen facial manipulation detector, do controlled image-degradation
responses provide additional information for estimating individual
prediction-error risk beyond confidence and other baseline features?

This is an empirical research question. The project does not assume in
advance that transformation-response features improve reliability
estimation.

## 1.5 Scope

The project focuses on still facial images and binary classification:

- Authentic: label 0
- Manipulated: label 1

The primary prepared dataset was FaceForensics++ C23. The work covers
within-dataset experimental evaluation and exploratory reliability
analysis. It does not establish external-dataset generalization or
real-world production effectiveness.

# 2. Literature Review

This chapter synthesizes the project’s focused narrative literature survey. The survey includes 24 core works and nine methodological/context references (33 references overall). It is not a systematic review; paper-level claims are limited to the survey’s documented scope, and bibliographic metadata for selected recent works remains subject to verification against the full papers and publication records.

## 2.1 Dataset Foundations and Benchmarking

FaceForensics++ provides a benchmark foundation for facial manipulation detection [5]. DeepfakeBench addresses standardized benchmarking and reproducibility across detection methods [6]. Celeb-DF offers a challenging deepfake-forensics dataset [22]. These resources motivate careful dataset documentation, evaluation protocols, and attention to dataset-specific performance. DeepVerity AI’s experiments use a prepared FaceForensics++ C23 still-image subset; therefore, the reported results do not establish cross-dataset generalization.

## 2.2 CNN and Artifact-Oriented Detection Methods

MesoNet presents a compact CNN-based facial forgery detection approach [23]. Face X-Ray studies blending-boundary cues for general face-forgery detection [21], while Self-Blended Images provides a training strategy intended to improve generalization [24]. ResNet [28] and EfficientNet [29] are relevant architecture foundations for the V2 comparison. These methods represent different design choices; DeepVerity AI did not reproduce them beyond the documented architecture implementations.

## 2.3 Robustness and Domain Shift

Real-world assessment frameworks and generalization studies emphasize that detector performance may change across image quality, manipulation types, and data distributions [7], [12], [15]–[17], [33]. DeepVerity AI operationalizes a limited set of quality changes—JPEG compression, resizing, blur, and Gaussian noise—rather than claiming comprehensive robustness. The V1 results show threshold-level changes but near-chance balanced accuracy and ROC-AUC, so changes in error counts should not be interpreted as improved discrimination.

## 2.4 Confidence Calibration and Reliability

Calibration methods seek agreement between predicted confidence and observed correctness. Guo et al. provide a widely used neural-network calibration reference [20]; later deepfake reliability work examines calibration in the detection context [11]. Calibration is distinct from classification discrimination and from estimating whether an individual prediction is wrong. DeepVerity AI therefore treats raw detector scores as uncalibrated unless a calibration procedure is explicitly fitted and evaluated.

## 2.5 Selective Prediction and Error Estimation

Selective classification evaluates systems that can abstain from predictions, while error-estimation methods learn to identify likely misclassifications [8], [9], [27], [31], [32]. ConfidNet and related confidence-learning work provide context for per-instance failure prediction [27]. Selective acceptance, calibration, and error-risk estimation are related but not interchangeable. The project’s reliability target is the correctness of the detector’s original prediction.

## 2.6 Transformation-Response and Uncertainty-Based Approaches

The literature survey identifies COF [1], DTRA [2], ShiftProbe [3], DCF [4], and transformation-invariance studies [25], [26] as related research directions. They differ in formulation, evaluation scope, and whether the approach is uncertainty fusion, selective decision-making, or prediction-response-based error detection. Their relevance motivates the empirical question in DeepVerity AI: do controlled degradation responses add information beyond confidence and static features? This relationship is a motivation, not a confirmed novelty claim.

## 2.7 Research Gap and Project Positioning

The project investigates whether degradation-response measurements from a frozen still-image facial manipulation detector provide additional information for estimating prediction-error risk. The experiment compares confidence-oriented and response-feature configurations under source-grouped evaluation. Since the detector exhibits class-collapse behavior and the reliability sample is small, the present results do not establish a dependable estimator or a generalizable contribution. The defensible outcome is an exploratory assessment and a documented set of limitations.


# 3. Proposed Methodology and System Design

## 3.1 Overall Research Phases

The project was organized into three phases:

- V1: Custom CNN detector and eight core experiments.
- V2: Architecture comparison among Custom CNN, ResNet18, and
  EfficientNet-B0.
- V3: Exploratory prediction-reliability assessment.

## 3.2 Dataset and Split

The prepared FaceForensics++ C23 dataset contained 4,500 images:

| Split | Images |
|---|---:|
| Training | 3,100 |
| Validation | 700 |
| Testing | 700 |
| Total | 4,500 |

Class distribution:

| Class | Label | Count | Percentage |
|---|---:|---:|---:|
| Authentic | 0 | 900 | 20% |
| Manipulated | 1 | 3,600 | 80% |

Source-group-aware separation was used. The documented audit found no
source-group overlap across the training, validation, and test splits.

## 3.3 V1 Custom CNN

V1 used a custom CNN implemented in PyTorch. The model consisted of
convolutional blocks with batch normalization, ReLU activation, and
max-pooling, followed by fully connected classifier layers.

The V1 baseline input resolution was 224 × 224 RGB.

## 3.4 V1 Experimental Design

The eight core experiments were:

- E1 — Baseline Custom CNN
- E2 — Training Behaviour
- E3 — Compression and Resizing
- E4 — Blur and Noise
- E5 — Data Augmentation
- E6 — CNN Ablation Study
- E7 — Error Analysis
- E8 — Confidence Score Analysis

## 3.5 V2 Architecture Comparison

V2 compared the Custom CNN, ResNet18, and EfficientNet-B0 using a
standardized training and evaluation configuration. The documented
configuration used 128 × 128 inputs, batch size 16, ten epochs, Adam,
weighted CrossEntropyLoss, and CPU training.

## 3.6 V3 Prediction Reliability Assessment

V3 investigated whether detector response features under controlled
image transformations could help estimate whether the original detector
prediction was correct.

The transformations included JPEG compression, blur, Gaussian noise,
and resizing. Candidate features included original confidence,
prediction consistency, confidence shift, feature similarity, quality
sensitivity, and static image-quality information.

The reliability target was whether the original detector prediction
was correct. Source-image grouping was used to reduce leakage between
training and test records.

## 3.7 Existing Solution

Existing approaches include CNN-based facial manipulation detectors and benchmark suites; confidence and calibration methods; uncertainty-based or selective prediction mechanisms; and methods that analyze how predictions change under transformations. These approaches address related but distinct objectives. A detector’s classification score, calibrated confidence, selective acceptance rule, and learned prediction-error risk should not be treated as equivalent.

## 3.8 Existing-Solution Limitations Relevant to This Study

The motivating concerns are: (i) a detector can produce incorrect predictions, including with apparently strong scores; (ii) accuracy alone may conceal class imbalance and prediction collapse; (iii) image-quality changes can alter model behavior; and (iv) transformation-response features may overlap with confidence, so their incremental value must be evaluated rather than assumed.

## 3.9 Implemented Research Framework

DeepVerity AI implements a still-image binary detector and separately explores prediction-error-risk estimation. V1 uses a Custom CNN and eight experiments (E1–E8). V2 compares the Custom CNN with ResNet18 and EfficientNet-B0 under a standardized setup. V3 freezes the detector, applies controlled image-quality degradations, measures prediction consistency, confidence shift, feature similarity, quality sensitivity, and static quality information, then evaluates estimator configurations against the correctness of the original prediction. The proposed framework is evaluated empirically; the results do not establish successful discrimination or production readiness.

# 4. Implementation Details

## 4.1 Development Framework and Data Pipeline

The models and experiments were implemented in Python using PyTorch.
The prepared image records were organized with metadata identifying the
image path, source video, dataset category, binary label, split, source
group, and frame index. A custom dataset/DataLoader workflow loaded RGB
images and their labels for model training and evaluation.

For the V1 baseline, images were resized to 224 × 224 pixels and
converted to tensors with values in the [0, 1] range. The documented
training DataLoader used a batch size of 32. The V2 comparison used a
separate 128 × 128 input configuration and a batch size of 16.

## 4.2 V1 Custom CNN Configuration

The V1 Custom CNN used four convolutional feature blocks with channel
transitions 3→32, 32→64, 64→128, and 128→256. The blocks used batch
normalization, ReLU activation, and max-pooling, followed by a fully
connected classification head producing two class logits. The binary
labels were Authentic = 0 and Manipulated = 1.

The documented baseline optimization setup used random seed 42,
weighted CrossEntropyLoss, Adam with a learning rate of 0.001, and
weight decay of 0.0001. Class weights were 2.5 for Authentic and 0.625
for Manipulated, reflecting the 20%/80% class distribution. V1 model
parameter totals are reported with the V1 results in Appendix D.

## 4.3 V2 Architecture Configuration

V2 evaluated the Custom CNN, ResNet18, and EfficientNet-B0 using the
same documented input resolution, batch size, epoch budget, optimizer,
weight decay, loss function, class weights, and random seed. The
standardized configuration used 128 × 128 inputs, batch size 16, ten
epochs, Adam (learning rate 0.001), weight decay 0.0001, and weighted
CrossEntropyLoss. Training was performed on CPU. Model parameter counts
and held-out metrics are reported in Section 6 and Appendix B.

## 4.4 V3 Reliability-Assessment Pipeline

V3 used the frozen detector to generate responses to JPEG compression,
blur, Gaussian noise, and resizing at three severity levels. For each
sampled source image, the analysis recorded the original prediction and
confidence together with the transformed-image responses. The resulting
features included prediction consistency, confidence change, feature
similarity, quality sensitivity, and static image-quality information.
A separate estimator was trained to estimate whether the detector's
original prediction was correct. Source-image grouping was used for the
held-out split and supplementary cross-validation to reduce leakage
between records derived from the same source image.

## 4.5 Reproducibility and Implementation Boundaries

The report records the principal model configurations, data splits,
metrics, and experiment outcomes available from the project artifacts.
Exact Python, PyTorch, torchvision, CUDA, operating-system, and hardware
version details were not consistently retained in the consolidated
report artifacts and are therefore not stated here. They should be
added from the final execution environment or repository records if
available. The documented V1 and V2 runs used CPU execution; no claim of
GPU acceleration is made.

**Code-availability boundary:** The GitHub repository contains the
Colab notebook and consolidated result documentation, but it does not
currently contain the complete V1 source package expected by the
legacy guided workflow (including its `src/`, configuration, and
dependency files). The complete V2 and V3 execution pipelines are also
not included as runnable source code. The notebook therefore serves as
a legacy V1 workflow and supplementary dataset-audit record, not as a
single self-contained reproduction package for all research phases.
The FaceForensics++ images and manifests are maintained externally and
are not included in GitHub. These boundaries should be considered when
interpreting reproducibility and attempting to rerun the experiments.

# 5. V1 Experimental Results and Discussion

V1 completed the eight core experiments on the prepared 4,500-image FaceForensics++ C23 dataset. The test split contained 140 Authentic and 560 Manipulated images. Source-group separation was audited with no overlap across splits.

## 5.1 Baseline and Threshold Behavior (E1)

At the validation-selected threshold 0.82, the test results were:

| Metric | Result |
|---|---:|
| Accuracy | 0.235714 |
| Balanced accuracy | 0.498214 |
| Precision | 0.790698 |
| Recall | 0.060714 |
| F1-score | 0.112769 |
| Specificity | 0.935714 |
| ROC-AUC | 0.518724 |
| Average precision | 0.809047 |
| TN / FP / FN / TP | 131 / 9 / 526 / 34 |

At threshold 0.50, the model predicted all 700 samples as Manipulated: accuracy was 0.80, balanced accuracy 0.50, specificity 0%, and recall 100%. The 0.80 accuracy is explained by the 80% class prevalence and is not evidence of meaningful discrimination.

## 5.2 Experiment-Level Summary (E2–E8)

| Experiment | Main observation | Interpretation |
|---|---|---|
| E2 Training behaviour | Best validation loss at epoch 7; single-run diagnostics | Training behavior did not establish useful discrimination. |
| E3 Compression/resizing | Metric changes were small; balanced accuracy and ROC-AUC remained near chance | No discrimination improvement established. |
| E4 Blur/noise | Stronger blur shifted threshold-dependent error counts; noise had limited effects | Changes in counts did not improve chance-level discrimination. |
| E5 Augmentation | Test accuracy 0.80; balanced accuracy 0.50; all predictions Manipulated | Majority-class collapse remained. |
| E6 Ablation | Variants changed prediction balance; balanced accuracy about 0.50 and AUC near 0.50 | No successful discriminative variant established. |
| E7 Error analysis | Baseline FN=526, FP=9; FN rate=93.93% | False negatives dominated at the chosen threshold. |
| E8 Confidence analysis | Raw scores, Brier score, and ECE were descriptive; no calibration was fitted | Calibration/reliability not validated. |

## 5.3 Interpretation

Across E1–E8, the Custom CNN did not demonstrate convincing separation of Authentic and Manipulated images on the held-out test split. The apparent high accuracy in several conditions is associated with majority-class prediction behavior. Raw sigmoid outputs must not be described as calibrated probabilities. Full tables, confusion matrices, metric inventory, and integrity audit are provided in Appendix A and Appendix D.


# 6. V2 Architecture Comparison Results

V2 compared the Custom CNN, ResNet18, and EfficientNet-B0 with 128×128 inputs, batch size 16, ten epochs, Adam (learning rate 0.001), weight decay 0.0001, weighted CrossEntropyLoss, and CPU training.

| Model | Parameters | Validation Accuracy | Validation Balanced Accuracy | Test Accuracy | Test Balanced Accuracy | Test ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Custom CNN | 421,570 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.4968 |
| ResNet18 | 11,177,538 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.5049 |
| EfficientNet-B0 | 4,010,110 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.4980 |

All three models predicted every validation and test sample as Manipulated. Thus, the 80% accuracy reflects class prevalence; balanced accuracy was 0.50 and ROC-AUC remained near 0.50. No architecture is established as a successful detector or a winning architecture. The V2 Custom CNN parameter count (421,570) is configuration-specific. Appendix D reports 421,921 parameters for the V1 Custom CNN. These values refer to separately configured model instances; they should not be presented as a single model having inconsistent parameter counts. Full conclusion and diagnostics are in Appendix B.


# 7. V3 Prediction Reliability Results

V3 examined 50 sampled source images under 12 degradation/severity conditions, yielding 600 altered-image response records. Prediction consistency was 100%; mean confidence remained near 0.593 and feature similarity was nearly 1.0. Because the detector predicted Manipulated for all evaluated samples, invariance cannot be interpreted as meaningful robustness.

## 7.1 Held-Out Estimator Evaluation

The grouped estimator split used 40 source images (480 records) for training and 10 source images (120 records) for testing, with no source overlap.

| Configuration | Accuracy | Balanced Accuracy | ROC-AUC | Observation |
|---|---:|---:|---:|---|
| A — Original confidence | 0.2000 | 0.3333 | 0.5238 | Weak reliability estimation |
| B — Calibrated confidence | 0.3000 | 0.5000 | 0.5238 | Nearly constant calibrated probabilities |
| C — Confidence + static quality | 0.4000 | 0.3810 | 0.4286 | No meaningful discrimination demonstrated |
| D — Static + dynamic features | 0.4000 | 0.3810 | 0.4263 | No improvement over C observed |
| E — Abstention threshold 0.60 | — | — | — | Coverage 0.50; selective accuracy 0.20; selective risk 0.80 |

The original held-out evaluation did not demonstrate dependable prediction-correctness discrimination. Configurations C and D did not improve ROC-AUC over the reported baselines; the abstention threshold did not effectively filter incorrect predictions.

## 7.2 Supplementary Source-Level Repeated Cross-Validation

The CV-A to CV-C labels below are separate from the held-out A–E
configurations in Section 7.1 and Appendix C, Section 6.

| CV configuration | Mean ROC-AUC | Mean Balanced Accuracy |
|---|---:|---:|
| CV-A — Confidence only | 0.5124 | 0.4940 |
| CV-B — Dynamic features | 0.6016 | 0.5640 |
| CV-C — Combined features | 0.5616 | 0.5280 |

Dynamic features had a mean AUC difference of +0.0892 versus confidence-only across repeat-level comparisons, positive in 9/10 repeats. The repeats reuse the same 50 source images; fold-level comparisons are correlated and the variability is descriptive, not a formal confidence interval or independent statistical confirmation. The finding is exploratory and requires a better-discriminating detector, more independent source images, and external validation. Full analysis is in Appendix C.


# 8. Overall Discussion

The completed experiments show that operational completion of model
training and evaluation does not by itself establish effective
classification.

Across V1 and V2, the evaluated detectors exhibited majority-class
prediction behavior. Their balanced accuracy remained at or near 0.50,
and ROC-AUC values were close to 0.50. The observed 80% accuracy in
several configurations reflected the manipulated-class prevalence
rather than convincing discrimination.

V3 explored whether degradation-response features could estimate
prediction correctness. The original held-out evaluation did not
demonstrate dependable reliability discrimination. Supplementary
source-level repeated cross-validation showed a modest average signal
for dynamic features relative to confidence-only estimation, but this
result remains exploratory.

The evidence supports documenting the detector's behavior, the
evaluation procedures, and the limitations. It does not support a claim
that the current detector or reliability estimator is production-ready.

# 9. Limitations

The study has the following limitations:

- Results are based on one prepared dataset and the documented splits.
- V1 and V2 classification results are affected by majority-class
  prediction behavior.
- Multi-seed variability has not been established for all experiments.
- The dataset has an 80% manipulated and 20% authentic class imbalance.
- Raw sigmoid scores were not calibrated probabilities.
- The reliability evaluation involved a limited number of independent
  source images.
- Repeated cross-validation reused the same source-image sample.
- Fold-level results are correlated and do not constitute independent
  statistical confirmation.
- External-dataset generalization was not established.
- The project does not establish production readiness.

# 10. Conclusion and Future Work

DeepVerity AI completed an experimental investigation of still-image
facial manipulation detection and exploratory prediction-reliability
assessment.

The Custom CNN experiments, architecture comparison, and reliability
analysis were completed and consolidated. The results did not demonstrate
convincing classification discrimination or dependable prediction-error
estimation under the evaluated conditions.

Future research should prioritize:

1. Diagnosing and improving detector class discrimination.
2. Strengthening source-grouped and independent evaluation.
3. Increasing the number of independent source images for reliability
   testing.
4. Evaluating calibrated confidence and prediction-error metrics.
5. Conducting external-dataset evaluation where feasible.
6. Selecting calibration and abstention thresholds using validation
   data only.
7. Reporting uncertainty intervals and source-image-level results.
8. Evaluating the reliability estimator against a functioning detector
   baseline.

The project should be interpreted as an empirical investigation with
documented negative and exploratory findings.

# 11. References

The bibliography contains 33 references and follows the numbering used in the project literature survey. A separate bibliography audit checklist reviewed the metadata and identified items requiring additional source, version, or completeness checks. This audit is an initial bibliographic check; it does not mean that all 33 full papers have been read and critically reviewed. The entries below retain the available publication details, while unresolved items are explicitly flagged rather than silently treated as fully verified.

[1] R. Sharma, M. Ghasemigol, and Y. Motai, “Architecture-Adaptive Uncertainty Fusion for Deepfake Detection,” arXiv:2606.06666, 2026. https://arxiv.org/abs/2606.06666. (arXiv preprint; the accompanying code repository describes it as an IEEE TIFS submission, which should not be presented as an accepted or published article without an authoritative publication record.)

[2] B. Wei, R. Liu, and Y. Wang, “Enhancing Deepfake Detection Reliability via Risk-Regulated Dual-Threshold Interval Selection,” Proc. ACM ICMR 2026, Amsterdam, The Netherlands, pp. 2115–2123. doi:10.1145/3805622.3810714.

[3] H. Li and J. Wang, “ShiftProbe: Reference-Free Prediction-Trajectory Signals for Error Detection under Image Corruptions,” SSRN, posted Oct. 2, 2026. doi:10.2139/ssrn.7552640. (SSRN record; retain preprint/working-paper status unless a later publication is confirmed.)

[4] A. Kalitaa and M. T. Singh, “When Does Perturbation Consistency Add Information Beyond Softmax Confidence? Theory and Evidence for the Decision Consistency Framework,” arXiv:2610.36640, 2026. https://arxiv.org/abs/2610.36640. (arXiv preprint, version 1; submitted Oct. 27, 2026.)

[5] A. Rössler et al., “FaceForensics++: Learning to Detect Manipulated Facial Images,” Proc. IEEE/CVF ICCV, 2019. doi:10.1109/ICCV.2019.00009.

[6] Z. Yan, Y. Zhang, X. Yuan, S. Lyu, and B. Wu, “DeepfakeBench: A Comprehensive Benchmark of Deepfake Detection,” NeurIPS 2023 Datasets and Benchmarks Track. doi:10.52202/075280-0201.

[7] Y. Lu and T. Ebrahimi, “Assessment Framework for Deepfake Detection in Real-World Situations,” EURASIP Journal on Image and Video Processing, vol. 2024, art. 6, 2024. doi:10.1186/s13640-024-00621-8.

[8] A. Pugnana, L. Perini, J. Davis, and S. Ruggieri, “Deep Neural Network Benchmarks for Selective Classification,” Journal of Data-centric Machine Learning Research, vol. 1, 2024. https://openreview.net/forum?id=xDPzHbtAEs. (DMLR publication record and canonical OpenReview record confirmed.)

[9] J. Traub, T. J. Bungert, C. T. Lüth, M. Baumgartner, K. H. Maier-Hein, L. Maier-Hein, and P. F. Jäger, “Overcoming Common Flaws in the Evaluation of Selective Classification Systems,” NeurIPS 2024. doi:10.52202/079017-0076.

[10] T. Wang, X. Liao, K. P. Chow, X. Lin, and Y. Wang, “Deepfake Detection: A Comprehensive Survey from the Reliability Perspective,” ACM Computing Surveys, vol. 57, no. 3, 2024. doi:10.1145/3699710.

[11] X. Jin, W. Guan, W. Wang, and J. Dong, “Towards Reliable Deepfake Detection from Uncertainty Calibration Perspective,” Visual Intelligence, vol. 3, art. 28, 2025. doi:10.1007/s44267-025-00100-2.

[12] J. Zhang, J. Ni, and F. Nie, “DSM: Domain Shift Modeling for General Deepfake Detection,” Signal Processing, vol. 230, art. 109822, 2025. doi:10.1016/j.sigpro.2024.109822.

[13] S. Lei, J. Song, F. Feng, Z. Yan, and A. Wang, “Deepfake Face Detection and Adversarial Attack Defense Method Based on Multi-Feature Decision Fusion,” Applied Sciences, vol. 15, no. 12, art. 6588, 2025. doi:10.3390/app15126588. (Title, author sequence, issue, and article number checked against the publisher record.)

[14] N. Kose, A. Rhodes, U. A. Çiftçi, and I. Demir, “Is It Certainly a Deepfake? Reliability Analysis in Detection & Generation Ecosystem,” Proc. IEEE/CVF International Conference on Computer Vision Workshops (ICCVW), 2025. https://openaccess.thecvf.com/content/ICCV2025W/STREAM/papers/Kose_Is_It_Certainly_a_Deepfake_Reliability_Analysis_in_Detection__ICCVW_2025_paper.pdf. (Official CVF workshop paper and IEEE Xplore conference record confirmed; page range/DOI not added because not established from the records inspected.)

[15] A. Yermakov, J. Cech, J. Matas, and M. Fritz, “Deepfake Detection that Generalizes Across Benchmarks,” WACV 2026, pp. 773–783.

[16] H.-H. Nguyen-Le et al., “Deepfake Detection Across Image, Video, and Audio: A Comprehensive Survey with Empirical Evaluation of Generalization and Robustness,” Artificial Intelligence Review, vol. 59, art. 203, 2026. doi:10.1007/s10462-026-11608-4.

[17] G. Petmezas, “Cross-dataset Video Deepfake Detection Using Transformer and CNN Architectures,” Machine Vision and Applications, vol. 37, art. 52, 2026. doi:10.1007/s00138-026-01809-w.

[18] X. Zou, Y. Zhou, K. Li, S. Zhang, Y. Chen, C. Lang, and J. Xing, “Harnessing CLIP and DINO: An Uncertainty-Aware Cascaded Fusion Network for Generalizable Deepfake Image Detection (UCF-Net),” arXiv:2609.07670, 2026. (arXiv record; confirm whether a later peer-reviewed publication exists.)

[19] R. Patil, R. Shinde, S. Patil, Y. Patil, and A. K. Shahade, “DeepFakeBuster: A Confidence-Calibrated Adaptive Ensemble Framework for Robust Deepfake Image Detection,” Scientific Reports, vol. 16, art. 24332, 2026. doi:10.1038/s41598-026-61247-6.

[20] C. Guo, G. Pleiss, Y. Sun, and K. Q. Weinberger, “On Calibration of Modern Neural Networks,” Proc. ICML, PMLR, vol. 70, pp. 1321–1330, 2017.

[21] L. Li et al., “Face X-Ray for More General Face Forgery Detection,” Proc. IEEE/CVF CVPR, 2020. doi:10.1109/CVPR42600.2020.00505.

[22] Y. Li, X. Yang, P. Sun, H. Qi, and S. Lyu, “Celeb-DF: A Large-scale Challenging Dataset for DeepFake Forensics,” Proc. IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2020, pp. 3204–3213. doi:10.1109/CVPR42600.2020.00327.

[23] D. Afchar, V. Nozick, J. Yamagishi, and I. Echizen, “MesoNet: A Compact Facial Video Forgery Detection Network,” Proc. IEEE WIFS, 2018. doi:10.1109/WIFS.2018.8630761.

[24] K. Shiohara and T. Yamasaki, “Detecting Deepfakes with Self-Blended Images,” Proc. IEEE/CVF CVPR, 2022, pp. 18720–18729. doi:10.1109/CVPR52688.2022.01816.

[25] Y. Bahat and G. Shakhnarovich, “Confidence from Invariance to Image Transformations,” arXiv:1804.00657, 2018. https://arxiv.org/abs/1804.00657. (arXiv record confirms title and authors; no later publication version identified in the sources checked.)

[26] Y. Bahat, M. Irani, and G. Shakhnarovich, “Natural and Adversarial Error Detection using Invariance to Image Transformations,” arXiv:1902.00236, 2019. https://arxiv.org/abs/1902.00236. (arXiv record confirms title and authors; the authors describe it as a significant revision of the 2018 work in [25].)

[27] C. Corbière, N. Thome, A. Bar-Hen, M. Cord, and P. Pérez, “Addressing Failure Prediction by Learning Model Confidence,” Advances in Neural Information Processing Systems 32 (NeurIPS 2019).

[28] K. He, X. Zhang, S. Ren, and J. Sun, “Deep Residual Learning for Image Recognition,” Proc. IEEE/CVF CVPR, 2016, pp. 770–778.

[29] M. Tan and Q. Le, “EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks,” Proc. ICML, PMLR, vol. 97, pp. 6105–6114, 2019.

[30] M. P. Naeini, G. F. Cooper, and M. Hauskrecht, “Binary Classifier Calibration Using a Bayesian Nonparametric Approach,” Proc. SIAM International Conference on Data Mining, 2015, pp. 208–216. doi:10.1137/1.9781611974010.24.

[31] D. Hendrycks and K. Gimpel, “A Baseline for Detecting Misclassified and Out-of-Distribution Examples in Neural Networks,” International Conference on Learning Representations (ICLR), 2017. https://mlanthology.org/iclr/2017/hendrycks2017iclr-baseline/. (Cited consistently as the ICLR 2017 publication rather than the earlier arXiv preprint.)

[32] Y. Geifman and R. El-Yaniv, “Selective Classification for Deep Neural Networks,” Advances in Neural Information Processing Systems 30 (NeurIPS 2017).

[33] D. Hendrycks and T. Dietterich, “Benchmarking Neural Network Robustness to Common Corruptions and Perturbations,” ICLR 2019.

> Verification note: The survey is a focused narrative review, not a systematic review. Do not claim all cited papers were read in full unless a paper-by-paper review log supports that statement.


### Bibliography audit note

The audit checklist covers all 33 numbered entries. A targeted source check has resolved the previously flagged metadata issues for [8], [13], [14], and [22]. The title and authors for [25] and [26] were confirmed against their arXiv records; [31] has been standardized to the ICLR 2017 publication. The records for [1], [3], [4], and [18] were checked and are identified as preprints or working papers in the bibliography; no claim of peer-reviewed publication is made for them. Reference [1] is described by its code repository as an IEEE TIFS submission, but acceptance/publication was not established. Reference [3] remains an SSRN working paper. Reference [4] is arXiv v1, and [18] is an arXiv preprint. Reference [2] has metadata recorded in the audit checklist, but method-specific claims should be based on the full paper.

This targeted audit verifies bibliographic identity and publication-record details; it does not establish that every cited work has been read and critically assessed in full. The project literature review should therefore be described as a focused narrative review, not a systematic review or a claim that all 33 papers were fully reviewed.

| Ref. | Audit outcome | Remaining caution |
|---|---|---|
| [1] | arXiv record and authors confirmed | TIFS submission status is not equivalent to acceptance or publication. |
| [3] | SSRN record, authors, date, and DOI confirmed | Treat as a working paper/preprint. |
| [4] | arXiv record, title, authors, and date confirmed | Treat as arXiv v1/preprint. |
| [8] | DMLR record and canonical OpenReview URL confirmed | No DOI or page range added without authoritative evidence. |
| [13] | MDPI publisher record confirms title, authors, issue, and article number | No outstanding metadata issue identified. |
| [14] | CVF workshop paper and IEEE Xplore conference record confirmed | Exact pages/DOI not included because not confirmed in the inspected records. |
| [18] | arXiv record, title, authors, and date confirmed | Treat as preprint unless a later publication is verified. |
| [22] | Full authors, CVPR pages, and DOI confirmed | No outstanding metadata issue identified. |
| [25]–[26] | arXiv records confirm titles and author lists | Cited as the available preprint records. |
| [31] | ICLR 2017 publication record confirmed | Citation standardized to conference publication. |

The audit used the publisher, conference, journal, and repository records linked in the bibliography, including the DMLR/OpenReview record, MDPI publisher page, ICCV Workshop proceedings, CVPR Open Access/IEEE record, arXiv records, SSRN record, and ICLR proceedings index.

# 12. Appendices

## Appendix A — V1 Results Synthesis

### DeepVerity AI V1 — Experimental Results Synthesis

#### 1. Overview

V1 evaluated a custom CNN for still-image facial manipulation detection
using the FaceForensics++ C23 prepared image dataset.

The eight core experiments were:

- E1 — Baseline Custom CNN
- E2 — Training Behaviour
- E3 — Compression and Resizing
- E4 — Blur and Noise
- E5 — Data Augmentation
- E6 — CNN Ablation Study
- E7 — Error Analysis
- E8 — Confidence Score Analysis

The purpose of V1 was to establish a baseline detector and characterize
its behavior under controlled experimental conditions. The results do
not establish that the detector is reliable.

#### 2. Dataset and Evaluation Setup

- Total prepared images: 4,500
- Training images: 3,100
- Validation images: 700
- Test images: 700
- Authentic class (label 0): 20%
- Manipulated class (label 1): 80%
- Test samples: 140 authentic and 560 manipulated
- Split strategy: source-group-aware separation
- Source-group overlap detected across splits: 0
- Input resolution: 224 × 224 RGB
- Random seed: 42
- Baseline threshold: 0.82, selected using validation data

The dataset is imbalanced. Accuracy and average precision must therefore
be interpreted alongside balanced accuracy, recall, specificity, and
ROC-AUC.

#### 3. E1 — Baseline Custom CNN

At the validation-selected threshold of 0.82, the held-out test results
were:

| Metric | Result |
|---|---:|
| Accuracy | 0.235714 |
| Balanced accuracy | 0.498214 |
| Precision | 0.790698 |
| Recall | 0.060714 |
| F1-score | 0.112769 |
| Specificity | 0.935714 |
| False-positive rate | 0.064286 |
| False-negative rate | 0.939286 |
| ROC-AUC | 0.518724 |
| Average precision | 0.809047 |
| TN | 131 |
| FP | 9 |
| FN | 526 |
| TP | 34 |

At threshold 0.50, the model predicted all 700 test images as manipulated:

- Accuracy: 80%
- Balanced accuracy: 50%
- Specificity: 0%
- Recall: 100%

The 80% accuracy at threshold 0.50 matches the majority-class
proportion. It is not evidence of effective discrimination.

**Finding:** The baseline did not demonstrate convincing separation
between authentic and manipulated images.

#### 4. E2 — Training Behaviour

- Epochs run: 14
- Epoch with lowest validation loss: 7
- Early stopping: Yes
- Training loss at best epoch: 0.511952
- Validation loss at best epoch: 0.501002
- Validation-minus-training loss gap: -0.010950
- Accuracy gap at best epoch: 0.0
- Final training loss: 0.505390
- Final validation loss: 0.501300

The small train-validation loss gap and equal accuracy values are
descriptive indicators from a single run. They do not prove effective
learning, rule out data issues, or establish generalization.

**Finding:** The training behaviour did not establish useful
discriminative performance.

#### 5. E3 — Compression and Resizing

The same validation-selected threshold of 0.82 was used to compare
quality conditions on the test split.

| Condition | Accuracy | Balanced Accuracy | ROC-AUC | FN |
|---|---:|---:|---:|---:|
| Clean | 0.235714 | 0.498214 | 0.518724 | 526 |
| JPEG quality 90 | 0.237143 | 0.499107 | 0.518916 | 525 |
| JPEG quality 70 | 0.237143 | 0.499107 | 0.519005 | 525 |
| JPEG quality 50 | 0.237143 | 0.499107 | 0.519675 | 525 |
| JPEG quality 30 | 0.235714 | 0.498214 | 0.519037 | 526 |
| Resize ×0.75 | 0.237143 | 0.499107 | 0.518489 | 525 |
| Resize ×0.50 | 0.238571 | 0.500000 | 0.516148 | 524 |
| Resize ×0.35 | 0.282857 | 0.498214 | 0.512143 | 482 |
| Resize ×0.25 | 0.284286 | 0.499107 | 0.510829 | 481 |

**Finding:** The evaluated compression and resizing conditions changed
some threshold-dependent error counts, but balanced accuracy and ROC-AUC
remained close to chance-level. These results do not demonstrate
improved discrimination.

#### 6. E4 — Blur and Noise

| Condition | Accuracy | Balanced Accuracy | ROC-AUC | FN |
|---|---:|---:|---:|---:|
| Clean | 0.235714 | 0.498214 | 0.518724 | 526 |
| Blur sigma 0.5 | 0.237143 | 0.499107 | 0.519407 | 525 |
| Blur sigma 1 | 0.237143 | 0.499107 | 0.517194 | 525 |
| Blur sigma 2 | 0.284286 | 0.499107 | 0.511263 | 481 |
| Blur sigma 3 | 0.308571 | 0.498214 | 0.512015 | 458 |
| Noise std 5 | 0.237143 | 0.499107 | 0.519630 | 525 |
| Noise std 10 | 0.237143 | 0.499107 | 0.519643 | 525 |
| Noise std 20 | 0.237143 | 0.499107 | 0.519133 | 525 |
| Noise std 30 | 0.237143 | 0.499107 | 0.518418 | 525 |

**Finding:** Stronger blur shifted the false-negative and false-positive
balance at the fixed threshold. Noise produced limited metric changes.
Balanced accuracy and ROC-AUC remained near chance-level.

#### 7. E5 — Data Augmentation

The standard augmentation model results on the test split were:

| Metric | Result |
|---|---:|
| Accuracy | 0.800000 |
| Balanced accuracy | 0.500000 |
| Precision | 0.800000 |
| Recall | 1.000000 |
| F1-score | 0.888889 |
| Specificity | 0.000000 |
| FPR | 1.000000 |
| FNR | 0.000000 |
| ROC-AUC | 0.505638 |
| TN | 0 |
| FP | 140 |
| FN | 0 |
| TP | 560 |

The augmentation model predicted every test image as manipulated at
threshold 0.50.

**Finding:** The observed 80% accuracy is explained by the majority
class. The experiment did not demonstrate improved discrimination
through the tested augmentation setup.

#### 8. E6 — CNN Ablation Study

Test results at each variant's validation-selected threshold:

| Variant | Threshold | Accuracy | Balanced Accuracy | ROC-AUC | FPR | FNR |
|---|---:|---:|---:|---:|---:|---:|
| Full model | 0.82 | 0.235714 | 0.498214 | 0.518724 | 0.064286 | 0.939286 |
| No BatchNorm | 0.80 | 0.458571 | 0.503571 | 0.505555 | 0.421429 | 0.571429 |
| No Dropout | 0.78 | 0.795714 | 0.500000 | 0.508591 | 0.992857 | 0.007143 |
| Average pooling | 0.78 | 0.800000 | 0.500000 | 0.490223 | 1.000000 | 0.000000 |

The variants altered the prediction balance, but balanced accuracy and
ROC-AUC remained approximately chance-level.

**Finding:** The tested ablations did not establish a convincing
improvement in discriminative performance.

#### 9. E7 — Error Analysis

At the baseline validation-selected threshold of 0.82:

- False positives: 9
- False negatives: 526
- Test samples: 700
- False-positive rate: 6.43%
- False-negative rate: 93.93%

Manipulated-image false-negative rates by method:

| Manipulation method | Samples | False negatives | FN rate |
|---|---:|---:|---:|
| Deepfakes | 140 | 131 | 93.57% |
| Face2Face | 140 | 133 | 95.00% |
| FaceShifter | 140 | 131 | 93.57% |
| FaceSwap | 140 | 131 | 93.57% |

The method-level groups are exploratory and rates may be unstable
because of the group sizes. No explanation is inferred for individual
errors.

**Finding:** False negatives were the dominant error category in this
baseline evaluation.

#### 10. E8 — Confidence Score Analysis

The saved raw score summary at threshold 0.82 was:

| Outcome | Count | Mean score | Median score |
|---|---:|---:|---:|
| FN | 526 | 0.196461 | 0.194342 |
| FP | 9 | 0.824326 | 0.824363 |
| TN | 131 | 0.197071 | 0.194666 |
| TP | 34 | 0.823796 | 0.824172 |

Confidence summary:

- Confidence threshold examined: 0.90
- Predictions meeting that threshold: 0
- Confident errors: 0
- Correct predictions: 165
- Incorrect predictions: 535
- Mean confidence for correct predictions: 0.326214
- Mean confidence for incorrect predictions: 0.207023
- Descriptive Brier score on raw scores: 0.159984
- Descriptive ECE on raw scores: 0.002040

The raw sigmoid outputs were not calibrated probabilities. No
calibrator was fitted. ECE is dependent on binning and sample size,
and the descriptive value must not be interpreted as proof of good
calibration.

**Finding:** This analysis did not establish a useful or validated
prediction-reliability assessment component.

#### 11. Overall V1 Interpretation

Across the eight experiments, the Custom CNN did not demonstrate
convincing discrimination between authentic and manipulated images
on the evaluated held-out test split.

Several experiments showed shifts in threshold-dependent prediction
counts. However, balanced accuracy and ROC-AUC generally remained
near chance-level. High accuracy in some variants was associated with
majority-class prediction behavior.

The V1 results are therefore documented as empirical baseline findings,
including negative findings. They do not establish an effective detector
or a successful reliability estimator.

#### 12. Limitations

- Results are based on one prepared dataset subset and one held-out split.
- The reported training experiments use seed 42; multi-seed variability
  has not been established.
- The dataset has an 80% manipulated / 20% authentic class imbalance.
- Threshold-dependent metrics are sensitive to the selected threshold.
- Raw sigmoid scores were not calibrated probabilities.
- Confidence and error analyses are descriptive.
- Method-level error groups are exploratory.
- Near-chance balanced accuracy and ROC-AUC limit claims about detector
  effectiveness.
- The experiments do not establish generalization to external datasets
  or real-world image distributions.

#### 13. Completed Research Phases and Future Directions

##### V2 — Architecture Comparison (Completed)

V2 compared the Custom CNN, ResNet18, and EfficientNet-B0 under a
standardized training and evaluation configuration. All three models
were evaluated using the documented dataset splits and metrics.

The results showed majority-class prediction behavior, with test
accuracy of 0.80 and balanced accuracy of 0.50 for all three models.
ROC-AUC values were close to 0.50. Therefore, the architecture
comparison did not establish effective facial manipulation
discrimination. The V1 Custom CNN remains a reference baseline,
not a successful detector.

##### V3 — Prediction Reliability Assessment (Exploratory)

V3 investigated whether detector responses to controlled image
transformations could provide additional information about
prediction-error risk.

The exploratory evaluation compared confidence-based features,
dynamic transformation-response features, and their combination.
The dynamic-response configuration showed a higher cross-validation
ROC-AUC than the confidence-only configuration. However, the
results remain exploratory and do not establish a dependable
prediction-reliability estimator.

The detector's weak discrimination and near-invariant responses
under the tested transformations limit the conclusions that can
be drawn. The evaluation also does not constitute a fully
independent final validation of the reliability estimator.

##### Future Research Directions

Further research should focus on improving the underlying facial
manipulation detector before making strong reliability claims.
Potential next steps include:

- Improving detector discrimination and generalization.
- Strengthening source-grouped and independently held-out evaluation.
- Evaluating calibration and prediction-error detection metrics.
- Comparing reliability features against appropriate baseline
  configurations.
- Conducting independent final validation of the reliability estimator.

The findings of DeepVerity AI should be interpreted as an
experimental investigation rather than evidence of a production-ready
deepfake detection or reliability assessment system.


#### 14. Master Metrics Inventory and Results Integrity Audit

A comprehensive master metrics inventory was created to consolidate
the saved experimental results from E1–E8.

The inventory contains 49 experimental records distributed as follows:

| Experiment | Records |
|---|---:|
| E1 — Baseline Custom CNN | 3 |
| E2 — Training Behaviour | 1 |
| E3 — Compression and Resizing | 9 |
| E4 — Blur and Noise | 9 |
| E5 — Data Augmentation | 6 |
| E6 — CNN Ablation Study | 12 |
| E7 — Error Analysis | 5 |
| E8 — Confidence Score Analysis | 4 |
| **Total** | **49** |

The records were categorized into four groups:

| Category | Records |
|---|---:|
| Performance Metrics | 39 |
| Training Diagnostics | 1 |
| Error Analysis | 5 |
| Confidence Summary | 4 |
| **Total** | **49** |

##### Integrity Audit

The following validation checks were completed:

- The source experiment-results record count and comprehensive inventory
  record count matched: 49 records.
- All experiments E1–E8 were represented.
- No exact duplicate rows were detected.
- Category-specific required fields were populated.
- Numerical consistency checks were performed on all 39 performance
  records.
- Confusion matrix totals were checked against sample counts.
- Accuracy, precision, recall, F1-score, specificity, false-positive
  rate, false-negative rate, and balanced accuracy were checked against
  their corresponding confusion matrix values.
- The numerical consistency checks passed for all 39 performance
  records within the specified tolerance of 0.005.
- No performance records required review due to numerical inconsistency.

##### Interpretation

The audit supports the internal numerical consistency and traceability
of the consolidated experimental results. It does not independently
validate the model's effectiveness, dataset representativeness,
generalization capability, or reliability.

The comprehensive inventory is maintained separately as:

`outputs/experiments/V1_comprehensive_master_metrics_inventory.csv`

The integrity audit strengthens the documentation of the experimental
results, including the negative findings. It does not change the
conclusion that the evaluated detector did not demonstrate convincing
discrimination between authentic and manipulated images.


## Appendix B — V2 Final Research Conclusion


### DeepVerity AI — V2 Architecture Comparison: Final Conclusion

#### Objective
V2 compared three architectures for still-image facial manipulation detection:
Custom CNN, ResNet18, and EfficientNet-B0.

#### Experimental Setup
- Dataset: FaceForensics++ C23 still-image dataset
- Training images: 3100
- Validation images: 700
- Testing images: 700
- Image size: 128 × 128
- Batch size: 16
- Epochs: 10
- Optimizer: Adam
- Learning rate: 0.001
- Weight decay: 0.0001
- Loss: Weighted CrossEntropyLoss
- Class weights: Authentic = 2.5, Manipulated = 0.625
- Device: CPU

#### Model Comparison

| Model | Parameters | Validation Accuracy | Validation Balanced Accuracy | Test Accuracy | Test Balanced Accuracy | Test ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Custom CNN | 421,570 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.4968 |
| ResNet18 | 11,177,538 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.5049 |
| EfficientNet-B0 | 4,010,110 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.4980 |

#### Key Findings
1. All three models predicted every validation and test sample as Manipulated.
2. The observed 80% accuracy reflects the 80% prevalence of the Manipulated class.
3. Balanced accuracy was 0.50 for all three models.
4. Test ROC-AUC values were approximately 0.50, indicating near-chance discrimination.
5. Validation class-wise mean probabilities were nearly identical for Authentic and Manipulated samples.
6. Probability variability analysis indicated highly concentrated output scores, especially for Custom CNN and EfficientNet-B0.
7. No architecture can be considered a successful detector based on these results.

#### Conclusion
The V2 architecture comparison was completed operationally, including model training,
checkpoint verification, validation and test evaluation, probability diagnostics,
and consolidated result generation.

However, the current trained models exhibit majority-class prediction collapse.
Consequently, the experiment does not establish effective facial manipulation
classification or a reliable winning architecture.

The findings should be reported transparently as a negative experimental result.
Further investigation of the training behavior and class discrimination is needed
before making performance claims.

#### Transition to V3
V3 subsequently investigated Prediction Reliability Assessment. It examined
whether controlled image-quality degradations and detector-response
measurements could provide additional information for estimating the risk
that the detector's original prediction was incorrect. The results and
limitations are documented in Appendix C.


## Appendix C — V3 Final Research Findings


### V3 — Prediction Reliability Assessment
#### Final Experimental Findings and Interpretation

**Project title:** DeepVerity AI: A Deep Learning Approach for Still-Image
Facial Manipulation Detection and Prediction Reliability Analysis.

---

#### 1. V3 Objective

V3 investigated whether changes in detector response under controlled image
quality degradations could provide useful information for assessing the
reliability of still-image facial manipulation predictions.

The investigated degradations were:
- JPEG compression
- Blur
- Gaussian noise
- Resizing

Three severity levels were examined for each degradation.

The reliability analysis considered:
- Original detector confidence
- Prediction consistency
- Confidence shift
- Feature similarity
- Quality sensitivity
- Static image-quality information

---

#### 2. Degradation Response Analysis

The response analysis covered 50 sampled source images and 12 degradation
and severity combinations, yielding 600 altered-image response records.

Prediction consistency was 100% for every degradation and severity.

Mean original detector confidence was approximately 0.593095.
Mean altered confidence ranged approximately from 0.592427 to 0.593208.

The altered manipulated-class probability remained near 0.593, while the
authentic-class probability remained near 0.407.

##### Interpretation

The detector's predictions did not change under the tested degradations.
However, this consistency must not be interpreted as evidence of successful
robustness. The detector exhibited class-collapse behavior, predicting the
Manipulated class for all evaluated samples.

The unchanged predictions are therefore compatible with a detector that
does not adequately discriminate between authentic and manipulated images.

---

#### 3. Feature Similarity Analysis

Feature similarity values were extremely close to 1.0 across all degradation
types and severities.

Examples of high-severity mean feature similarity:
- Blur: 0.999997
- Gaussian Noise: 0.999997
- JPEG: 1.000000
- Resizing: 0.999998

##### Interpretation

The extracted feature representations changed very little under the tested
image alterations. Given the detector's class-collapse behavior, this result
does not establish that the learned features are discriminative or that
the detector is robust in a meaningful classification sense.

---

#### 4. Quality Sensitivity Analysis

The largest average confidence decreases were observed for:
- High Gaussian noise: -0.000667
- High blur: -0.000612
- High resizing: -0.000469

JPEG changes were negligible.

##### Interpretation

The detector confidence was minimally responsive to the tested image
quality changes. These small shifts provide limited evidence of useful
quality-dependent confidence behavior for reliability estimation.

---

#### 5. Reliability Estimator Dataset

The reliability estimator dataset contained 600 degradation-response records.
The target was whether the detector's original prediction was correct.

A grouped split was used to avoid source-image overlap:
- Training: 40 source images, 480 records
- Testing: 10 source images, 120 records
- Source-image overlap: none

The limited number of independent test source images remains a major
evaluation constraint.

---

#### 6. Configuration Comparison

| Configuration | Accuracy | Balanced Accuracy | ROC-AUC | Key observation |
|---|---:|---:|---:|---|
| A — Original Confidence | 0.2000 | 0.3333 | 0.5238 | Weak reliability estimation |
| B — Calibrated Confidence | 0.3000 | 0.5000 | 0.5238 | Nearly constant calibrated probabilities |
| C — Confidence + Static Quality | 0.4000 | 0.3810 | 0.4286 | No meaningful discrimination demonstrated |
| D — Static + Dynamic Features | 0.4000 | 0.3810 | 0.4263 | No observed improvement over C |
| E — Abstention threshold 0.60 | — | — | — | Coverage 0.50; selective accuracy 0.20; selective risk 0.80 |

Configuration B produced a Brier score of 0.2726.

##### Interpretation

The evaluated reliability estimators did not demonstrate dependable
discrimination between correct and incorrect detector predictions on the
held-out sample.

Adding static image-quality information (Configuration C) and dynamic
response features (Configuration D) did not demonstrate an improvement
in ROC-AUC on this split.

Configuration E accepted 50% of the test records, but only 20% of accepted
records were correct according to the reliability target. Abstention at the
fixed threshold of 0.60 was therefore not effective in this evaluation.

---

#### 7. Overall V3 Findings

The experiments indicate that, with the current detector and evaluation
sample:

1. Detector predictions remained unchanged under the examined degradations.
2. Confidence shifts were extremely small.
3. Feature similarity remained nearly 1.0.
4. Original confidence and evaluated feature combinations did not provide
   dependable reliability estimation.
5. Dynamic degradation-response features did not show an observed benefit
   over the static-quality configuration.
6. The tested abstention threshold did not effectively filter incorrect
   predictions.

These are exploratory observations and do not establish that the proposed
reliability-assessment approach is ineffective in general.

---

#### 8. Limitations

- The detector exhibited class-collapse behavior.
- The reliability experiment used 50 sampled source images.
- The held-out test split contained only 10 independent source images.
- Multiple degradation records from a source image are correlated.
- The current results are insufficient for broad generalization claims.
- The abstention threshold was fixed at 0.60; threshold selection should
  be performed using training/validation data, not the held-out test set.
- The feature similarity result may reflect limited feature discrimination
  rather than meaningful robustness.

---

#### 9. Recommended Next Research Steps

1. Diagnose and address the detector's class-collapse behavior.
2. Re-evaluate detector performance using source-image-independent splits.
3. Increase the number of independent source images in reliability testing.
4. Evaluate reliability estimators with grouped cross-validation.
5. Select calibration and abstention thresholds on validation data only.
6. Compare reliability estimation against a functioning detector baseline.
7. Report uncertainty intervals and source-image-level metrics where feasible.

---

#### 10. Defensible Research Claim

A cautious claim supported by the current experiments is:

"Under the evaluated sample and detector configuration, controlled image
quality degradations produced minimal changes in detector confidence and
feature representations. The investigated confidence- and response-based
reliability estimators did not demonstrate dependable prediction-correctness
discrimination. These preliminary results motivate further evaluation using
a better-discriminating detector and a larger source-image-independent
sample."

---

**Status:** V3 exploratory analysis and results consolidation completed.
**Report scope:** Preliminary experimental findings, not final validation
of the overall proposed framework.


---

#### 11. Supplementary Source-Level Repeated Cross-Validation

##### Evaluation Design

The CV-A to CV-C labels in this section are distinct from the held-out
Configurations A–E reported in Section 6. To further investigate whether degradation-response features provide useful
reliability information, supplementary source-level repeated stratified
5-fold cross-validation was conducted using the 50 independent source images.

Three feature configurations were compared:

- **CV-A — Confidence Only:** Original detector confidence.
- **CV-B — Dynamic Features:** Confidence shift, absolute confidence shift,
  and feature similarity.
- **CV-C — Combined Features:** Original confidence together with the
  dynamic features.

The evaluation used 10 repeats of stratified 5-fold cross-validation.
The resulting 50 fold-level comparisons are paired because the same
cross-validation folds were used for all configurations.

##### Mean Cross-Validation Results

| CV configuration | Mean ROC-AUC | Mean Balanced Accuracy |
|---|---:|---:|
| CV-A — Confidence Only | 0.5124 | 0.4940 |
| CV-B — Dynamic Features | 0.6016 | 0.5640 |
| CV-C — Combined Features | 0.5616 | 0.5280 |

##### Repeat-Level Paired AUC Differences

| Paired comparison | Mean AUC difference | Std. dev. | Min. | Max. | Positive repeats |
|---|---:|---:|---:|---:|---:|
| CV-B − CV-A | +0.0892 | 0.0668 | -0.0280 | +0.2080 | 9/10 |
| CV-C − CV-A | +0.0492 | 0.0801 | -0.1080 | +0.1440 | 8/10 |
| CV-B − CV-C | +0.0400 | 0.0397 | -0.0320 | +0.0800 | 8/10 |

##### Interpretation

The dynamic-feature configuration showed a modest improvement in mean
ROC-AUC over confidence-only estimation in this exploratory
source-level cross-validation analysis. It outperformed confidence-only
in 9 of the 10 repeat-level comparisons.

The combined configuration also showed a modest average improvement
over confidence-only, but its performance was lower than that of the
dynamic-feature configuration on average.

These results suggest that degradation-response features may contain
some signal related to detector prediction correctness. However, the
improvements were not consistent across all repeats.

The 10 repeats reuse the same 50 source images and therefore do not
represent 10 independent datasets. The fold-level results are also
correlated. The reported variability is descriptive and should not be
interpreted as a formal confidence interval or independent statistical
confirmation.

##### Relationship to the Original Held-Out Evaluation

The original Configurations A–E results in Section 6 and this
supplementary cross-validation analysis represent different evaluation
procedures.

The original held-out evaluation did not demonstrate an improvement
from adding static or dynamic features. The supplementary
cross-validation analysis found a modest average signal for dynamic
features relative to confidence-only estimation.

These findings are not necessarily contradictory: they arise from
different evaluation splits and procedures. Neither result is sufficient
to establish dependable reliability estimation or generalization to
unseen datasets.

##### Supplementary Conclusion

The source-level repeated cross-validation provides exploratory evidence
that dynamic degradation-response features may improve reliability
estimation over original detector confidence alone. This evidence is
limited by the small number of independent source images, variability
across repeats, and the detector's class-collapse behavior.

Further evaluation using a better-discriminating detector, a larger
source-independent dataset, and an external test set is required before
making stronger claims.


## Appendix D — V1 Final Results Summary

### DeepVerity AI V1 - Final results summary

Generated: 2026-12-26 04:16:48

> Every number below was produced by actually running the code on the dataset prepared in this session. Results apply only to that dataset, split and protocol. They are not proof about arbitrary images, and a model score is not a certainty or a calibrated probability.

#### Data used
- Images per split: {'train': 3100, 'val': 700, 'test': 700}
- Dataset name in manifest: FaceForensics++
- Seeds: [42]
- V1 Custom CNN parameters (computed for the V1 model configuration): 421,921 trainable and total parameters; 964 buffer values. This is distinct from the V2 Custom CNN configuration reported in Section 6 (421,570 parameters).

#### Experiment status
- **E1** Baseline Custom CNN performance: completed
- **E2** Training behaviour and overfitting analysis: completed
- **E3** Compression and resizing robustness: completed
- **E4** Blur and noise robustness: completed
- **E5** Data augmentation impact: completed
- **E6** CNN ablation study: completed
- **E7** False-positive and false-negative analysis: completed
- **E8** Confidence score analysis: completed

#### Test-set metrics (threshold selected on validation data)

| experiment | variant | condition | seed | accuracy | balanced_accuracy | f1 | roc_auc | fpr | fnr |
|---|---|---|---|---|---|---|---|---|---|
| E1 | custom_cnn | clean | 42 | 0.2357 | 0.4982 | 0.1128 | 0.5187 | 0.0643 | 0.9393 |
| E3 | custom_cnn | clean | 42 | 0.2357 | 0.4982 | 0.1128 | 0.5187 | 0.0643 | 0.9393 |
| E3 | custom_cnn | jpeg_q90 | 42 | 0.2371 | 0.4991 | 0.1159 | 0.5189 | 0.0643 | 0.9375 |
| E3 | custom_cnn | jpeg_q70 | 42 | 0.2371 | 0.4991 | 0.1159 | 0.519 | 0.0643 | 0.9375 |
| E3 | custom_cnn | jpeg_q50 | 42 | 0.2371 | 0.4991 | 0.1159 | 0.5197 | 0.0643 | 0.9375 |
| E3 | custom_cnn | jpeg_q30 | 42 | 0.2357 | 0.4982 | 0.1128 | 0.519 | 0.0643 | 0.9393 |
| E3 | custom_cnn | resize_x0.75 | 42 | 0.2371 | 0.4991 | 0.1159 | 0.5185 | 0.0643 | 0.9375 |
| E3 | custom_cnn | resize_x0.5 | 42 | 0.2386 | 0.5 | 0.119 | 0.5161 | 0.0643 | 0.9357 |
| E3 | custom_cnn | resize_x0.35 | 42 | 0.2829 | 0.4982 | 0.2371 | 0.5121 | 0.1429 | 0.8607 |
| E3 | custom_cnn | resize_x0.25 | 42 | 0.2843 | 0.4991 | 0.2398 | 0.5108 | 0.1429 | 0.8589 |
| E4 | custom_cnn | clean | 42 | 0.2357 | 0.4982 | 0.1128 | 0.5187 | 0.0643 | 0.9393 |
| E4 | custom_cnn | blur_s0.5 | 42 | 0.2371 | 0.4991 | 0.1159 | 0.5194 | 0.0643 | 0.9375 |
| E4 | custom_cnn | blur_s1 | 42 | 0.2371 | 0.4991 | 0.1159 | 0.5172 | 0.0643 | 0.9375 |
| E4 | custom_cnn | blur_s2 | 42 | 0.2843 | 0.4991 | 0.2398 | 0.5113 | 0.1429 | 0.8589 |
| E4 | custom_cnn | blur_s3 | 42 | 0.3086 | 0.4982 | 0.2965 | 0.512 | 0.1857 | 0.8179 |
| E4 | custom_cnn | noise_std5 | 42 | 0.2371 | 0.4991 | 0.1159 | 0.5196 | 0.0643 | 0.9375 |
| E4 | custom_cnn | noise_std10 | 42 | 0.2371 | 0.4991 | 0.1159 | 0.5196 | 0.0643 | 0.9375 |
| E4 | custom_cnn | noise_std20 | 42 | 0.2371 | 0.4991 | 0.1159 | 0.5191 | 0.0643 | 0.9375 |
| E4 | custom_cnn | noise_std30 | 42 | 0.2371 | 0.4991 | 0.1159 | 0.5184 | 0.0643 | 0.9375 |
| E5 | no_augmentation | clean | 42 | 0.2357 | 0.4982 | 0.1128 | 0.5187 | 0.0643 | 0.9393 |
| E5 | augmentation_standard | clean | 42 | 0.8 | 0.5 | 0.8889 | 0.5056 | 1.0 | 0.0 |
| E6 | full_model | clean | 42 | 0.2357 | 0.4982 | 0.1128 | 0.5187 | 0.0643 | 0.9393 |
| E6 | no_batchnorm | clean | 42 | 0.4586 | 0.5036 | 0.5588 | 0.5056 | 0.4214 | 0.5714 |
| E6 | no_dropout | clean | 42 | 0.7957 | 0.5 | 0.8861 | 0.5086 | 0.9929 | 0.0071 |
| E6 | avg_pooling | clean | 42 | 0.8 | 0.5 | 0.8889 | 0.4902 | 1.0 | 0.0 |

#### Where to find everything
The original experiment-specific folders (`experiments/E1_baseline` through `experiments/E8_confidence`) were maintained in the external project workspace. They are not currently included in this GitHub repository; the consolidated V1 results in Appendix A and the V1 results synthesis file are the available committed summaries.

---

**Draft updated:** 2027-01-01

**Document status:** Draft 6 — targeted bibliographic metadata checks and a cross-artifact consistency audit against the committed V1, V2, and V3 result files completed; repository reproducibility boundaries documented. Institutional formatting, official front matter, paper-by-paper full-text review where required, and supervisor approval remain pending.