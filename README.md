# Sentinel X — AI-Powered Surveillance Anomaly Detection

**Computer vision · Multi-object tracking · Explainable anomaly detection · Interactive analytics**

Sentinel X is an AI-powered surveillance system prototype that analyzes prerecorded CCTV footage to identify potentially unusual activities and generate timestamped, reviewable alerts. It combines YOLOv8-based object detection, multi-object tracking, motion analysis, and configurable event rules with an interactive Streamlit dashboard.

The goal is to reduce the time required to manually review lengthy surveillance recordings while keeping human assessment at the center of the decision-making process.

[Technical walkthrough](PROJECT_GUIDE.md) · [Usage examples](USAGE_EXAMPLES.md) · [Team documentation](TEAM_README.md) · [Source code archive](sentinel-x-source.zip)

## Key Features

| Feature | Description |
| --- | --- |
| Loitering detection | Identifies prolonged presence of a person within a defined region of interest (ROI). |
| Object abandonment detection | Flags stationary objects when an associated person is no longer nearby for a configured period. |
| Unusual movement detection | Analyzes motion patterns using optical flow to identify deviations from the expected movement baseline. |
| Object detection | Uses YOLOv8, with an OpenCV HOG-based person detector as a fallback. |
| Multi-object tracking | Associates detections across frames using Intersection over Union (IoU) and centroid matching. |
| Anomaly scoring | Combines event-specific evidence into a configurable alert score. |
| Interactive dashboard | Displays alert timelines, filters, annotated image galleries, and CSV export. |
| Benchmark evaluation | Supports batch video processing and ground-truth comparison on the Avenue Dataset. |

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Python | Core application and processing logic |
| YOLOv8 (Ultralytics) | Object detection |
| OpenCV | Video processing, HOG person detection, and optical flow |
| NumPy | Numerical processing and motion calculations |
| Pandas | Structured alert data and CSV handling |
| Streamlit | Interactive surveillance analytics dashboard |
| MATLAB annotations / JSON | Ground-truth conversion for benchmark evaluation |

## System Architecture

~~~mermaid
flowchart TD
    A[Prerecorded CCTV Footage] --> B[Frame Extraction and Preprocessing]
    B --> C[YOLOv8 Detection / HOG Fallback]
    C --> D[IoU and Centroid-Based Tracking]
    D --> E[Loitering Detection]
    D --> F[Object Abandonment Detection]
    D --> G[Unusual Motion Analysis]
    E --> H[Anomaly Score Fusion]
    F --> H
    G --> H
    H --> I[Timestamped Alerts]
    I --> J[Annotated Evidence Frames]
    I --> K[CSV Alert Logs]
    I --> L[Streamlit Dashboard]
    J --> L
    K --> L
~~~

## How It Works

1. **Video ingestion:** Read prerecorded footage, sample frames, and resize frames for processing.
2. **Object detection:** Locate people and relevant objects using YOLOv8. A HOG-based person detector provides fallback detection.
3. **Object tracking:** Associate detections between consecutive frames using spatial overlap and centroid distance to maintain track identities.
4. **Event detection:** Analyze dwell time, object stationarity and owner association, as well as unusual movement.
5. **Score fusion:** Combine the event-specific signals and apply configurable alert thresholds.
6. **Evidence generation:** Record the event timestamp, anomaly type, tracking information, score, bounding box, and an annotated evidence frame.
7. **Dashboard review:** Browse alerts, inspect visual evidence, and export structured results.

## Detection Logic

- **Loitering:** Monitor a tracked person's dwell time within a specified ROI. Generate a candidate event when the configured duration is exceeded.
- **Abandonment:** Track object stationarity and proximity to an associated person. Generate a candidate event when both the stationarity and owner-absence conditions are satisfied.
- **Unusual movement:** Estimate motion using optical flow and compare motion features against a baseline. Flag regions that exceed the configured deviation threshold.

The project design documents the following reference configuration. Actual runtime values may vary with the video, scene, and application configuration.

| Parameter | Reference setting |
| --- | --- |
| Target frame-processing rate | 15 FPS |
| Maximum frame side | 960 px |
| Detection confidence | 0.35 |
| Loitering dwell time | 20 seconds |
| Static object duration | 10 seconds |
| Associated person absence | 8 seconds |
| Motion z-score threshold | 3.0 |

## Getting Started

### Prerequisites

- Python 3
- pip
- Git
- Sample authorized CCTV footage or benchmark videos
- A compatible YOLOv8 model or the project's configured detector

### Installation

Clone the repository:

~~~bash
git clone https://github.com/Vaishnavi-Yadav07/SENTINEL-X.git
cd SENTINEL-X
~~~

