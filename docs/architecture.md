# Architecture

## Why a Hybrid Architecture

A prompt-only multimodal workflow is fast to prototype, but it is difficult to validate for industrial crack inspection because tiny cracks can be lost during image resizing, compression, or prompt interpretation. Production inspection should use a hybrid architecture where each component has a narrow, measurable responsibility.

## End-to-End Flow

```text
1. Industrial camera / uploaded ROI
2. Image quality gate
3. ROI normalization and optional tiling
4. Visual evidence extraction
   4.1 supervised detector / segmenter for known defects
   4.2 anomaly detector for unknown defects
   4.3 traditional CV line-enhancement when useful
5. Measurement and calibration
6. Image-case retrieval
7. SOP/FMEA/manual/work-order retrieval
8. Severity and escalation rule engine
9. LLM/VLM structured report generation
10. Human review, storage, and feedback
```

## Component Responsibilities

### 1. Image Quality Gate

Reject or flag images before diagnosis when visual evidence is unreliable.

Recommended checks:

- blur score below threshold;
- overexposure or underexposure ratio above threshold;
- ROI crop mismatch or part-position drift;
- missing calibration marker or invalid scale;
- occlusion, oil contamination, or reflection hotspot;
- image resolution below the minimum crack-detection requirement.

The quality gate should output a status such as `pass`, `warning`, or `fail`. Failed images should trigger recapture instead of forcing a model answer.

### 2. Supervised Detector / Segmenter

Use this path for known defect categories:

- crack;
- scratch;
- pit;
- dent;
- corrosion;
- missing adhesive or sealant;
- weld defect;
- edge chipping.

Recommended outputs:

- bounding box;
- segmentation mask;
- detection score;
- class label;
- model version;
- tile ID if tiled inference is used.

Crack use cases should prefer segmentation or skeleton-based post-processing over classification-only models because severity usually depends on physical size and location.

### 3. Anomaly Detector

Use an anomaly detector as a safety net for rare, unknown, or insufficiently labeled defects. It should be trained mostly or entirely from normal images collected under stable production conditions.

Recommended outputs:

- image-level anomaly score;
- pixel-level heatmap;
- anomalous region candidates;
- threshold version;
- model version.

This layer is especially useful when defect classes are incomplete or production introduces new failure modes.

### 4. Measurement Layer

Convert visual evidence into engineering facts.

Recommended measurements:

- crack length in millimeters;
- maximum crack width in millimeters;
- area in square millimeters;
- orientation angle;
- distance to seal edge, weld seam, bore, hole, or other critical features;
- whether the defect intersects a critical zone.

Measurements should use calibrated pixel-to-millimeter conversion. If calibration is missing, mark severity as requiring human review instead of inventing dimensions.

### 5. Image Retrieval

Use embeddings to retrieve similar historical ROI cases.

Recommended indexed fields:

- ROI image embedding;
- defect label;
- severity;
- final human decision;
- maintenance action;
- false-positive reason;
- product model;
- camera station;
- model versions used during original inspection.

Image retrieval helps distinguish cracks from scratches, reflections, oil streaks, texture lines, and machining marks.

### 6. Text RAG

Retrieve evidence from documents before generating maintenance recommendations.

Recommended sources:

- SOPs;
- FMEA;
- maintenance manuals;
- quality standards;
- historical work orders;
- nonconformance reports;
- engineering deviation approvals.

The LLM should cite or reference retrieved document IDs and rule IDs in the output metadata.

### 7. Rule Engine

Severity and escalation should be deterministic whenever possible.

Example policy:

```text
If defect is crack
and location is seal surface
and crack length >= 20 mm
then severity = L3,
action = immediate reinspection / hold,
maintenance = replace sealing component,
escalation = engineer approval required.
```

The rule engine should produce a machine-readable result and the LLM should only explain it.

### 8. LLM/VLM Report Generator

Use the multimodal or language model to:

- generate schema-compliant JSON;
- summarize visual findings;
- explain the risk in operator-friendly language;
- merge detector output, measurement output, retrieved cases, and SOP rules;
- ask for recapture or human review when evidence is weak.

The report generator should not override hard safety rules.

## Deployment Topology

```text
Edge station
  - image acquisition
  - quality gate
  - fast detector/segmenter
  - optional anomaly model
  - local buffering

Backend inference service
  - heavier models
  - embedding retrieval
  - RAG retrieval
  - rule engine
  - LLM/VLM reporting

Quality platform
  - review UI
  - MES/QMS/CMMS integration
  - model monitoring
  - retraining queue
```

## Decision Fusion Pattern

Recommended fusion order:

1. Reject invalid images.
2. Accept high-confidence known defects when detector and measurements agree.
3. Escalate cases where anomaly detector is high but known-defect detector is low.
4. Use image retrieval to identify likely false positives or similar historical defects.
5. Apply deterministic severity rules.
6. Require human review for high risk, uncertainty, or conflict.

Example fusion logic:

```text
if image_quality == fail:
    request_recapture
elif detector finds crack and measured length >= L3 threshold:
    severity = L3
    human_review_required = true
elif detector finds crack and anomaly_score is high:
    severity = rule_based_result
elif anomaly_score is high and detector is uncertain:
    severity = needs_review
else:
    severity = no_action_or_monitor
```
