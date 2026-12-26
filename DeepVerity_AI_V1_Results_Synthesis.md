# DeepVerity AI V1 — Experimental Results Synthesis

## 1. Overview

V1 evaluated a custom CNN for still-image facial manipulation detection
using the FaceForensics++ C23 dataset.

The eight core experiments were:
E1 Baseline, E2 Training Behaviour, E3 Compression and Resizing,
E4 Blur and Noise, E5 Augmentation, E6 Ablation Study,
E7 Error Analysis, and E8 Confidence Score Analysis.

## 2. Dataset and Evaluation

- Total images: 4,500
- Training: 3,100 images
- Validation: 700 images
- Testing: 700 images
- Authentic class (label 0): 20%
- Manipulated class (label 1): 80%
- Test split: 140 authentic and 560 manipulated images
- Split strategy: source-group separation to avoid source-group overlap
- Baseline threshold: 0.82, selected on validation data
- Random seed: 42

## 3. E1 — Baseline

At the validation-selected threshold of 0.82:

- Test accuracy: 23.57%
- Balanced accuracy: 49.82%
- Recall: 6.07%
- Specificity: 93.57%
- FPR: 6.43%
- FNR: 93.93%
- ROC-AUC: 0.5187
- TN: 131, FP: 9, FN: 526, TP: 34

At threshold 0.50, the model predicted every test image as manipulated.
Accuracy was 80%, but balanced accuracy was 50%, demonstrating the
influence of class imbalance.

## 4. E2 — Training Behaviour

- Epochs run: 14
- Epoch with lowest validation loss: 7
- Early stopping: Yes
- Train loss at best epoch: 0.511952
- Validation loss at best epoch: 0.501002
- Loss gap (validation minus training): -0.01095

The observed training dynamics did not establish effective
class discrimination.

## 5. E3 — Compression and Resizing

JPEG compression at tested quality levels produced very small changes
in classification metrics.

Stronger resizing changed the model's prediction behavior:
- At resize scale 0.35, FNR was 86.07% and FPR was 14.29%.
- At resize scale 0.25, FNR was 85.89% and FPR was 14.29%.

These changes did not establish improved discrimination.
Balanced accuracy remained approximately 0.50 and ROC-AUC remained
near 0.51.

## 6. E4 — Blur and Noise

Mild blur and tested noise conditions caused very small metric changes.

Stronger blur changed the classification behavior:
- Blur sigma 2: FNR 85.89%, FPR 14.29%.
- Blur sigma 3: FNR 81.79%, FPR 18.57%.

The lower FNR was accompanied by higher FPR. This is a change in
operating behavior, not evidence of better overall discrimination.
ROC-AUC remained close to 0.51.

## 7. E5 — Augmentation

The standard augmentation variant achieved 80% test accuracy,
but predicted every test image as manipulated.

- Balanced accuracy: 0.50
- Recall: 100%
- Specificity: 0%
- ROC-AUC: 0.505638

Accuracy alone is therefore misleading in this imbalanced test set.
The results do not demonstrate improved class discrimination.

## 8. E6 — Ablation Study

The evaluated variants were:
- Full model
- No batch normalization
- No dropout
- Average pooling

The no-batch-normalization variant had:
- Accuracy: 45.86%
- Balanced accuracy: 50.36%
- ROC-AUC: 0.505555

The no-dropout variant had:
- Accuracy: 79.57%
- Balanced accuracy: 50.00%
- ROC-AUC: 0.508591

The average-pooling variant had:
- Accuracy: 80.00%
- Balanced accuracy: 50.00%
- ROC-AUC: 0.490223

No ablation variant demonstrated convincing discrimination above
the approximately chance-level balanced accuracy and ROC-AUC observed
in this evaluation.

## 9. E7 — Error Analysis

At the baseline threshold:
- False positives: 9
- False negatives: 526
- FPR: 6.43%
- FNR: 93.93%

Manipulated-image error rates by method:
- Deepfakes: 93.57%
- Face2Face: 95.00%
- FaceShifter: 93.57%
- FaceSwap: 93.57%

The error galleries and confusion matrix demonstrate that the model
missed manipulated images across the evaluated methods.

Condition changes such as stronger resizing and blur altered error
rates, but did not establish reliable detection.

## 10. E8 — Confidence Score Analysis

