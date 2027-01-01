# DeepVerity AI — V3 Prediction Reliability Results

**Status:** Exploratory analysis completed. These results do not establish a production-ready reliability estimator.

## Objective and protocol

V3 investigated whether changes in a frozen detector's responses to controlled image-quality transformations could provide signals about the risk that its original prediction was incorrect. The transformations were JPEG compression, blur, Gaussian noise, and resizing, each at Low, Medium, and High severity.

The response study used 50 sampled source images. Each source image generated 12 altered versions, producing 600 altered-image response records. Source-level grouping was retained when separating estimator training and held-out evaluation data.

## Detector response findings

- Prediction Consistency (PC): 100%; predicted classes remained unchanged across the tested variants.
- Confidence Shift (CS): negligible.
- Feature Similarity (FS): approximately 1.0.
- Quality Sensitivity (QS): little measurable response variation under the tested transformations.

Because the detector exhibited majority-class prediction collapse, unchanged predictions must not be interpreted as meaningful robustness or correctness.

## Held-out reliability estimator

The grouped estimator split used 40 source images (480 records) for training and 10 source images (120 records) for testing, with no source overlap.

| Configuration | Accuracy | Balanced accuracy | ROC-AUC | Interpretation |
|---|---:|---:|---:|---|
| A — Original confidence | 0.2000 | 0.3333 | 0.5238 | Weak reliability estimation |
| B — Calibrated confidence | 0.3000 | 0.5000 | 0.5238 | Nearly constant calibrated probabilities |
| C — Confidence + static quality | 0.4000 | 0.3810 | 0.4286 | No meaningful discrimination demonstrated |
| D — Static + dynamic features | 0.4000 | 0.3810 | 0.4263 | No improvement over C observed |
| E — Abstention threshold 0.60 | — | — | — | Coverage 0.50; selective accuracy 0.20; selective risk 0.80 |

The held-out evaluation did not demonstrate dependable prediction-correctness discrimination. The tested abstention threshold did not effectively filter incorrect predictions.

## Supplementary source-level repeated cross-validation

A supplementary repeated stratified 5-fold cross-validation analysis was conducted with 10 repeats on the same 50 source images. These results are separate from the held-out A–E configurations.

| CV configuration | Mean ROC-AUC | Mean balanced accuracy |
|---|---:|---:|
| CV-A — Confidence only | 0.5124 | 0.4940 |
| CV-B — Dynamic features | 0.6016 | 0.5640 |
| CV-C — Combined features | 0.5616 | 0.5280 |

Dynamic features had a mean AUC difference of +0.0892 versus confidence-only across repeat-level comparisons, positive in 9/10 repeats. The repeats reuse the same 50 source images; fold-level comparisons are correlated. This is descriptive exploratory evidence, not independent statistical confirmation or a formal confidence interval.

## Limitations and conclusion

- The underlying detector exhibited class-collapse behavior.
- Only 50 independent source images were used; the held-out split contained 10 source images.
- Multiple degradation records from a source image are correlated.
- The evaluated estimator configurations did not demonstrate dependable held-out discrimination.
- The supplementary cross-validation signal requires confirmation using a larger, independent source-image sample and a better-discriminating detector.

**Defensible conclusion:** Under the evaluated sample and detector configuration, controlled image-quality degradations produced minimal changes in detector confidence and feature representations. The investigated confidence- and response-based reliability estimators did not demonstrate dependable prediction-correctness discrimination. These preliminary results motivate further evaluation using a better-discriminating detector and a larger source-image-independent sample.

See the full academic report for methodology, detailed interpretation, limitations, and appendices.
