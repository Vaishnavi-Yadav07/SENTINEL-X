# Sentinel X | Technical walkthrough

Sentinel X is a B.Tech team-project prototype for reviewing prerecorded video with computer vision. The following diagrams explain the documented system at a high level. They are not evidence that it has been deployed or validated as a reliable security system.

## System overview

```mermaid
flowchart LR
  A[Authorized prerecorded video] --> B[Frame preparation]
  B --> C[Computer vision analysis]
  C --> D[Candidate event review]
  D --> E[Evidence summaries and logs]
  E --> F[Dashboard]
  F --> G[Human review]
  classDef data fill:#E0F2FE,stroke:#0369A1,color:#0F172A
  classDef work fill:#E0F2F1,stroke:#0F766E,color:#0F172A
  classDef review fill:#F3E8FF,stroke:#7E22CE,color:#0F172A
  class A,B data
  class C,D,E work
  class F,G review
```

The system processes prerecorded footage, produces candidate observations, and presents a record for human assessment. Automated outputs are not determinations of wrongdoing or intent.

## Project organization

```mermaid
flowchart TD
  R[Sentinel X repository] --> A[Configuration and dependencies]
  R --> B[Source modules]
  R --> C[Evaluation utilities]
  R --> D[Documentation and example metrics]
  B --> E[Input and analysis]
  B --> F[Reporting and visualization]
  B --> G[Dashboard]
  C --> H[Annotation conversion]
  C --> I[Batch evaluation]
  C --> J[Metric calculation]
```

## Evaluation overview

```mermaid
flowchart LR
  A[Authorized benchmark data] --> C[Comparison against annotations]
  B[Candidate predictions] --> C
  C --> D[Precision, recall and F1]
  D --> E[Review errors and limitations]
```

The supplied `evaluation_metrics.csv` reports zero precision, recall and F1 across its categories and macro average. The separate preliminary figures in the source README have not been independently verified and should not be reported as validated performance. The prototype needs reproducible evaluation before claims can be made about accuracy.

## Responsible use

- Work only with authorized prerecorded footage.
- Avoid identity recognition and personal profiling.
- Treat computer-vision outputs as candidates requiring human review.
- Minimize access to and retention of sensitive footage.
- Document false positives, false negatives and dataset limitations.