The full nested source tree is distributed in [sentinel-x-source.zip](sentinel-x-source.zip). Extract it to a local working folder and run the remaining commands **from the extracted source root**, which contains the requirements file and the src directory. Generated Python caches and third-party model weights are not included. Obtain any required pretrained model weights through the official Ultralytics distribution and comply with its license.

Create and activate a virtual environment:

~~~bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows (PowerShell)
.venv\Scripts\Activate.ps1
~~~

Install the project dependencies:

~~~bash
pip install -r requirements.txt
~~~

### Launch the Dashboard

The dashboard entry point is **src/dashboard_app.py** inside the extracted archive. Set the local environment variable SURVEILLANCE_PASSWORD before launching the application; do not commit credentials to GitHub. The demo's authentication is not production-grade.

~~~bash
python -m streamlit run src/dashboard_app.py
~~~

See [Usage examples](USAGE_EXAMPLES.md) and the [technical walkthrough](PROJECT_GUIDE.md) for additional setup information. The Python files were syntax-checked during publication; the complete dashboard, model, and benchmark pipeline have not been independently runtime-tested.

## Dashboard and Usage

1. Launch the Streamlit application.
2. Select or upload an authorized surveillance video, as supported by the application.
3. Configure the detection thresholds and region of interest where applicable.
4. Process the video and review the generated alerts.
5. Inspect the event timeline and annotated evidence frames.
6. Export alert records as a CSV file.

## Alert Output

| Field | Description |
| --- | --- |
| Timestamp | Position of the event within the input video |
| Event type | Loitering, abandonment, or unusual movement |
| Track / region | Associated track identifier or motion region |
| Score | Computed anomaly score |
| Bounding box | Spatial location of the candidate event |
| Evidence frame | Saved annotated image for human review |

## Dataset and Evaluation

Sentinel X was evaluated, according to the project presentation, using the Avenue Dataset, a video anomaly detection benchmark consisting of surveillance footage containing normal and unusual activities.

The project evaluation workflow includes:

- Batch processing of 21 Avenue test videos.
- Conversion of MATLAB ground-truth annotations (.mat) into JSON.
- Comparison of predicted and annotated regions using IoU-based evaluation at multiple overlap thresholds.

~~~mermaid
flowchart LR
    A[Benchmark annotations] --> B[Compare predictions]
    C[Predictions] --> B
    B --> D[Precision, Recall and F1]
    D --> E[Error review and validation]
~~~

### Preliminary Results

| IoU threshold | Reported approximate frame-level accuracy |
| --- | ---: |
| 0.30 | 75% |
| 0.50 | 65% |
| 0.70 | 45% |

The project presentation reports an indicative processing rate of approximately 15 FPS.

> **Evaluation status:** These figures are preliminary project-reported results, not independently verified benchmarks. Hardware specifications, raw predictions, detailed metric definitions, and the aggregation procedure were not available for verification. The supplied [evaluation_metrics.csv](evaluation_metrics.csv) reports zero precision, recall, and F1 across its categories and macro average; it does not substantiate the reported accuracy figures. Higher IoU thresholds require closer spatial overlap between predicted and ground-truth regions. No production accuracy is claimed.

## Applications

- Retrospective CCTV footage analysis
- Campus and facility safety monitoring, subject to authorization and human oversight
- Review of unattended-object alerts
- Surveillance analytics research and prototyping

## Limitations and Future Scope

- Improve tracking consistency in crowded scenes and during occlusion.
- Refine object-to-person association and detection thresholds.
- Introduce camera-motion compensation and more robust motion baselines.
- Extend testing to different environments and camera perspectives.
- Evaluate event-level precision, recall, and false-alert rates.
- Explore live video ingestion and scalable deployment, subject to appropriate privacy safeguards and independent validation.

## Responsible AI and Privacy

Sentinel X is designed as a human-in-the-loop decision-support system. An automated alert is a candidate event, not evidence of wrongdoing. Use authorized footage, respect applicable privacy requirements, restrict access to stored evidence, avoid identity recognition and personal profiling, and have a human reviewer assess candidate events before taking action. This academic prototype is not a production security system.

## Project Team

Developed as a B.Tech Computer Science major project at the School of Computer Science, UPES, Dehradun.

- Aditya Jaiswal
- Vaishnavi Yadav
- Manasvi Soni
- Arnav Mehta

**Faculty Mentor:** Mr. Aryan Gupta, Assistant Professor, School of Computer Science, UPES.

Team source is republished with permission confirmed by Vaishnavi Yadav. Third-party dependencies and model files retain their own licenses.

## References and Resources

- Ultralytics YOLO
- OpenCV
- Streamlit
- Avenue Dataset — video anomaly detection benchmark
- Farnebäck, G. (2003). *Two-frame motion estimation based on polynomial expansion.*
- Dalal, N. and Triggs, B. (2005). *Histograms of oriented gradients for human detection.*

---

**Sentinel X | Turning surveillance footage into actionable, reviewable insights.**
