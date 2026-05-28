# Handwritten Alphabet Classifier (A–Z)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-latest-orange)
![Dataset](https://img.shields.io/badge/Dataset-EMNIST%20Letters-lightgrey)
![kNN Accuracy](https://img.shields.io/badge/kNN%20Accuracy-82.12%25-brightgreen)
![Team](https://img.shields.io/badge/Team-Data%20Craft-purple)

A supervised machine learning project that classifies handwritten letters A–Z using the EMNIST Letters dataset. Built and compared kNN and Decision Tree classifiers, with a live drawing GUI for real-time prediction.

---

## What this project does

| Step | File | Description |
|------|------|-------------|
| 1 | `data_loading.py` | Loads & fixes EMNIST binary files. Normalises pixels. 112,800 images. |
| 2 | `feature_extraction.py` | Flattens 28×28 images to 784-pixel vectors. Pixel variance map. |
| 3 | `models.py` | Tunes kNN (k=1–15) and Decision Tree (depth=2–∞). Saves best models. |
| 4 | `evaluation.py` | Accuracy, Precision, Recall, F1, G-Mean. Confusion matrices. Error analysis. |
| 5 | `improvements.py` | Feature importance map, error analysis, model comparison charts. |
| 6 | `drawing_gui.py` | Tkinter canvas — draw a letter → real-time kNN prediction + confidence. |

---

## Results at a glance

| Metric | kNN | Decision Tree |
|--------|-----|---------------|
| Accuracy | **82.12%** | ~45% |
| Best parameter | k = 5 | depth = 15 |
| Classes | 26 (A–Z) | 26 (A–Z) |
| Training images | 112,800 | 112,800 |

**Winner: kNN** — kNN compares full 784-pixel vectors using Euclidean distance. Decision Trees make sequential single-pixel splits — spatial relationships in images naturally favour kNN.

---

## Quick start

```bash
# 1. Install dependencies
pip install numpy matplotlib scikit-learn pandas joblib pillow

# 2. Download EMNIST Letters binary files and update DATA_PATH in each file

# 3. Run files in order
python data_loading.py
python feature_extraction.py
python models.py
python evaluation.py
python improvements.py
python drawing_gui.py
```

---

Built by **Team Data Craft** · Semester 4 · Artificial Intelligence Lab
