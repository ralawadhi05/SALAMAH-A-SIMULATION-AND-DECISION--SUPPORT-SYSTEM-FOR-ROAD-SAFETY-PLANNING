# Salamah — A Simulation and Decision-Support System for Road Safety Planning

Salamah is an ongoing Computer Engineering senior design project at the American University of Sharjah (AUS). It is designed to help road safety planners identify high-risk locations, estimate secondary crash risk and compare proposed road improvements before implementation.

## Motivation

Historical crash counts alone do not account for differences in road length and road type. Salamah combines statistical analysis, machine learning and scenario evaluation to support more informed road safety planning in Dubai.

## System components

| Component | Purpose | Proposed methodology |
| --- | --- | --- |
| Risk Map | Identify road segments with more crashes than expected | Negative binomial modeling and Empirical Bayes estimation |
| Escalation Predictor | Estimate the probability of another crash nearby | XGBoost, with logistic regression and Random Forest baselines |
| Scenario Simulator | Compare proposed road safety interventions | Crash Modification Factors and the Power Model |
| AI Assistant | Answer planning questions and compare scenarios | LLM function calling with verified numerical outputs |

## System architecture

```mermaid
flowchart TD
    A[Public traffic incident data] --> D[Data preprocessing]
    B[OpenStreetMap road network] --> D
    C[Public speed and lane data] --> D
    D --> E[Risk Map]
    D --> F[Escalation Predictor]
    E --> G[Scenario Simulator]
    H[Published safety research] --> G
    E --> I[Web application]
    F --> I
    G --> I
    J[AI Assistant] --> E
    J --> F
    J --> G
    J --> I
```

## Scenario simulation

The proposed simulator evaluates three interventions:

- Installing a traffic signal at an intersection.
- Adjusting a road's speed limit.
- Adding a traffic lane where applicable.

The simulator uses expected crash counts and published research to estimate potential changes in annual crashes. Results are intended to include uncertainty ranges and source references. Where evidence is insufficient, the system should report that a reliable estimate cannot be made.

## Data and engineering methods

- Public traffic incident records and road network data.
- Geospatial processing and statistical risk estimation.
- Machine learning with chronological training and evaluation splits.
- Explainable predictions using SHAP.
- Evidence-based scenario comparison.
- Tool-assisted AI with numerical verification.

The planned technology stack includes Python, PostgreSQL/PostGIS, XGBoost, REST APIs and a web application interface.

## My contribution

My work focuses on the Scenario Simulator, including the methodology for evaluating proposed road interventions, selecting applicable crash modification factors, and communicating estimates and limitations.

## Limitations

- Public traffic volume data is unavailable for the proposed analysis.
- Speed and lane information is available only for selected roads.
- Secondary crash labels based on proximity in time and space do not establish causation.
- Scenario estimates depend on the applicability of published studies.
- The system is intended for planning, not real-time emergency dispatch or microscopic traffic-flow simulation.

## Development status

Senior Design I — Fall 2026: requirements, technical design, literature review and initial data preparation.

Full implementation, integration and validation are planned for the next project phase. This repository currently serves as a technical portfolio overview; it does not contain the complete application source code or validated performance results.

## Academic context

American University of Sharjah (AUS) — Computer Engineering senior design group project.

This repository presents a high-level technical summary only. Internal documents, personal identifiers and restricted materials are excluded. No license for redistribution of group work is asserted.
