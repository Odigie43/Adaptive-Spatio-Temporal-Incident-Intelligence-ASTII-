# Adaptive Spatio-Temporal Incident Intelligence (ASTII): An Explainable Hybrid Machine Learning Framework for Multidimensional Incident Correlation, Severity-Risk Prediction and Operational Decision Support

**Author:** Emmanuel Odigie Okohe

**Affiliation:** BlueOrbit Global Limited, United Kingdom

**Research Areas:** Artificial Intelligence, Machine Learning, Data Engineering, Intelligent Transportation Systems and Explainable AI.

**Version:** 1.0.0

## Abstract

### Background

Conventional Incident Management Systems (IMS) commonly rely on predefined geographical and temporal thresholds to identify relationships between reported incidents. Although computationally efficient, these approaches may inadequately capture complex incident relationships involving semantic context, geographical dependencies, temporal patterns and severity characteristics.

This research introduces Adaptive Spatio-Temporal Incident Intelligence (ASTII), an experimental hybrid machine learning framework integrating multidimensional incident correlation, adaptive feature weighting, severity-risk prediction, explainable artificial intelligence and API-driven operational decision support.

The framework is designed to extend conventional rule-based incident correlation mechanisms by incorporating contextual intelligence and transparent, data-driven recommendations.

### Research Aim and Objectives

The primary aim of this research is to design, implement and experimentally evaluate an adaptive incident intelligence framework capable of supporting multidimensional incident relationship assessment and severity-risk classification.

The research objectives include:

- Developing an adaptive correlation algorithm integrating spatial, temporal, semantic and severity-based similarities.
- Investigating the effectiveness of context-dependent feature weighting.
- Developing a machine learning-based severity-risk classification model.
- Incorporating explainable AI mechanisms to improve decision transparency.
- Evaluating adaptive correlation against conventional rule-based and fixed-weight approaches.
- Investigating threshold calibration and supervised learning as alternative optimisation strategies.
- Implementing an API-driven research prototype for future integration with digital Incident Management Systems.

### Methodology

The experimental investigation utilised a sample of 50,000 records from the US Accidents dataset, of which 49,995 valid incident records were retained following data preprocessing and timestamp normalisation.

A conventional rule-based IMS correlation mechanism employing geographical and temporal thresholds of 500 metres and 120 minutes respectively was established as the experimental baseline.

An expanded candidate-generation mechanism employing wider geographical and temporal limits produced 363 candidate incident pairs for multidimensional correlation analysis.

The proposed ASTII algorithm integrates four principal similarity dimensions:

1. Spatial similarity, representing geographical proximity between incidents.
2. Temporal similarity, representing time-based relationships between incident occurrences.
3. Semantic similarity, derived from sentence embeddings of incident descriptions.
4. Severity similarity, representing relationships between recorded incident severity levels.

These components are combined through an adaptive weighted scoring mechanism to generate an interpretable incident correlation score.

A Random Forest classifier was developed to predict high-severity incidents, defined as severity level three or above, using a chronological 80/20 training and testing partition.

Explainability was incorporated through weighted similarity contributions and permutation-based feature importance analysis.

The experimental methodology further incorporated fixed-weight comparisons, ablation studies, dual-reviewer human annotation, Cohen's Kappa agreement analysis, consensus-based evaluation, grouped cross-validation, threshold calibration and class-balanced logistic regression.

A threshold-calibrated extension, designated ASTII-TC, was developed to investigate improvements in correlation decision thresholds. Threshold selection was restricted to training folds, with evaluation conducted on held-out incident groups to reduce shared-incident data leakage.

### Multidisciplinary Professional Validation

The experimental framework incorporated professional human assessment involving two reviewers with complementary technical and transportation-sector backgrounds.

The reviewers comprised a Senior Software Programmer at BlueOrbit Global Limited and a professional working within the Ministry of Transport.

Both reviewers assessed 363 candidate incident pairs, considering geographical relationships, temporal dependencies, semantic context, incident characteristics and potential operational relationships.

