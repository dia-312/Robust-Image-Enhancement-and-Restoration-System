# Individual contribution statement

Team size: 1–2 students (fill in).

| Student | ID | Contributions |
|---|---|---|
| Dia Arar | _________ | dataset collection (own photos), ... |
| _________ | _________ | ... |

Suggested split if you are two students (each student must still be able to
explain **all** of the project in the individual defense):

| Area | Files |
|---|---|
| Dataset, degradations, intensity & histogram processing, experiment 1 | `scripts/build_dataset.py`, `src/dip/degradations.py`, `src/dip/intensity.py`, `src/dip/histogram.py`, `scripts/exp1_intensity.py` |
| Spatial filtering from scratch, OpenCV verification, experiment 2 | `src/dip/spatial.py`, `scripts/verify_against_opencv.py`, `scripts/exp2_spatial_filters.py` |
| Frequency domain, experiment 3 | `src/dip/frequency.py`, `scripts/exp3_frequency.py` |
| Pipeline, evaluation, application, report | `src/dip/pipeline.py`, `src/dip/metrics.py`, `scripts/exp4_order.py`, `scripts/exp5_test_evaluation.py`, `app.py`, `run_pipeline.py` |

AI assistance is disclosed in `docs/AI_DISCLOSURE.md`.
