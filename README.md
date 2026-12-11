# Adaptive Spatio-Temporal Incident Intelligence (ASTII): A Hybrid Machine Learning Framework for Real-Time Incident Correlation, Risk Prediction and Operational Decision Support

**Author:** Emmanuel Odigie Okohe  
**Affiliation:** BlueOrbit Global Limited, United Kingdom  
**Version:** 1.0.0  
**Research Area:** Artificial Intelligence, Machine Learning, Intelligent Transportation Systems and Data Engineering

## Abstract

### Background

Conventional Incident Management Systems (IMS) frequently rely on predefined geographical and temporal thresholds to identify relationships between reported incidents. Although these approaches provide computationally efficient correlation mechanisms, they may struggle to capture complex relationships involving geographical proximity, temporal dependencies, semantic context and incident severity.

This research introduces Adaptive Spatio-Temporal Incident Intelligence (ASTII), an experimental hybrid machine learning framework designed to enhance incident correlation, severity-risk prediction, explainability and operational decision support through multidimensional intelligence and API-driven software architecture.

### Research Aim and Objectives

The primary aim of this research is to develop and experimentally evaluate an intelligent incident correlation framework that extends conventional rule-based approaches through adaptive similarity weighting, predictive analytics and threshold calibration.

The research objectives are to:

- Develop a multidimensional incident correlation algorithm integrating spatial, temporal, semantic and severity-based similarities.
- Introduce an adaptive weighting mechanism for incident relationship assessment.
- Develop a machine learning model for incident severity-risk classification.
- Incorporate explainable artificial intelligence to support transparent correlation decisions.
- Evaluate the framework against conventional IMS and fixed-weight correlation approaches.
- Investigate threshold calibration and supervised learning as alternative optimisation strategies.
- Develop a functional REST API prototype supporting future integration with existing Incident Management Systems.

### Methodology

The experimental investigation utilised 50,000 sampled records from the US Accidents dataset, of which 49,995 valid incident records were retained following data preprocessing, cleaning and temporal normalisation.

The conventional IMS baseline employed fixed spatial and temporal thresholds of 500 metres and 120 minutes respectively. An expanded candidate-generation mechanism subsequently produced 363 incident pairs for multidimensional correlation analysis.

The proposed ASTII framework combined four principal similarity components:

- Spatial similarity based on geographical proximity.
- Temporal similarity based on incident occurrence times.
- Semantic similarity derived from sentence embeddings.
- Severity similarity based on recorded incident severity.

An adaptive weighted scoring mechanism was developed to combine these components into an interpretable correlation score.

A Random Forest classifier was implemented for incident severity-risk prediction using chronological training and testing partitions. Explainability was incorporated through individual weighted feature contributions and permutation-based feature importance analysis.

The research further employed ablation experiments, dual-reviewer human annotation, Cohen's Kappa agreement analysis, consensus-based validation, grouped cross-validation, threshold calibration and class-balanced logistic regression.

A threshold-calibrated extension, designated ASTII-TC, was subsequently developed to investigate whether calibrated decision thresholds could improve correlation performance.

### Original Research Contribution

The principal contribution of this research is the design and experimental evaluation of a unified incident intelligence framework combining adaptive multidimensional correlation, semantic representation, severity-risk classification, explainable decision support and API-driven software integration.

The research introduces the following technical contributions:

1. An adaptive spatio-temporal correlation framework integrating four complementary incident similarity dimensions.
2. A threshold-calibrated extension of the original ASTII correlation algorithm.
3. An explainable scoring mechanism exposing individual feature contributions.
4. A hybrid architecture combining incident correlation with machine learning-based severity-risk prediction.
5. A dual-reviewer evaluation methodology incorporating consensus analysis and grouped cross-validation.
6. A functional REST API prototype demonstrating structured incident correlation recommendations.
7. A proposed integration architecture for Laravel, React, PostgreSQL and PostGIS-based Incident Management Systems.

### Experimental Results

The dual-reviewer annotation exercise evaluated 363 candidate incident pairs, producing 267 agreed binary classifications and an overall reviewer agreement of 73.55%. Cohen's Kappa was 0.1159, indicating slight agreement beyond chance.