- Threshold: 0.82
- Confident threshold: 0.90
- Mean confidence for correct predictions: 0.326214
- Mean confidence for incorrect predictions: 0.207023
- Confident predictions: 0
- Confident errors: 0
- Raw-score Brier score (descriptive): 0.159984
- Raw-score ECE (descriptive): 0.002040

Raw sigmoid scores were not calibrated probabilities. No calibrator
was fitted. ECE depends on binning and sample size and must not be
interpreted as proof of good calibration.

The score distributions showed similar scores among correct and
incorrect predictions within the predicted outcome groups.

## 11. Overall Findings

The V1 Custom CNN did not demonstrate reliable still-image facial
manipulation detection on the evaluated test split.

The 80% test accuracy observed at threshold 0.50 and in some
experimental variants resulted from predicting all or nearly all
samples as manipulated. Balanced accuracy and ROC-AUC remained
approximately chance-level.

Controlled image degradation altered prediction behavior, but
these changes did not establish improved discrimination.

The confidence analysis did not establish useful prediction
reliability. These findings indicate that a stronger detector and
further controlled evaluation are needed before developing or
claiming an effective prediction-reliability estimator.

## 12. Limitations

- The reported evaluation uses one seed (42).
- The test dataset is class-imbalanced.
- Metrics are based on one test split.
- Small changes in condition-specific metrics may be unstable.
- Raw sigmoid scores were not calibrated.
- The detector's discrimination was weak, limiting conclusions about
  downstream reliability estimation.

## 13. Next Research Direction

V2 will compare the Custom CNN against ResNet18 and EfficientNet-B0
under a controlled and comparable evaluation setup.

V3 will investigate a separate prediction-error-risk/reliability
estimator only after a detector with meaningful discriminative
performance is established.

---

## Dataset Integrity Audit — Corrected Manifest (2026-12-26)

### Corrected Manifest Comparison

The original manifest (`manifest.csv`) was compared record-by-record with
the corrected manifest (`manifest_corrected.csv`).

- Both manifests contain 4,500 rows.
- Image paths are identical in the same row order.
- All non-ID fields are identical, including labels, label names, methods,
  video IDs, group IDs, split assignments, frame indices, quality values,
  and dataset identifiers.
- The original manifest contains 2,606 unique sample IDs.
- The corrected manifest contains 4,500 unique sample IDs.
- The corrected manifest resolves the sample-ID uniqueness issue without
  changing image paths or other metadata.

### Duplicate Record Audit

The corrected manifest was checked for duplicate identifiers and records:

| Validation | Result |
|---|---:|
| Total manifest rows | 4,500 |
| Duplicate sample IDs | 0 |
| Duplicate image paths | 0 |
| Duplicate records by (split, video_id, method, frame_index) | 0 |
| Duplicate groups by (split, group_id, method, frame_index) | 638 |

The 638 group-key duplicate groups each contain exactly two records.
Every pair has two distinct video IDs, sample IDs, and image paths.
The records correspond to directional video pairs such as
`Deepfakes__035_036` and `Deepfakes__036_035`, which share the source
group ID `035_036`.

These are distinct paired-video records rather than duplicate image paths.
No records were removed.

### Split Isolation and File Availability

| Validation | Result |
|---|---:|
| Unique source groups | 45 |
| Source groups appearing in multiple splits | 0 |
| Training images | 3,100 |
| Validation images | 700 |
| Test images | 700 |
| Existing image files | 4,500 |
| Missing image files | 0 |

### Class Distribution

| Split | Authentic (0) | Manipulated (1) | Total |
|---|---:|---:|---:|
| Train | 620 | 2,480 | 3,100 |
| Validation | 140 | 560 | 700 |
| Test | 140 | 560 | 700 |
| Total | 900 | 3,600 | 4,500 |

All splits retain the 20% authentic and 80% manipulated class distribution.

### Audit Conclusion

The corrected manifest passed the checks for sample-ID uniqueness,
image-path uniqueness, video-frame record uniqueness, source-group
split isolation, and image-path existence.

The repeated group-key records were explained by distinct directional
video records within the same source-pair group. These findings support
the integrity of the specific checks performed; they do not establish
the absence of every possible form of dataset bias or leakage.

All checks were performed read-only. No dataset files or records were modified.
