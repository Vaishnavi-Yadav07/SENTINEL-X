# Sentinel X | AI-powered video analysis

**Computer vision · Streamlit · Video analysis · Academic team project**

Sentinel X is a B.Tech team-project prototype that analyzes prerecorded video, presents candidate events, and supports human review through an analytical dashboard. This standalone portfolio repository is published with team permission from the supplied project archive. It is not a GitHub fork.

[Technical walkthrough](PROJECT_GUIDE.md) · [Team's archived documentation](TEAM_README.md) · [Usage examples](USAGE_EXAMPLES.md)

## System architecture

```mermaid
flowchart LR
  A[Authorized video] --> B[Frame preparation]
  B --> C[Computer vision analysis]
  C --> D[Candidate event analysis]
  D --> E[Evidence and summaries]
  E --> F[Streamlit dashboard]
  F --> G[Human review]
  classDef input fill:#E0F2FE,stroke:#0369A1,color:#0F172A
  classDef core fill:#E0F2F1,stroke:#0F766E,color:#0F172A
  classDef review fill:#F3E8FF,stroke:#7E22CE,color:#0F172A
  class A,B input
  class C,D,E core
  class F,G review
```

This is an academic prototype, not a production security system. Its automated results are candidate observations that require human review.

## Technical stack

| Area | Tools |
| --- | --- |
| Video processing | Python, OpenCV |
| Computer vision | Ultralytics YOLO, HOG fallback |
| Numerical processing | NumPy, SciPy |
| Data and visualization | Pandas, Matplotlib |
| Interface | Streamlit |
| Configuration | YAML |

## Source package and structure

Download [sentinel-x-source.zip](sentinel-x-source.zip) from this repository and extract it into a local working folder. The archive includes all project text/source files in their original folder hierarchy, including evaluation utilities, project documentation and dependencies. Python-generated caches and third-party model weights have been excluded.

```text
sentinel-x/
├── README.md
├── PROJECT_GUIDE.md
├── TEAM_README.md
├── USAGE_EXAMPLES.md
├── config.yaml
├── evaluation_metrics.csv
├── requirements.txt
├── generate_abandonment_demo.py
├── test_installation.py
├── scripts/
│   ├── convert_avenue_mat.py
│   ├── evaluate_metrics.py
│   └── run_avenue_batch.py
└── src/
    ├── dashboard_app.py
    ├── dashboard_app_backup.py
    ├── detect.py
    ├── ingest.py
    ├── logger.py
    ├── pipeline.py
    ├── track.py
    ├── fuse_score.py
    ├── visualize.py
    ├── eval/
    ├── events/
    └── utils/
```

## Setup

From the extracted source folder, create a virtual environment and install the dependencies listed in `requirements.txt`. The optional pretrained YOLOv8 model must be obtained directly through its official distribution in accordance with its license; do not download or load untrusted weights.

The dashboard is intended for authorized local academic demonstration. The default password was removed during publishing, and the UI no longer displays the configured password. Set the local environment variable `SURVEILLANCE_PASSWORD` before running it. It is not production-grade authentication.

The source archive includes the existing installation-check script. See the original project usage notes for local setup details. Never use unapproved footage.

## Evaluation and limitations

```mermaid
flowchart LR
  A[Benchmark annotations] --> C[Compare predictions]
  B[Predictions] --> C
  C --> D[Precision · Recall · F1]
  D --> E[Error review and validation]
```

The supplied CSV reports **zero precision, recall and F1** across its categories and macro average. Preliminary metrics in the archived team README are historical project-reported figures and have not been independently reproduced. No production accuracy is claimed.

**Verification:** Python files were syntax-checked; the full model, dashboard and benchmark pipeline were not executed in this environment.

## Project team

Developed as a B.Tech Computer Science major project at UPES, Dehradun.

- Aditya Jaiswal
- Vaishnavi Yadav
- Manasvi Soni
- Arnav Mehta

Faculty mentor: Mr. Aryan Gupta, Assistant Professor, School of Computer Science, UPES.

Team source is republished with permission confirmed by Vaishnavi Yadav. Third-party dependencies and model files retain their own licenses.

## Responsible use

Use only authorized recordings and agreed academic evaluation datasets. Protect personal information, avoid identity recognition and personal profiling, and require human review. Do not infer wrongdoing from automated outputs.

