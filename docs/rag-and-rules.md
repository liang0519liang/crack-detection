# RAG and Rule Engine Guide

## Purpose

RAG and rules should transform visual evidence into reliable operational guidance. They should not be used as a substitute for visual detection.

## Text RAG Sources

Recommended document collections:

- standard operating procedures;
- FMEA;
- maintenance manuals;
- quality inspection standards;
- engineering deviation approvals;
- work orders;
- historical nonconformance reports;
- customer complaint analyses.

## Document Metadata

Each chunk should include:

```json
{
  "document_id": "SOP-SEAL-CRACK-002",
  "document_type": "SOP",
  "version": "2026.05",
  "effective_date": "2026-05-01",
  "product_scope": ["A12", "A13"],
  "station_scope": ["seal_surface_inspection"],
  "defect_scope": ["crack"],
  "approval_status": "approved"
}
```

## Retrieval Policy

Use filters before semantic search:

1. product model;
2. station;
3. ROI type;
4. defect type;
5. effective document version;
6. approval status.

The report generator should not cite expired or unapproved documents unless explicitly configured for investigation mode.

## Rule Engine Design

Rules should be stored as configuration or database records, not hard-coded only in prompts.

Rule inputs:

- defect class;
- location;
- measurements;
- anomaly score;
- image quality;
- critical-zone intersection;
- similar case outcome;
- product model;
- station;
- SOP version.

Rule outputs:

- severity;
- risk;
- action;
- maintenance;
- escalation;
- review requirement;
- deadline;
- rule ID.

## Example Rule Pattern

```yaml
- id: SEAL_CRACK_L3_LENGTH_20MM
  when:
    defect: crack
    location: seal_surface
    min_length_mm: 20
  then:
    severity: L3
    risk: High seal failure risk
    action: Immediate reinspection and hold
    maintenance: Replace sealing component
    escalation: Engineer approval required before release
    human_review_required: true
```

## LLM Prompt Contract

The report generator should be instructed to:

- obey the rule-engine result;
- never invent thresholds;
- state uncertainty when evidence is insufficient;
- return only schema-valid JSON in API mode;
- include retrieved document IDs and similar case IDs;
- require human review when model signals conflict.

## Conflict Handling

Examples:

| Conflict | Recommended behavior |
| --- | --- |
| Detector says crack, anomaly score low | Use detector and measurements; mark evidence conflict |
| Detector uncertain, anomaly score high | Human review and unknown anomaly workflow |
| Missing calibration | Do not assign size-based severity automatically |
| SOP retrieval missing | Use conservative review path |
| Similar cases mostly false positives | Lower confidence but preserve review if critical zone is involved |
