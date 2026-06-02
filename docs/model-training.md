# Model Training Guide

## Model Families

## 1. Supervised Detection and Segmentation

Use when labeled defect examples exist.

Recommended for:

- crack detection;
- crack segmentation;
- surface scratch detection;
- pit or corrosion localization;
- missing sealant or assembly defects.

Training recommendations:

- prefer segmentation for crack severity;
- use high-resolution tiling for thin cracks;
- preserve aspect ratio and calibration metadata;
- include hard negatives;
- evaluate by product, station, lighting condition, and defect size bucket.

Key metrics:

- recall for critical cracks;
- false-negative count;
- precision;
- mAP;
- Dice/IoU for masks;
- length measurement error;
- latency.

## 2. Anomaly Detection

Use when normal samples are abundant and defect classes are incomplete.

Recommended approaches:

- PatchCore-style patch memory;
- EfficientAD-style student-teacher anomaly detection;
- PaDiM/FastFlow-style feature distribution methods.

Training recommendations:

- train per station/product/lighting setup when appearance differs;
- use only verified OK images for normal-reference training;
- validate with known NG and hard negative samples;
- tune thresholds by cost of misses vs false alarms.

Key metrics:

- image-level AUROC;
- pixel-level AUROC;
- PRO/AUPRO;
- recall at operating threshold;
- false alarms per shift or per 1000 inspections.

## 3. Embedding Retrieval

Use for similar-case lookup, false-positive reduction, and operator evidence.

Recommended approach:

1. Crop or normalize ROI.
2. Compute embedding using a vision encoder.
3. Store embedding and metadata in a vector database.
4. Retrieve top-k similar cases at inference time.
5. Feed verified case summaries into the report generator.

Important metadata filters:

- product model;
- camera station;
- ROI type;
- lighting condition;
- final defect label;
- final maintenance action;
- review status.

## 4. LLM/VLM Report Generation

Use after visual evidence is available.

Recommended prompt inputs:

- detector output;
- anomaly score and heatmap summary;
- measurements;
- critical-zone intersection;
- similar case summaries;
- retrieved SOP/FMEA snippets;
- rule-engine output;
- JSON schema.

Evaluation:

- JSON parse success;
- schema compliance;
- severity agreement with rules;
- action agreement with SOP;
- hallucination rate;
- human edit distance;
- operator usefulness rating.

## Fine-Tuning Guidance

Use LoRA/QLoRA for report generation only after collecting reviewed examples.

Preferred training pair:

```text
Input: visual evidence + rule result + retrieved references
Output: approved JSON and short maintenance explanation
```

Avoid training the model to make unsupported safety decisions directly from the image when deterministic evidence and rules are available.

## Offline Evaluation Checklist

Before deployment, run these checks:

- frozen test-set metrics;
- low-light and reflection stress tests;
- small-crack size bucket metrics;
- false-positive challenge set;
- unknown anomaly challenge set;
- schema validation;
- latency and throughput;
- rollback test with previous model version;
- human-review workflow test.
