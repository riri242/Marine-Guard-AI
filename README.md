# MarineGuard AI

**AI-assisted underwater fishing gear detection and inspection**

MarineGuard AI is a computer vision research prototype developed by **Team Tech Orbit** as part of the Samsung Innovation Campus AI capstone project. It uses YOLO26n to detect and localize fishing nets and ropes in underwater imagery, helping reviewers identify potential ghost gear and prepare human-verified inspection reports.

The selected model is intended for imagery similar to the Bistrina environment represented in SeaClear. It is not validated for general use across marine locations.

[Launch MarineGuard AI](https://marineguard-techorbit.streamlit.app/)

## Features

- Single-image and multi-image inspection of JPG, JPEG and PNG files.
- Net and Rope detection with bounding boxes, class labels and confidence scores.
- Human verification of candidate detections through confirmation and rejection.
- Inspection history and saved review decisions.
- Structured inspection summaries, with optional Gemini 3.1 Flash-Lite narratives.
- Report editing and human approval before PDF export.
- CSV export of detection and review records, and JSON export of structured inspection data.

Model detections are suggestions, not confirmed findings. An image with no detections is not necessarily free of fishing gear.

## System overview

```text
Underwater images
        |
        v
YOLO26n detection (Net / Rope)
        |
        v
Human review and verification
        |
        v
Inspection records and structured summary
        |
        +--> Optional Gemini narrative
        |
        v
        +--> CSV detection records / JSON structured data
        |
        v
Human report review and approval
        |
        +--> Approved PDF inspection report
```

The Streamlit application runs the committed checkpoint directly through the shared inference module. No separate inference server or training dataset is required at runtime. Gemini is optional; structured summaries remain available without an API key. Raw images are not sent to Gemini.

## Dataset preparation

The selected original YOLO26n checkpoint was trained using the prepared **MarineGuard_YOLO_Fixed** dataset.

| Data source | Role |
|---|---|
| SeaClear Marine Debris Dataset | 2,133 training images and 178 validation images |
| CleanSea-derived samples | 193 additional training images |
| Additional background images | 300 negative training images |
| TrashCan 1.0 | 214-image external-domain diagnostic; not used for training |
| Roboflow Fishing Net Detection v3 | Investigated and excluded from training |

| Split | Images | Net annotations | Rope annotations |
|---|---:|---:|---:|
| Training | 2,626 | 1,067 | 2,055 |
| Validation | 178 | 7 | 71 |
| External diagnostic (TrashCan) | 214 | 127 | 117 |
| Total | 3,018 | 1,201 | 2,243 |

The prepared dataset contains 500 training background images and 100 validation background images (600 total), including the 300 additional training backgrounds listed above.

Target class mapping:

- **Net (0):** SeaClear net_plastic; TrashCan trash_net.
- **Rope (1):** SeaClear rope_fiber and rope_plastic; TrashCan trash_rope.

The research notebooks document annotation conversion, dataset verification, exploratory data analysis and separate source-camera splitting experiments. The original training/validation split is not established to be site-independent or camera-independent. The exact incorporation of the CleanSea-derived samples and additional backgrounds is not fully reconstructed. Raw datasets are not distributed in this repository.

## Model development

1. Prepared and verified underwater annotations in two-class YOLO format.
2. Screened YOLOv8n, YOLOv10n, YOLO11n, YOLO12n and YOLO26n, then compared two finalists.
3. Evaluated per-class metrics, qualitative detections, image resolution, confidence thresholds and inference speed.
4. Investigated an additional Roboflow dataset and evaluated a CleanSea-excluded training variant.
5. Conducted a separate SeaClear-only source-camera split experiment.
6. Retained the **original YOLO26n checkpoint** as the application model.

The original finalist training used the same prepared training/validation splits and consistent settings (640 × 640 input, batch size 8, SGD, initial learning rate 0.01, seed 42). Screening was configured for up to 20 epochs and finalist training for up to 30 epochs. The original YOLO26n run was interrupted during epoch 21; its best saved checkpoint was retained. Augmentations included HSV adjustments, translation, scaling, horizontal flipping and mosaic.

The later SeaClear-only cross-camera experiment used 1,461 training images and 850 validation images; its checkpoint is not deployed. Camera separation within Bistrina does not establish generalization to new locations.

### Selected model results

Recorded metrics on the original 178-image validation split:

| Metric | Overall | Net | Rope |
|---|---:|---:|---:|
| Precision | 69.72% | 45.01% | 94.43% |
| Recall | 66.75% | 85.71% | 47.78% |
| mAP50 | 53.34% | 40.80% | 65.80% |
| mAP50–95 | 32.71% | 29.94% | 35.47% |

Application inference uses 640px input and provisional class-specific confidence thresholds of **0.25 for Net** and **0.15 for Rope**.

### Internal and external evaluation

The [final Kaggle evaluation notebook](notebooks/model_development/07.2_final_model_evaluation_reporting%28Kaggle%29.ipynb) records the following metrics, including macro F1-score (the unweighted mean of the two class-wise F1-scores calculated from their reported precision and recall):

| Metric | Original validation (178 images) | TrashCan external diagnostic (214 images) |
|---|---:|---:|
| Precision | 69.72% | 1.59% |
| Recall | 66.75% | 4.11% |
| Macro F1-score | 61.24% | 2.29% |
| mAP50 | 53.34% | 0.51% |
| mAP50–95 | 32.71% | 0.175% |

The external results demonstrate a substantial cross-domain limitation. The original validation set contains only seven Net annotations, making class-specific estimates uncertain. TrashCan was consulted during development and should not be treated as an untouched final test. These object-detection metrics are distinct from the image-level benchmark below.

See [recorded research figures](reports/figures/README.md) and the [model development notebooks](notebooks/model_development/) for supporting evidence.

## Human vs. AI benchmark

A small exploratory benchmark compared four human reviewers with the selected YOLO26n model on the same 30 images sampled from the TrashCan external diagnostic split of MarineGuard_YOLO_Fixed (15 Net and 15 Rope images). Humans selected image-level classes in a standalone browser tool; YOLO26n used the highest-confidence detection (Top-1) with a uniform confidence threshold of 0.25 on CPU. The recorded sample results are:

| Method | Image-level accuracy | Average time per image | Total time (30 images) |
|---|---:|---:|---:|
| Human manual classification (mean, n=4) | 75.83% | 2.397 s | 71.91 s |
| YOLO26n Top-1 inference | 63.33% | 55.7 ms | 1.67 s |

The model produced at least one target-class detection in 26 of 30 images (86.7%). The recorded inference time was approximately 43× faster than the human classification baseline (97.7% lower measured time). This is **not** a measured reduction in complete inspection time: human verification, report preparation, upload/network latency and full application workflow timing were not measured. The four images without detections still contained labeled fishing gear. The benchmark does not establish localization accuracy or safe automatic exclusion of unflagged images.

Supporting notebooks: [benchmark kit preparation](scripts/experiment_prepare_benchmark_kit.ipynb) and [benchmark analysis and recorded results](scripts/experiment_analyze_benchmark_results.ipynb). Reviewer names and source CSV filenames are excluded from the published analysis; raw participant records and the ground-truth key should remain private. The small, positive-only sample and four reviewers limit generalization.

## Repository structure

```text
Marine-Guard-AI/
├── .github/workflows/           # Automated repository and model checks
├── .streamlit/                  # Streamlit configuration
├── app/
│   ├── assets/                  # Application assets
│   ├── components/              # Reusable interface components
│   ├── services/                # Storage, reporting and export
│   ├── state/                   # Application state and navigation
│   ├── views/                   # Home, inspection, history and reports
│   ├── inference.py             # Shared YOLO inference
│   ├── streamlit_app.py         # Application entry point
│   └── ui_theme.py              # Interface styling
├── models/
│   └── best.pt                  # Selected original YOLO26n checkpoint
├── notebooks/
│   ├── data_preparation/        # Exploration, conversion, verification, EDA
│   └── model_development/       # Model selection, experiments and evaluation
├── reports/
│   └── figures/                 # Recorded experimental figures
├── scripts/
│   ├── benchmark_batch.py
│   ├── experiment_prepare_benchmark_kit.ipynb
│   ├── experiment_analyze_benchmark_results.ipynb
│   ├── generate_report_figures.py
│   ├── reproduce_evaluation.py
│   ├── smoke_test_app.py
│   └── test_pdf_export.py
├── requirements.txt             # Application dependencies
├── requirements-research.txt    # Research and evaluation dependencies
└── packages.txt                 # Linux runtime packages
```

## Getting started

Use Python 3.11 (the version used in GitHub Actions). From the repository root:

```bash
git clone https://github.com/riri242/Marine-Guard-AI.git
cd Marine-Guard-AI
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install the application dependencies and run:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app/streamlit_app.py
```

The selected model is included at models/best.pt. The recorded SHA-256 is:

```text
2719a2bf1e07f922e70c65230871529ad1303b1f706e6f33beb98ad7812a2005
```

### Optional Gemini configuration

To enable AI-generated narratives, set the GEMINI_API_KEY environment variable or create .streamlit/secrets.toml locally with:

```toml
GEMINI_API_KEY = "your_api_key"
```

Do not commit credentials. Without a valid key, the application can generate deterministic structured summaries instead.

### Inspection storage

- **Session mode (default):** Temporary, per-visitor in-memory storage. Appropriate for public demos; inspection history is not guaranteed to survive a session ending or a server restart.
- **Local mode:** Set MARINEGUARD_STORAGE_MODE=local for single-user local SQLite persistence at local_data/marineguard.sqlite3. Do not enable shared local storage on a public deployment.

### Deployment

For Streamlit Community Cloud, select this repository, the main branch and app/streamlit_app.py as the entry point. Use requirements.txt for Python dependencies and packages.txt for Linux runtime packages. Configure GEMINI_API_KEY through deployment secrets only if optional narrative generation is desired. Keep the default session storage mode for public hosting.

## Research and reproducibility

Research dependencies are separate from the deployed application dependencies:

```bash
python -m pip install -r requirements-research.txt
```

To reproduce the selected checkpoint's evaluation, obtain the authorized original MarineGuard_YOLO_Fixed dataset with its data.yaml and images/labels train, val and test splits.

```bash
python scripts/reproduce_evaluation.py --dataset "path/to/MarineGuard_YOLO_Fixed" --checkpoint models/best.pt --expected-checkpoint-sha256 2719a2bf1e07f922e70c65230871529ad1303b1f706e6f33beb98ad7812a2005 --device cpu
```

The script checks dataset composition, label validity and exact cross-split image duplicates, records file hashes and evaluates the existing model. It does not retrain it.

The [model development notebooks](notebooks/model_development/) preserve the experimental history, including the final evaluation/reporting workflows. Some historical data-preparation notebooks contain hardcoded paths and destructive operations; review them and work on copies rather than executing them unchanged against original data. Full training reproduction from raw data has not been established.

## Testing and evaluation utilities

Run these commands from the repository root:

| Utility | Command |
|---|---|
| Model integration smoke test | python -m scripts.smoke_test_app |
| PDF export regression tests | python scripts/test_pdf_export.py |
| Local batch-processing benchmark | python -m scripts.benchmark_batch --images "path/to/images" --max-images 30 |
| Regenerate recorded research figures | python scripts/generate_report_figures.py |

The smoke test and batch benchmark use application dependencies; figure generation requires the research dependencies. Smoke testing checks integration, not detection accuracy. Batch benchmarking measures local image loading, inference, annotation and PNG encoding, not full browser-to-server response time.

The [benchmark preparation notebook](scripts/experiment_prepare_benchmark_kit.ipynb) and [analysis notebook](scripts/experiment_analyze_benchmark_results.ipynb) document the separate human-classification versus model-inference comparison. They require authorized local inputs and contain machine-specific paths; the preparation notebook recreates its output kit directory, so run it only on an appropriate working copy. Recorded results are not evidence of measured human-assisted workflow time savings.

## Limitations and future work

- Limited validation coverage, particularly for Nets, and weak external-domain performance.
- Additional independent marine locations, camera sources and representative annotations are needed.
- Incomplete reconstruction of the original additional training samples limits full training reproducibility.
- Numerical acceptance targets were not established before training; class-specific Net oversampling was not implemented.
- The small human-versus-model benchmark measured classification and inference time, not human-assisted inspection time or full deployed application latency.
- Gemini output requires human review and is not authoritative evidence of underwater conditions.

MarineGuard AI remains a research and demonstration prototype. Future work includes broader dataset coverage, stronger independent evaluation and measured human-review benefits.

## Team and attribution

Developed by **Team Tech Orbit** for the Samsung Innovation Campus AI capstone project.

The project uses Ultralytics YOLO, Streamlit, Google Gemini (optional), ReportLab and third-party underwater research datasets. Review the applicable Ultralytics AGPL-3.0 or commercial license and each dataset's license and redistribution terms before reuse or distribution of data or model weights. Do not publish unlicensed datasets, credentials or identifiable reviewer records.
