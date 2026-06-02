# Deployment and Operations

## Runtime Services

Recommended services:

| Service | Responsibility |
| --- | --- |
| Capture service | Store original image, ROI, metadata, and calibration info |
| Quality service | Blur, exposure, ROI drift, and occlusion checks |
| Detection service | Known-defect detection and segmentation |
| Anomaly service | Unknown-defect anomaly scoring and heatmaps |
| Measurement service | Physical crack measurements and critical-zone intersection |
| Retrieval service | Image case retrieval and document RAG |
| Rule service | Severity, action, escalation, and review decision |
| Report service | LLM/VLM JSON report and explanation |
| Review service | Human approval, override, and feedback collection |

## Versioning

Every inspection result should include:

- detector model version;
- anomaly model version;
- embedding model version;
- rule-set version;
- document index version;
- report prompt or fine-tuned model version;
- schema version.

## Monitoring

Production dashboards should track:

- image-quality failure rate;
- defect distribution by product and station;
- detector confidence distribution;
- anomaly-score distribution;
- false-positive review rate;
- human override rate;
- L3 count and closure status;
- report JSON validity;
- latency per service;
- model drift by embedding clusters.

## Human Review Policy

Require review for:

- L3 severity;
- low image quality;
- missing calibration;
- unknown anomaly above threshold;
- detector/anomaly conflict;
- rule/document retrieval conflict;
- new defect cluster;
- any case that would release a high-value or safety-critical part after a borderline decision.

## Rollout Strategy

1. Shadow mode: run the system without affecting production decisions.
2. Assist mode: show recommendations to inspectors but require manual disposition.
3. Gated automation: allow automatic pass for low-risk OK cases, keep NG and uncertain cases in review.
4. Controlled automation: automate routine decisions with audit sampling.
5. Continuous validation: compare model decisions to later field failures and rework outcomes.

## Incident Response

If a critical miss is discovered:

1. Freeze the image, model outputs, rules, retrieved docs, and final decision.
2. Add the case to a critical regression set.
3. Determine whether the root cause is image quality, labeling gap, model failure, rule gap, or report hallucination.
4. Patch the responsible component.
5. Re-run full regression before redeployment.
