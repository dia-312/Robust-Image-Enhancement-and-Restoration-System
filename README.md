# Robust Image Enhancement and Restoration System

Digital Image Processing – Semester Project (An-Najah National University, Computer Engineering).

A classical (no AI / no deep learning) image-processing system that improves
degraded grayscale images: poor illumination, low contrast, Gaussian and
salt-and-pepper noise, and blur. All techniques come from the course:
intensity transformations, histogram processing, spatial filtering and
frequency-domain filtering.

## Folder layout

| Path | Content |
|---|---|
| `src/dip/` | the algorithms (NumPy). `histogram.py`, `spatial.py` are written **from scratch** |
| `src/dip/pipeline.py` | the 4-stage pipeline with automatic, explained decisions |
| `run_pipeline.py` | command-line pipeline (any unseen image or a folder) |
| `app.py` | interactive application (Streamlit) |
| `scripts/` | dataset builder, OpenCV verification, experiments 0–5, `run_all.py` |
| `tests/test_core.py` | unit tests reproducing the worked examples from the slides |
| `dataset/` | clean / real / degraded images, `provenance.csv`, fixed `split.json` |
| `config/frozen_pipeline.json` | the pipeline frozen after experiment 4 (used on the test set) |
| `results/` | every table (CSV), figure (PNG), intermediate output and `experiment_log.csv` |
| `report/` | technical report (.docx) |
| `docs/` | experiment log, AI-use disclosure, contribution statement, defense guide |

## Install (Windows, Python 3.12)

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

## Run

```powershell
# 1. everything: dataset -> tests -> OpenCV check -> experiments 0..5 (about 30-40 min)
.venv\Scripts\python scripts\run_all.py

# 2. the pipeline on any image (intermediate + final outputs saved in outputs\<name>\)
.venv\Scripts\python run_pipeline.py path\to\photo.jpg
.venv\Scripts\python run_pipeline.py photo.jpg --denoise median --size 5 --contrast gamma --gamma 0.6
.venv\Scripts\python run_pipeline.py dataset\degraded\camera__gauss.png --reference dataset\clean\camera.png

# 3. the interactive application
.venv\Scripts\python -m streamlit run app.py
```

## Adding your own photos

Put good-quality photos in `dataset/source/user_clean/` (they will be degraded
in a controlled way) and already-degraded photos (dark room, lamp from one
side, phone noise, shaky/blurred) in `dataset/source/user_real/`, then run
`scripts/build_dataset.py` and the experiments again. The test split is kept
frozen: new images always join the development set.

## Pipeline (frozen order, chosen in experiment 4)

1. **Denoise** – impulse-noise detector → median filter; noise-σ estimator → Gaussian filter.
2. **Illumination** – illumination i(x,y) estimated with a Gaussian low-pass filter
   (D0 = 4, frequency domain) and divided out; only for document-like images
   (rule tuned on the development set).
3. **Contrast** – dark image → automatic gamma + percentile stretching;
   narrow histogram → percentile stretching.
4. **Sharpen** – Laplacian sharpening g = f − c∇²f, only when the image is
   blurred (low high-frequency energy) and not noisy.

Every decision and the measurement behind it is printed and saved in the
`*_log.json` next to the outputs.
