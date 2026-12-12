# Salamah — A Simulation and Decision-Support System for Road Safety Planning

Salamah is a Dubai-focused road safety decision-support system developed as a Computer Engineering senior design project at the American University of Sharjah (AUS). Its design connects statistical crash-risk estimation, machine learning and evidence-based intervention analysis to help planners compare road improvements before implementation.

**Geospatial Analytics · Applied Machine Learning · Statistical Modeling · Decision Support**

## Project at a glance

Salamah addresses a practical urban engineering question: where should road safety improvements be prioritized, and what change in crash frequency could a proposed intervention produce? The design integrates four complementary analytical modules rather than relying on raw crash counts or a conversational interface alone.

**Project phase:** Senior Design I — system architecture, methodology and initial data preparation.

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

The scenario simulator combines a baseline expected crash count from the Risk Map with intervention-specific evidence. The design uses Crash Modification Factors (CMFs) for applicable infrastructure changes and the Power Model for speed changes.

```text
Expected crashes after intervention = baseline expected crashes × CMF
Estimated crashes avoided = baseline expected crashes × (1 − CMF)
```

For each scenario, the planned output includes the estimated change, uncertainty range and supporting source. Applicability is checked against intersection geometry, road characteristics and available data. Where a defensible estimate cannot be established, the simulator reports insufficient evidence rather than inventing a result.

### Engineering decisions

| Design decision | Rationale |
|---|---|
| Empirical Bayes risk estimation | Reduce the influence of random fluctuations in observed crash counts |
| Time–space secondary-crash labeling | Establish a reproducible proxy for nearby subsequent incidents |
| Research-based intervention factors | Connect scenario estimates to published road-safety evidence |
| Tool-assisted AI | Keep numerical analysis in dedicated analytical components |
| Public data strategy | Design around accessible road and incident information |

These are methodology and architecture decisions documented for the senior design project, not claims of deployed performance.

## Data and engineering methods

- Public traffic incident records and road network data.
- Geospatial processing and statistical risk estimation.
- Machine learning with chronological training and evaluation splits.
- Explainable predictions using SHAP.
- Evidence-based scenario comparison.
- Tool-assisted AI with numerical verification.

The planned technology stack includes Python, PostgreSQL/PostGIS, XGBoost, REST APIs and a web application interface.


## Engineering assumptions and responsible use

- Public traffic volume data is unavailable for the proposed analysis.
- Speed and lane information is available only for selected roads.
- Secondary crash labels based on proximity in time and space do not establish causation.
- Scenario estimates depend on the applicability of published studies.
- The system is intended for planning, not real-time emergency dispatch or microscopic traffic-flow simulation.

## Development status

Senior Design I — Fall 2026: requirements, technical design, literature review and initial data preparation.

The Senior Design I deliverable establishes the technical architecture, methodology and implementation roadmap. This repository presents the system design; integration and validation belong to the next project phase.

## Academic context

Rouda Alawadhi — Computer Engineering, American University of Sharjah (AUS). Collaborative senior design project.


