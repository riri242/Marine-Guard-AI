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
- CSV export of detection and review records.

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
Human report review and approval
        |
        +--> PDF inspection report / CSV detection records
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
| External diagnostic (TrashCan) | 214 | — | — |

Target class mapping:

- **Net (0):** SeaClear net_plastic; TrashCan trash_net.
- **Rope (1):** SeaClear rope_fiber and rope_plastic; TrashCan trash_rope.

The research notebooks document annotation conversion, dataset verification, exploratory data analysis and source-camera splitting. The exact incorporation of the CleanSea-derived samples and additional backgrounds is not fully reconstructed. Raw datasets are not distributed in this repository.

## Model development

1. Prepared and verified underwater annotations in two-class YOLO format.
2. Screened YOLOv8n, YOLOv10n, YOLO11n, YOLO12n and YOLO26n, then compared two finalists.
3. Evaluated per-class metrics, qualitative detections, image resolution, confidence thresholds and inference speed.
4. Investigated an additional Roboflow dataset and evaluated a CleanSea-excluded training variant.
5. Conducted a separate SeaClear-only source-camera split experiment.
6. Retained the **original YOLO26n checkpoint** as the application model.

The original YOLO26n finalist run recorded 21 of its planned 30 epochs. The later SeaClear-only experiment used a different training distribution and its checkpoint is not deployed. Camera separation within Bistrina does not establish generalization to new locations.

### Selected model results

Recorded metrics on the original 178-image validation split:

| Metric | Overall | Net | Rope |
|---|---:|---:|---:|
| Precision | 69.72% | 45.01% | 94.43% |
| Recall | 66.75% | 85.71% | 47.78% |
| mAP50 | 53.34% | 40.80% | 65.80% |
| mAP50–95 | 32.71% | 29.94% | 35.47% |

Application inference uses 640px input and provisional class-specific confidence thresholds of **0.25 for Net** and **0.15 for Rope**.

The TrashCan external diagnostic achieved **0.175% mAP50–95**, demonstrating a substantial cross-domain limitation. The original validation set contains only seven Net annotations, making class-specific estimates uncertain. TrashCan was consulted during development and should not be treated as an untouched final test.

See [recorded research figures](reports/figures/README.md) and the [model development notebooks](notebooks/model_development/) for supporting evidence.

## Repository structure

```text
Marine-Guard-AI-/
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
├── docs/
│   └── reviewer_evaluation.md   # Reviewer study and testing protocol
├── models/
│   └── best.pt                  # Selected original YOLO26n checkpoint
├── notebooks/
│   ├── data_preparation/        # Exploration, conversion, verification, EDA
│   └── model_development/       # Model selection, experiments and evaluation
├── reports/
│   └── figures/                 # Recorded experimental figures
├── scripts/
│   ├── benchmark_batch.py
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
git clone https://github.com/riri242/Marine-Guard-AI-.git
cd Marine-Guard-AI-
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

The [reviewer evaluation protocol](docs/reviewer_evaluation.md) describes a comparison of manual and AI-assisted review, including review duration and correction quality. It is a study protocol, not evidence of measured reviewer time savings. Keep participant-level data private and publish only authorized aggregate results.

## Limitations and future work

- Limited validation coverage, particularly for Nets, and weak external-domain performance.
- Additional independent marine locations, camera sources and representative annotations are needed.
- Incomplete reconstruction of the original additional training samples limits full training reproducibility.
- Numerical acceptance targets were not established before training; class-specific Net oversampling was not implemented.
- Reviewer time savings and full deployed application latency have not been established by the documented protocol.
- Gemini output requires human review and is not authoritative evidence of underwater conditions.

MarineGuard AI remains a research and demonstration prototype. Future work includes broader dataset coverage, stronger independent evaluation and measured human-review benefits.

## Team and attribution

Developed by **Team Tech Orbit** for the Samsung Innovation Campus AI capstone project.

The project uses Ultralytics YOLO, Streamlit, Google Gemini (optional), ReportLab and third-party underwater research datasets. Review the applicable Ultralytics AGPL-3.0 or commercial license and each dataset's license and redistribution terms before reuse or distribution of data or model weights. Do not publish unlicensed datasets, credentials or identifiable reviewer records.
