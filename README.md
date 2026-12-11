This research presents Adaptive Spatio-Temporal Incident Intelligence (ASTII), a hybrid machine learning framework designed to support intelligent incident correlation, severity-risk prediction and explainable operational decision-making within digital Incident Management Systems (IMS).

The proposed framework integrates spatial proximity, temporal relationships, semantic similarity derived from sentence embeddings, and incident severity into an adaptive weighted correlation mechanism. It addresses limitations associated with conventional rule-based incident correlation approaches that rely predominantly on fixed geographical and temporal thresholds.

The experimental evaluation utilised 49,995 valid real-world records from the US Accidents dataset, generating 363 candidate incident pairs. The research incorporated mathematical modelling, adaptive feature weighting, Random Forest severity-risk classification, explainable artificial intelligence, ablation studies, dual-reviewer human annotation and grouped cross-validation.

A threshold-calibrated extension, ASTII-TC, achieved a precision of 96.14%, recall of 87.84%, F1-score of 91.80% and balanced accuracy of 56.42% on 267 consensus-labelled incident pairs. Compared with the conventional IMS baseline, ASTII-TC demonstrated a relative F1-score improvement of approximately 38.05% and a 75% reduction in false negatives within the evaluated dataset.

A functional REST API research prototype was implemented using Python and FastAPI to demonstrate the delivery of structured correlation recommendations and explainable similarity features. Automated testing across 363 precomputed incident pairs achieved 100% software test consistency, with a mean response time of 10.17 milliseconds and a median response time of 7.64 milliseconds in the local experimental environment.

The framework establishes a technical foundation for future integration with BlueOrbit Global Limited's existing Laravel, React, PostgreSQL and PostGIS-based Incident Management System.

The study acknowledges limitations arising from class imbalance, weak inter-reviewer agreement, modest discrimination performance and the absence of independent operational validation. The always-related reference baseline achieved a higher F1-score, highlighting the need for further validation. The API benchmark measures precomputed score retrieval rather than end-to-end real-time incident processing.

ASTII contributes an experimental approach to intelligent incident management by combining multidimensional correlation, adaptive scoring, threshold calibration, predictive analytics, explainability and API-driven decision support within a unified research framework.
