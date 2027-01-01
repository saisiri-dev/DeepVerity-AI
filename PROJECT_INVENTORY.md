# DeepVerity AI — Project Inventory

**Audit date:** 2027-01-01  
**Repository:** https://github.com/saisiri-dev/DeepVerity-AI  
**Google Drive project root:** `MyDrive/DeepVerity_AI`

## Project identity

**DeepVerity AI: A Deep Learning Approach for Still-Image Facial Manipulation Detection and Prediction Reliability Analysis**

## Google Drive backup — verified by user-run Colab inventory

| Area | Location | Audit result |
|---|---|---|
| V1 source package | `DeepVerity_AI_V1_Complete_Project.zip` | Valid ZIP; 32 Python files, 7 notebooks, 8 Markdown files, YAML configs, requirements and tests |
| Dataset | `datasets/FaceForensics++/` | Present; 5,540 files under the FaceForensics++ path, including 4,500 prepared frames |
| Dataset manifests and audits | `datasets/FaceForensics++/` | Standardized/corrected manifests, source-pair split and audit files found |
| V1 experiments | `outputs/experiments/` | E1–E8 result artifacts found |
| V1/V2 checkpoints | `outputs/`, `checkpoints/` | 42 checkpoint files found in the audit |
| V2 artifacts | `outputs/V2_Architecture_Comparison/` | Results, configuration and checkpoints found |
| V3 artifacts | `outputs/V3_Prediction_Reliability/` | 14 supporting files copied and verified |
| Academic report | `reports/DeepVerity_AI_Final_Academic_Report_Draft6.md` | Synchronized from GitHub; 70,651 bytes in Drive audit |
| Project inventory | `PROJECT_INVENTORY.md` | Created in Drive |

The V3 originals remain in their earlier comparison folder; the 14 files were copied into the dedicated V3 folder. Original files were not deleted.

## GitHub repository contents

The repository currently tracks these 10 files:

- `README.md`
- `.gitignore`
- `00_Colab_Master_Notebook_20_Cells.ipynb`
- `DeepVerity_AI_V1_Results_Synthesis.md`
- `docs/dataset_preparation.md`
- `reports/DeepVerity_AI_Final_Academic_Report_Draft6.md`
- `outputs/V2_Architecture_Comparison/logs/V2_training_config.json`
- `outputs/V2_Architecture_Comparison/comparison/V2_consolidated_architecture_comparison.csv`
- `outputs/V2_Architecture_Comparison/comparison/V2_Final_Research_Conclusion.md`
- `outputs/V3_Prediction_Reliability/V3_Prediction_Reliability_Results.md`

## Research status and interpretation

- **V1:** Custom CNN and eight core experiments (E1–E8) completed.
- **V2:** Custom CNN, ResNet18 and EfficientNet-B0 comparison completed.
- **V3:** Exploratory prediction-reliability assessment completed.
- The evaluated detectors exhibited majority-class collapse; the work does not establish a successful facial-manipulation detector or production-ready reliability estimator.
- Results and limitations are documented in the report and phase-specific result files.

## Reproducibility boundary

- The V1 source package and dataset are stored in Google Drive, not tracked in GitHub.
- V2/V3 executable pipelines and full generated experiment/checkpoint sets are not included in this 10-file GitHub repository.
- The committed Colab notebook is a guided legacy V1 workflow with supplementary audits, not a self-contained executable pipeline for all phases.
- A fresh GitHub clone alone is insufficient to reproduce all experiments. Use the archived Drive package, dataset and matching configuration/manifest versions.
- Historical inventory counts are snapshots from the 2027-01-01 user-run Drive audit, not live guarantees.

## Academic submission status

The report in GitHub is **Draft 6**, not an institution-approved final report. It has 33 numbered bibliography entries and documents V1, V2 and V3. The following institution-specific items remain intentionally unresolved and must be supplied/approved by the student, department or project guide:

1. Project guide's name and designation.
2. Department-approved wording.
3. Official academic year.
4. Official certificate page.
5. Institution-prescribed declaration and signature.
6. Acknowledgments.
7. Final pagination, table of contents, lists of figures/tables and required Word/PDF formatting.
8. Supervisor review and approval.

Do not fabricate names, signatures, certificate text, acknowledgments or approvals.

**Last cross-artifact review:** GitHub report length 70,288 characters, 1,411 lines and numbered references [1]–[33]. A Drive copy was downloaded from the GitHub raw URL and reported as 70,651 bytes. These measurements are not directly comparable (characters versus bytes); verify exact content equality using SHA-256 before declaring the two copies identical.
