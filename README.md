# Crack Detection Industrial Vision Blueprint

This repository documents a production-oriented architecture for industrial crack and defect inspection. It is designed for teams that currently use a multimodal API with prompt-only reasoning and want to evolve toward a measurable, auditable, and maintainable inspection system.

## Goal

Move from this fragile pattern:

```text
ROI screenshot -> multimodal prompt -> free-form answer/confidence
```

to this evidence-driven production pattern:

```text
ROI screenshot
  -> image quality gate
  -> defect detector / segmenter
  -> anomaly detector
  -> geometric measurement
  -> image-case retrieval
  -> SOP/FMEA/work-order RAG
  -> rule-based severity and escalation
  -> LLM/VLM structured report
  -> human review and continuous learning
```

The system should output actionable inspection results such as:

```json
{
  "defect": "crack",
  "severity": "L2",
  "risk": "seal failure risk",
  "action": "reinspect within 24 hours",
  "maintenance": "replace sealing component",
  "escalation": "engineering approval required when length exceeds 20 mm"
}
```

## Repository Structure

```text
.
├── README.md
├── configs/
│   ├── defect_taxonomy.yaml
│   ├── pipeline.example.yaml
│   └── severity_rules.yaml
├── docs/
│   ├── architecture.md
│   ├── data-and-labeling.md
│   ├── deployment-and-ops.md
│   ├── implementation-plan.md
│   ├── model-training.md
│   └── rag-and-rules.md
├── examples/
│   └── inspection_result.example.json
├── schemas/
│   └── inspection_result.schema.json
└── scripts/
    └── README.md
```

## Core Design Principles

1. **Do not use a general VLM as the only detector.** Use dedicated detection, segmentation, anomaly detection, and measurement components for visual evidence.
2. **Separate visual facts from maintenance decisions.** Visual models should provide locations, masks, anomaly heatmaps, scores, and measurements. Rules and retrieved maintenance knowledge should determine severity and action.
3. **Make every decision traceable.** Save model version, measurements, similar cases, SOP references, and rule IDs.
4. **Use LoRA/QLoRA for language behavior, not as the primary crack detector.** Fine-tune report generation and JSON adherence after the visual evidence pipeline is stable.
5. **Keep a human-in-the-loop for high-risk and uncertain cases.** L3 defects, low image quality, new anomaly clusters, and policy conflicts should require review.

## Recommended Production Architecture

See [docs/architecture.md](docs/architecture.md) for the full architecture.

High-level modules:

| Module | Responsibility |
| --- | --- |
| Image quality gate | Blur, exposure, ROI drift, occlusion, resolution, calibration checks |
| Supervised detector / segmenter | Known defects such as crack, scratch, pit, dent, corrosion, missing sealant |
| Anomaly detector | Unknown or rare defects using normal-reference learning |
| Measurement layer | Length, width, area, orientation, distance to critical regions |
| Image retrieval | Similar historical ROI cases and known false positives |
| Text RAG | SOP, FMEA, repair manual, quality standard, work-order retrieval |
| Rule engine | Severity, risk, deadline, escalation, release/hold decision |
| LLM/VLM report generator | JSON formatting, natural-language explanation, operator guidance |

## Implementation Roadmap

See [docs/implementation-plan.md](docs/implementation-plan.md) for a phased plan.

Suggested order:

1. Stabilize imaging and ROI capture.
2. Build the dataset and labeling workflow.
3. Train a supervised crack detector/segmenter.
4. Add anomaly detection as the unknown-defect safety net.
5. Add geometric measurements and calibration.
6. Add image retrieval and text RAG.
7. Implement severity rules and JSON schema validation.
8. Use the multimodal API for report generation and second-pass review.
9. Add LoRA/QLoRA only after enough verified report examples exist.
10. Build monitoring, retraining, and human-review loops.

## Configuration Files

- [configs/pipeline.example.yaml](configs/pipeline.example.yaml): end-to-end pipeline configuration example.
- [configs/defect_taxonomy.yaml](configs/defect_taxonomy.yaml): defect classes, aliases, output labels, and known false-positive types.
- [configs/severity_rules.yaml](configs/severity_rules.yaml): example crack severity, maintenance, and escalation policies.

## Output Contract

All automated inspection results should validate against [schemas/inspection_result.schema.json](schemas/inspection_result.schema.json). A complete example is available at [examples/inspection_result.example.json](examples/inspection_result.example.json).

## Minimum Viable Production Target

For critical crack inspection, treat these as starting targets and adjust to your risk tolerance:

| Area | Recommended target |
| --- | --- |
| Critical crack recall | >= 98% before production release |
| L3 critical-defect misses | 0 in validation set |
| JSON schema validity | >= 99.5% |
| Human review | Required for L3, low image quality, conflicting model signals, and unknown anomaly clusters |
| Traceability | Store model versions, rule IDs, retrieved references, source ROI, masks, and final human decision |
