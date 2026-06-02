# Implementation Plan

## Phase 0: Imaging and ROI Stabilization

Before model work, verify the image source.

Tasks:

1. Fix camera position, lens, working distance, trigger timing, and exposure.
2. Choose lighting that makes cracks visible, such as dark-field, coaxial, or polarized lighting when appropriate.
3. Define ROI templates for each product and camera station.
4. Add pixel-to-millimeter calibration.
5. Capture OK, NG, and borderline samples under real production conditions.
6. Record metadata: product model, station, camera ID, lighting, exposure, operator, shift, and final decision.

Exit criteria:

- ROI position is stable;
- repeat images of the same part have predictable alignment;
- calibration can convert pixels to millimeters;
- failed image-quality conditions are known.

## Phase 1: Dataset and Labeling

Build the dataset before training.

Recommended labels:

- defect class;
- bounding box;
- segmentation mask for cracks;
- severity label after engineering review;
- physical measurements where available;
- false-positive category;
- final maintenance action;
- reviewer identity and timestamp.

Dataset split:

- train: 70%;
- validation: 15%;
- test: 15%;
- keep the test set frozen and production-like.

Important rule: split by part, batch, or acquisition session when possible to avoid leakage from nearly identical frames.

## Phase 2: Baseline Visual Models

Train two baselines in parallel.

### Baseline A: Known-Defect Detector / Segmenter

Use for labeled cracks and known surface defects.

Outputs:

- `defect_class`;
- `bbox`;
- `mask`;
- `score`;
- `model_version`.

### Baseline B: Anomaly Detector

Use for unknown defects and low-label regimes.

Outputs:

- `anomaly_score`;
- `anomaly_heatmap`;
- `threshold_version`;
- `model_version`.

Exit criteria:

- critical crack recall meets release threshold on the frozen test set;
- false positives are categorized and reviewed;
- models produce stable metadata and artifacts.

## Phase 3: Measurement and Rule Engine

Add deterministic engineering logic.

Tasks:

1. Convert masks to skeletons for crack length estimation.
2. Estimate maximum width and area.
3. Detect whether the crack intersects a critical zone.
4. Apply threshold rules from `configs/severity_rules.yaml`.
5. Validate output against `schemas/inspection_result.schema.json`.

Exit criteria:

- severity is derived from explicit evidence;
- every rule decision includes a rule ID;
- missing measurement data triggers review instead of hallucination.

## Phase 4: Retrieval-Augmented Reporting

Add image and text retrieval.

Image retrieval:

- compute embeddings for each ROI;
- index verified historical cases;
- retrieve similar cracks, scratches, reflections, and false positives.

Text RAG:

- chunk SOPs, FMEA, repair manuals, and work orders;
- attach metadata such as document ID, version, effective date, and product scope;
- retrieve only documents matching product, station, and defect type.

Exit criteria:

- report output includes similar case IDs and document references;
- report generator refuses unsupported maintenance actions;
- retrieved documents are versioned and auditable.

## Phase 5: LLM/VLM Report Generation

Use the model for communication and structure, not unchecked diagnosis.

Input to the report generator:

- original ROI or annotated ROI;
- detector result;
- anomaly result;
- measurements;
- similar cases;
- retrieved SOP/FMEA snippets;
- rule-engine result;
- target JSON schema.

Output:

- valid JSON;
- short operator summary;
- maintenance recommendation;
- review requirement;
- evidence references.

Exit criteria:

- JSON validity >= target;
- hallucination rate is measured;
- severity/action agrees with rule engine;
- high-risk cases require review.

## Phase 6: LoRA / QLoRA Fine-Tuning

Only start fine-tuning after you have verified examples.

Good fine-tuning target:

```text
visual evidence + retrieved evidence + rule result -> compliant inspection report
```

Poor fine-tuning target:

```text
raw ROI -> final safety decision
```

Minimum training examples:

- several hundred verified reports for a pilot;
- thousands for robust multi-product behavior;
- include negative cases, false positives, low-quality images, and uncertain cases.

## Phase 7: Production Monitoring and Continuous Learning

Monitor:

- defect recall and false negatives;
- false-positive burden;
- image-quality failure rate;
- anomaly-score drift;
- embedding cluster drift;
- human override rate;
- JSON schema validity;
- latency and uptime;
- model/rule/document version usage.

Retraining loop:

1. Collect production misses and overrides.
2. Label and approve samples.
3. Add to evaluation first, then training.
4. Retrain candidates.
5. Run regression tests against frozen and recent production sets.
6. Deploy by versioned rollout.