The assessment produced 267 agreed binary classifications, comprising 255 related and 12 unrelated incident pairs.

Overall reviewer agreement was 73.55%, with a Cohen's Kappa coefficient of 0.1159, indicating slight agreement beyond chance.

The involvement of software engineering and transportation-sector professionals introduced multidisciplinary perspectives into the annotation and evaluation process, supporting the investigation of ASTII's potential technical and operational relevance.

### Original Research Contribution

The principal contribution of this research is the design and experimental implementation of an integrated incident intelligence framework combining adaptive multidimensional correlation, semantic representation, predictive analytics, explainability and API-driven software architecture.

The specific technical contributions include:

- **Adaptive multidimensional correlation algorithm:** A context-dependent scoring mechanism integrating spatial, temporal, semantic and severity-based incident similarities.

- **Threshold-calibrated ASTII framework (ASTII-TC):** An experimental extension incorporating data-driven threshold selection through grouped cross-validation.

- **Explainable correlation mechanism:** Transparent representation of individual similarity contributions to incident relationship scores.

- **Hybrid predictive architecture:** Integration of adaptive incident correlation with machine learning-based severity-risk classification.

- **Multidisciplinary validation methodology:** Comparative evaluation incorporating professional human annotation, reviewer agreement analysis and consensus-based assessment.

- **API-driven decision support:** A functional REST API prototype exposing correlation scores, similarity features and structured recommendations.

- **Proposed enterprise integration architecture:** A technical pathway for integrating ASTII with Laravel, React, PostgreSQL and PostGIS-based Incident Management Systems.

### Experimental Results

The original ASTII framework achieved an F1-score of 61.58%, compared with 66.50% for the conventional IMS baseline on the consensus-labelled dataset.

Following threshold calibration, ASTII-TC achieved the following experimental results:

| Performance Metric | Conventional IMS | ASTII-TC |
|---|---:|---:|
| Accuracy | 50.56% | 85.02% |
| Precision | 94.24% | 96.14% |
| Recall | 51.37% | 87.84% |
| F1-score | 66.50% | 91.80% |
| Balanced accuracy | 42.35% | 56.42% |
| Matthews correlation coefficient | -0.0634 | 0.0798 |
| True positives | 131 | 224 |
| False positives | 8 | 9 |
| False negatives | 124 | 31 |

Within the evaluated consensus dataset, ASTII-TC demonstrated:

- A relative F1-score improvement of approximately 38.05% over conventional IMS.
- A relative F1-score improvement of approximately 49.07% over the original ASTII framework.
- A 75% reduction in false negatives compared with conventional IMS.
- Identification of 93 additional related incident pairs.
- A balanced accuracy improvement of 14.07 percentage points over conventional IMS.

Comparative model evaluation identified threshold calibration as the preferred experimental optimisation strategy among the tested ASTII variants.

The supervised logistic regression comparator achieved a ROC-AUC of 0.4941, indicating approximately chance-level discrimination and demonstrating that supervised feature weighting did not provide a reliable improvement under the available annotation conditions.

The Random Forest severity-risk classifier achieved a ROC-AUC of 0.6569 and balanced accuracy of 60.41%. Precision for high-severity incidents was 9.98%, against a high-severity prevalence of approximately 5.69%.

The always-related reference baseline achieved an F1-score of 97.70%, demonstrating the importance of interpreting F1 alongside balanced accuracy, specificity and minority-class performance.

Although ASTII-TC improved several metrics relative to the conventional IMS baseline, its specificity of 25% and modest Matthews correlation coefficient indicate that reliable discrimination between related and unrelated incidents has not yet been established.

### Software Implementation and API Validation

A functional ASTII-TC REST API research prototype was implemented using Python, FastAPI, Pandas, Pydantic and OpenAPI.

The prototype provides structured access to incident correlation scores, individual similarity features, threshold-based recommendations and human-review requirements.

