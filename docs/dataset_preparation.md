# FaceForensics++ Dataset Preparation and Validation

## 1. Overview

This document describes the dataset preparation, source-pair grouping, train-validation-test splitting, frame extraction, manifest standardization, and integrity validation performed for the DeepVerity AI project.

The primary dataset selected for this research is FaceForensics++ (C23).

The remote dataset subset was prepared to support still-image facial manipulation detection using a leakage-aware evaluation workflow.

## 2. Dataset Configuration

| Parameter | Configuration |
|---|---|
| Dataset | FaceForensics++ |
| Compression level | C23 |
| Selected source pairs | 45 |
| Total videos | 450 |
| Categories | 5 |
| Frames per video | 10 |
| Total extracted frames | 4,500 |
| Target train split | Approximately 70% of source pairs |
| Target validation split | Approximately 15% of source pairs |
| Target test split | Approximately 15% of source pairs |
| Split seed | 42 |

## 3. Dataset Categories

The selected dataset subset contains the following categories:

| Category | Label | Description |
|---|---:|---|
| Original | 0 | Authentic facial images |
| Deepfakes | 1 | Manipulated facial images |
| Face2Face | 1 | Manipulated facial images |
| FaceShifter | 1 | Manipulated facial images |
| FaceSwap | 1 | Manipulated facial images |

The classification task is binary:

- **Authentic = 0**
- **Manipulated = 1**

## 4. Source-Pair Grouped Dataset Split

The dataset was split at the source-pair level to reduce the risk of source-video leakage across train, validation, and test sets. The target allocation was approximately 70%/15%/15%; because source pairs were assigned as whole groups, the realized allocation was 31/45 (68.89%) for training, 7/45 (15.56%) for validation, and 7/45 (15.56%) for testing.

| Split | Source Pairs | Videos | Extracted Frames |
|---|---:|---:|---:|
| Train | 31 | 310 | 3,100 |
| Validation | 7 | 70 | 700 |
| Test | 7 | 70 | 700 |
| **Total** | **45** | **450** | **4,500** |

Each source pair was assigned entirely to one split.

The split was generated using seed 42.

## 5. Category Distribution

### Video Distribution

| Category | Train | Validation | Test | Total |
|---|---:|---:|---:|---:|
| Original | 62 | 14 | 14 | 90 |
| Deepfakes | 62 | 14 | 14 | 90 |
| Face2Face | 62 | 14 | 14 | 90 |
| FaceShifter | 62 | 14 | 14 | 90 |
| FaceSwap | 62 | 14 | 14 | 90 |
| **Total** | **310** | **70** | **70** | **450** |

### Extracted Frame Distribution

| Category | Train | Validation | Test | Total |
|---|---:|---:|---:|---:|
| Original | 620 | 140 | 140 | 900 |
| Deepfakes | 620 | 140 | 140 | 900 |
| Face2Face | 620 | 140 | 140 | 900 |
| FaceShifter | 620 | 140 | 140 | 900 |
| FaceSwap | 620 | 140 | 140 | 900 |
| **Total** | **3,100** | **700** | **700** | **4,500** |

## 6. Frame Extraction

Ten uniformly sampled frames were extracted from each selected video.

| Parameter | Value |
|---|---|
| Total videos processed | 450 |
| Frames per video | 10 |
| Total extracted images | 4,500 |
| Failed extraction operations | 0 |

The extracted frames were stored separately from the original video files.

## 7. Dataset Integrity and Leakage Audits

The following validations were completed:

- Source-pair records were audited for overlap.
- 90 source video IDs were checked for reuse between pairs.
- Each connected component contained exactly one pair and two source IDs.
- Source pairs were assigned entirely to one split.
- Video-to-split mapping was validated.
- Category distributions were checked across splits.
- All 4,500 extracted images were checked for unique file presence.
- All extracted images were successfully decoded during validation.
- Each video was verified to contain exactly 10 extracted frames.
- Binary labels were checked against the category definitions.
- The standardized manifest was validated.

### Audit Summary

| Validation | Result |
|---|---|
| Source-pair overlap audit | Passed |
| Source video reuse audit | Passed |
| Split isolation audit | Passed |
| Category distribution audit | Passed |
| Image uniqueness audit | Passed |
| Image decoding audit | Passed |
| Frame-count audit | Passed |
| Label validation | Passed |
| Manifest validation | Passed |

## 8. Standardized Dataset Manifest

The standardized manifest contains 4,500 records and 8 columns.

| Column | Description |
|---|---|
| image_path | Path to the extracted image |
| video_name | Source video filename |
| dataset | Dataset identifier |
| category | Facial manipulation category |
| label | Binary classification label |
| split | Train, validation, or test |
| source_group | Source-pair grouping identifier |
| frame_index | Extracted frame index |

The manifest supports reproducible dataset loading and split-aware model training.

## 9. Dataset Storage

The dataset artifacts were maintained separately in Google Drive during the preparation and audit workflow; they are not stored in this GitHub repository.

Root directory:

```text
/content/drive/MyDrive/DeepVerity_AI/datasets/FaceForensics++
```

Important directories:

```text
FaceForensics++/
├── remote_videos_45pairs/
├── remote_frames_10_per_video/
├── remote_pair_group_split_seed42.csv
├── remote_frame_manifest_standardized.csv
├── remote_dataset_split_category_audit.csv
├── remote_dataset_split_audit.csv
└── remote_dataset_category_audit.csv
```

The 4,500 extracted images and original MP4 videos are not committed to the GitHub repository because of their size.

## 10. Dataset Preparation Status

**Preparation milestone: completed and validated at the time of the recorded audit.**

The selected FaceForensics++ remote dataset subset was downloaded, split, processed, standardized, and audited. The documented audit recorded 4,500 readable images, 450 video groups, 10 frames per video, and no source-pair overlap across the three splits.

**Reproduction limitation:** The dataset, extracted frames, and manifests are external Google Drive artifacts and are not committed here. Their current availability at the documented Drive path is not guaranteed. Before rerunning an audit or training workflow, remount Drive, verify that the dataset directory and exact manifest file exist, and confirm that the manifest rows and image paths match the recorded configuration. The historical validation results do not prove that those external files are currently present.

This dataset preparation milestone establishes the recorded foundation for the V1 custom CNN implementation and controlled experiments.

---

*Document maintained as part of the DeepVerity AI research workflow. This file will be updated when dataset configuration or validation procedures change.*
