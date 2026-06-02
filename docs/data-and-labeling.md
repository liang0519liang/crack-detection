# Data and Labeling Guide

## Data Model

Every sample should store image, label, measurement, and operational metadata.

Recommended fields:

```json
{
  "image_id": "ROI_20260601_0001",
  "product_model": "A12",
  "camera_id": "CAM-SEAL-01",
  "station": "seal_surface_inspection",
  "lighting": "darkfield",
  "exposure_us": 1200,
  "roi_type": "seal_surface",
  "defect": "crack",
  "severity": "L2",
  "length_mm": 13.2,
  "max_width_mm": 0.11,
  "mask_path": "masks/ROI_20260601_0001.png",
  "final_action": "reinspect_within_24h",
  "verified_by": "engineer",
  "review_status": "approved"
}
```

## Label Types

Use multiple label layers because each layer supports a different model or rule.

| Label | Purpose |
| --- | --- |
| Image-level OK/NG | Anomaly detection and reporting |
| Defect class | Detection and taxonomy |
| Bounding box | Fast localization |
| Segmentation mask | Crack length, width, area, and accurate localization |
| Critical-zone mask | Risk logic and escalation |
| Severity | Supervised severity analysis and validation |
| Maintenance action | Report generation and work-order suggestions |
| False-positive reason | Retrieval and model improvement |

## Recommended Labeling Workflow

1. Operator or system captures ROI.
2. Labeler marks candidate defects.
3. Engineer validates crack masks and severity.
4. QA validates maintenance action and final disposition.
5. Sample is locked with a reviewer and timestamp.
6. Disagreements are stored as review metadata.

## Data Volumes

Suggested starting points:

| Objective | Starting data target |
| --- | --- |
| Normal anomaly model | 100-500 OK images per station/product setup |
| Crack detector baseline | 100-300 labeled crack images per major crack appearance |
| Crack segmentation | 100-500 high-quality masks |
| Severity classifier/validator | 50-100 reviewed examples per severity level |
| Report fine-tuning | 500-3000 verified evidence-to-report examples |

## Negative and False-Positive Classes

Do not collect only obvious cracks. Include confusing non-crack patterns:

- scratches;
- oil streaks;
- machining marks;
- reflection lines;
- dust or fibers;
- parting lines;
- texture boundaries;
- edge shadows;
- compression artifacts;
- ROI cropping errors.

These cases are critical for reducing false alarms.

## Dataset Versioning

Version the dataset with:

- image manifest hash;
- annotation version;
- label schema version;
- reviewer policy version;
- train/validation/test split file;
- excluded sample list and reason.

Never silently overwrite historical labels used for released model validation.
