
# DeepVerity AI — V2 Architecture Comparison: Final Conclusion

## Objective
V2 compared three architectures for still-image facial manipulation detection:
Custom CNN, ResNet18, and EfficientNet-B0.

## Experimental Setup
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

## Model Comparison

| Model | Parameters | Validation Accuracy | Validation Balanced Accuracy | Test Accuracy | Test Balanced Accuracy | Test ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Custom CNN | 421,570 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.4968 |
| ResNet18 | 11,177,538 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.5049 |
| EfficientNet-B0 | 4,010,110 | 0.8000 | 0.5000 | 0.8000 | 0.5000 | 0.4980 |

## Key Findings
1. All three models predicted every validation and test sample as Manipulated.
2. The observed 80% accuracy reflects the 80% prevalence of the Manipulated class.
3. Balanced accuracy was 0.50 for all three models.
4. Test ROC-AUC values were approximately 0.50, indicating near-chance discrimination.
5. Validation class-wise mean probabilities were nearly identical for Authentic and Manipulated samples.
6. Probability variability analysis indicated highly concentrated output scores, especially for Custom CNN and EfficientNet-B0.
7. No architecture can be considered a successful detector based on these results.

## Conclusion
The V2 architecture comparison was completed operationally, including model training,
checkpoint verification, validation and test evaluation, probability diagnostics,
and consolidated result generation.

However, the current trained models exhibit majority-class prediction collapse.
Consequently, the experiment does not establish effective facial manipulation
classification or a reliable winning architecture.

The findings should be reported transparently as a negative experimental result.
Further investigation of the training behavior and class discrimination is needed
before making performance claims.

## Transition to V3 — Completed Exploratory Follow-on
The subsequent V3 exploratory study investigated whether controlled image-quality
degradations and detector-response measurements could provide additional
information for assessing prediction reliability. The completed V3 protocol,
results, and limitations are documented in
`outputs/V3_Prediction_Reliability/V3_Prediction_Reliability_Results.md`.
