# DeepVerity AI V1 — Experimental Results Synthesis

## 1. Overview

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

## 2. Dataset and Evaluation Setup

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

## 3. E1 — Baseline Custom CNN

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

## 4. E2 — Training Behaviour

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

## 5. E3 — Compression and Resizing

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

## 6. E4 — Blur and Noise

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

## 7. E5 — Data Augmentation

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

## 8. E6 — CNN Ablation Study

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

## 9. E7 — Error Analysis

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

## 10. E8 — Confidence Score Analysis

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

## 11. Overall V1 Interpretation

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

## 12. Limitations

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

## 13. Completed Follow-on Research Phases

### V2 — Architecture Comparison (Completed)

V2 compared the Custom CNN with ResNet18 and EfficientNet-B0 under a
standardized training and evaluation configuration. All three models
exhibited majority-class prediction behavior. Their 80% test accuracy
reflected the 80% Manipulated-class prevalence; balanced accuracy was
0.50 and ROC-AUC was approximately 0.50. No architecture was
established as a successful detector. Detailed results are documented
in `outputs/V2_Architecture_Comparison/comparison/V2_Final_Research_Conclusion.md`.

### V3 — Prediction Reliability Assessment (Exploratory; Completed)

V3 investigated a separate estimator of prediction-error risk using
controlled image-quality transformations and detector-response
features. The held-out estimator did not demonstrate dependable
prediction-correctness discrimination. Supplementary repeated
source-level cross-validation showed an exploratory dynamic-feature
signal, but the small source-image sample and correlated repeated folds
do not establish independent validation. Detailed results and
limitations are documented in
`outputs/V3_Prediction_Reliability/V3_Prediction_Reliability_Results.md`.

The completed V2 and V3 studies do not change the negative V1
conclusion: the V1 Custom CNN did not demonstrate convincing
discrimination on the held-out test split. Neither the detector nor
the separate reliability estimator is established as production-ready.