Within the consensus-labelled dataset, the conventional IMS baseline achieved an F1-score of 66.50%, while the original ASTII framework achieved 61.58%.

The threshold-calibrated ASTII-TC framework achieved:

- Accuracy: 85.02%.
- Precision: 96.14%.
- Recall: 87.84%.
- F1-score: 91.80%.
- Balanced accuracy: 56.42%.
- Matthews correlation coefficient: 0.0798.

Compared with the conventional IMS baseline, ASTII-TC demonstrated a relative F1-score improvement of approximately 38.05%, identified 93 additional related incident pairs and reduced false negatives by 75%, while introducing one additional false positive.

The supervised logistic regression comparator achieved a ROC-AUC of 0.4941, indicating approximately chance-level discrimination. The Random Forest severity-risk classifier achieved a ROC-AUC of approximately 0.6569, demonstrating modest predictive capability.

The always-related reference baseline achieved an F1-score of 97.70%, highlighting the influence of class imbalance and the importance of evaluating balanced accuracy and minority-class performance alongside conventional classification metrics.

### Software Implementation and API Validation

A functional ASTII-TC REST API research prototype was implemented using Python, FastAPI, Pandas, Pydantic and OpenAPI.

The prototype exposed correlation scores, similarity features, threshold-based recommendations and human-review requirements through structured API responses.

Automated testing across all 363 precomputed incident pairs produced the following results:

- Successful benchmark requests: 363.
- Failed benchmark requests: 0.
- Software test consistency: 100%.
- Mean response time: 10.17 milliseconds.
- Median response time: 7.64 milliseconds.
- 95th percentile response time: 20.50 milliseconds.
- Provisional integration threshold: 0.525.

The prototype establishes a technical foundation for future integration with BlueOrbit Global Limited's existing Incident Management System.

### Research Significance

The research demonstrates how adaptive similarity analysis, machine learning, explainability and API-driven architecture can be combined within a unified incident intelligence framework.

Potential application areas include intelligent transportation systems, highway incident management, smart mobility platforms, emergency response coordination, infrastructure monitoring and operational decision support.

The framework is designed to assist human decision-makers through transparent correlation recommendations rather than autonomously determining operational outcomes.

### Research Limitations

The experimental findings are subject to several limitations, including substantial class imbalance, weak inter-reviewer agreement, limited minority-class representation and the absence of independent operational validation.

The consensus dataset contained 255 related and only 12 unrelated incident pairs. Consequently, high precision and F1-scores must be interpreted alongside balanced accuracy, specificity and reference baseline performance.

The API benchmark evaluated retrieval and delivery of precomputed correlation scores rather than end-to-end real-time feature computation or production deployment.

The severity-risk model predicts recorded incident severity from available features rather than forecasting future accident occurrence.

Further research is required to establish generalisability, annotation reliability, operational effectiveness and performance across independently collected transport datasets.

### Conclusion

This research presents Adaptive Spatio-Temporal Incident Intelligence (ASTII) as an experimental hybrid machine learning framework integrating multidimensional incident correlation, adaptive weighting, predictive analytics, explainable artificial intelligence and API-driven operational decision support.

The experimental findings demonstrate that threshold calibration can improve the original ASTII framework's correlation performance within the evaluated consensus dataset. ASTII-TC achieved a relative F1-score improvement of approximately 38.05% over the conventional IMS baseline and a 75% reduction in false negatives.

However, the modest balanced accuracy and limited minority-class representation indicate that further methodological refinement and independent validation are necessary before operational superiority can be established.

The successful implementation and automated testing of the REST API prototype demonstrate the technical feasibility of exposing ASTII correlation recommendations through a structured software service.

The research provides a foundation for further investigation into intelligent incident management, context-aware correlation, explainable predictive analytics and the integration of artificial intelligence into operational decision support systems.

### Keywords

Artificial Intelligence; Machine Learning; Adaptive Spatio-Temporal Incident Intelligence; ASTII; ASTII-TC; Incident Management Systems; Incident Correlation; Adaptive Weighting; Semantic Similarity; Spatio-Temporal Analysis; Risk Prediction; Random Forest; Explainable Artificial Intelligence; Intelligent Transportation Systems; Threshold Calibration; Predictive Analytics; REST API; FastAPI; Smart Mobility; Operational Decision Support.