Automated software testing across all 363 precomputed candidate incident pairs produced the following results:

| API Benchmark Metric | Result |
|---|---:|
| Total benchmark requests | 363 |
| Successful benchmark requests | 363 |
| Failed benchmark requests | 0 |
| Software test consistency | 100% |
| Mean response time | 10.17 ms |
| Median response time | 7.64 ms |
| 95th percentile response time | 20.50 ms |
| Provisional correlation threshold | 0.525 |

The prototype demonstrates the technical feasibility of delivering structured incident correlation recommendations through a REST API.

It establishes a foundation for future integration with BlueOrbit Global Limited's existing Laravel, React, PostgreSQL and PostGIS-based Incident Management System.

The benchmark evaluates local API retrieval and delivery of precomputed correlation scores rather than live incident feature computation or production-system performance.

### Research Significance and Potential Applications

The ASTII framework demonstrates how multidimensional similarity analysis, adaptive scoring, predictive analytics and explainable artificial intelligence can be combined within a unified incident intelligence architecture.

Potential application areas include:

- Intelligent transportation systems.
- Highway and road traffic incident management.
- Smart mobility and smart city platforms.
- Emergency response coordination.
- Infrastructure monitoring.
- Operational risk assessment.
- AI-assisted incident management.
- API-driven operational decision support.

The framework is intended to support human decision-makers through transparent correlation recommendations and severity assessments rather than autonomously determining operational outcomes.

### Research Limitations and Future Work

The experimental evaluation is subject to limitations associated with class imbalance, limited minority-class representation, weak reviewer agreement and the absence of independent operational validation.

The consensus dataset contained 255 related and only 12 unrelated incident pairs. Consequently, the observed improvements in precision, recall and F1-score must be interpreted within the context of the underlying annotation distribution.

The evaluation was conducted using one US accident dataset, and further investigation is required to establish generalisability across different geographical regions, transport networks and operational environments.

The severity-risk classifier predicts recorded incident severity rather than future accident occurrence.

Future research will investigate improved annotation reliability, context-aware geographical weighting, road-network relationships, additional transport datasets, real-time feature computation and independent operational validation.

### Conclusion

This research presents Adaptive Spatio-Temporal Incident Intelligence (ASTII) as an experimental explainable hybrid machine learning framework integrating multidimensional incident correlation, adaptive feature weighting, severity-risk prediction and API-driven operational decision support.

The experimental findings demonstrate that threshold calibration improved the original ASTII framework and produced higher recall, F1-score and balanced accuracy than the conventional IMS baseline within the evaluated consensus dataset.

The threshold-calibrated ASTII-TC framework achieved an F1-score of 91.80%, representing a relative improvement of approximately 38.05% over conventional IMS, alongside a 75% reduction in false negatives.

However, the influence of class imbalance, weak reviewer agreement and modest discrimination performance prevents these findings from establishing general operational superiority.

The multidisciplinary professional annotation exercise, systematic comparative evaluation, explainable scoring mechanism and successful REST API prototype collectively demonstrate the technical development and experimental feasibility of the proposed framework.

The research contributes an integrated algorithmic and software architecture for further investigation into intelligent incident correlation, explainable predictive analytics and AI-assisted operational decision support.

ASTII establishes a reproducible research foundation for future refinement, independent validation and integration with operational Incident Management Systems.

### Publication Status

Independently published original research preprint and experimental research software. Not peer-reviewed.

### Keywords

Adaptive Spatio-Temporal Incident Intelligence; ASTII; ASTII-TC; Artificial Intelligence; Machine Learning; Incident Correlation; Incident Management Systems; Adaptive Weighting; Spatio-Temporal Analysis; Semantic Similarity; Severity-Risk Prediction; Random Forest; Explainable Artificial Intelligence; Threshold Calibration; Intelligent Transportation Systems; Predictive Analytics; FastAPI; REST API; Smart Mobility; Operational Decision Support.
