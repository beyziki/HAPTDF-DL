# HAPTDF-DL: Hybrid Active-Passive Tamper Detection Framework Using Deep Learning and Signal Processing

> **COMP430 Spring 2026 — Abdullah Gul University**  
> Beyza Erdem — beyzaerdem182@gmail.com

---

## Abstract

HAPTDF-DL is a hybrid image forgery detection framework that integrates three complementary passive detection modules — a calibrated ResNet-18 CNN trained on spatial RGB patches, SIFT+RANSAC copy-move detection, and PRNU noise inconsistency analysis — with an active SHA-256 block-based watermarking layer. A weighted fusion module combines passive scores with configurable dual thresholds. The system achieves **AUC = 0.881** and **F1 = 0.800** on the CASIA v2 benchmark dataset.

---

## Key Results

| Module | AUC-ROC | F1-Score | Accuracy |
|---|---|---|---|
| CNN (FFT) | 0.713 | 0.758 | 0.687 |
| CNN (Spatial) | 0.853 | 0.828 | 0.781 |
| SIFT Copy-Move | — | 0.516 | 0.610 |
| PRNU | 0.526 | 0.628 | 0.515 |
| **Fusion v2 (Spatial)** | **0.881** | **0.800** | **0.800** |

- Active watermark: **100% tamper detection**, **65.09 dB embedding PSNR**
- Isotonic calibration: **26.5% ECE improvement** (0.0184 → 0.0135)

---

## System Architecture

```
Input Image
    │
    ▼
┌─────────────────────────────────┐
│        ACTIVE LAYER             │
│   SHA-256 Watermark Verifier    │
│   (if watermark present)        │
└────────────┬────────────────────┘
             │ (if no watermark / authentic)
             ▼
┌─────────────────────────────────┐
│         PASSIVE LAYER           │
│  ┌──────────┐ ┌──────────────┐  │
│  │ Spatial  │ │ SIFT+RANSAC  │  │
│  │ ResNet18 │ │ Copy-Move    │  │
│  │   CNN    │ └──────────────┘  │
│  └──────────┘ ┌──────────────┐  │
│               │     PRNU     │  │
│               │  Noise Anal. │  │
│               └──────────────┘  │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│      WEIGHTED FUSION MODULE     │
│  f = 0.60·s_cnn + 0.20·s_sift  │
│        + 0.20·s_prnu            │
│  θ_sensitive=0.25 / θ_bal=0.45  │
└────────────┬────────────────────┘
             │
             ▼
     TAMPERED / AUTHENTIC
```

---

## Project Structure

```
HAPTDF-DL/
├── README.md
├── requirements.txt
│
├── notebooks/
│   ├── 01_CNN_Spatial_Training.ipynb       # ResNet-18 spatial CNN training
│   ├── 02_CNN_FFT_Training.ipynb           # ResNet-18 FFT CNN training
│   ├── 03_SIFT_RANSAC_Detection.ipynb      # Copy-move detection module
│   ├── 04_PRNU_Analysis.ipynb              # PRNU noise inconsistency
│   ├── 05_Watermarking.ipynb               # SHA-256 block watermarking
│   ├── 06_Fusion_Module.ipynb              # Weighted fusion pipeline
│   └── 07_Robustness_Evaluation.ipynb      # Attack robustness tests
│
├── src/
│   ├── cnn_module.py          # Spatial & FFT CNN with isotonic calibration
│   ├── sift_module.py         # SIFT+RANSAC copy-move detector
│   ├── prnu_module.py         # PRNU noise analysis
│   ├── watermark.py           # SHA-256 block-based watermarking
│   └── fusion.py              # Weighted fusion decision module
│
├── results/
│   ├── figures/               # ROC curves, confusion matrices, heatmaps
│   └── tables/                # Performance tables (CSV)
│
└── paper/
    └── HAPTDF-DL_Project_Report.docx
```

> **Note:** Notebooks are developed and tested on Google Colab with GPU runtime (T4). Dataset files are not included due to size; see Dataset Setup below.

---

## Datasets

| Dataset | Description | Source |
|---|---|---|
| **CASIA v2** | 7,491 authentic + 5,123 tampered images (splice & copy-move), pixel-level ground truth | [CASIA Dataset](https://github.com/namtpham/casia2groundtruth) |
| **CIFAKE** | 100,000 REAL + 100,000 AI-generated images (CIFAR-10 based) | [Kaggle: CIFAKE](https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images) |

### Dataset Setup

```bash
# Download CASIA v2 from the link above and place as:
data/
├── CASIA2/
│   ├── Au/          # authentic images
│   ├── Tp/          # tampered images
│   └── Groundtruth/ # ground truth masks

# Download CIFAKE from Kaggle and place as:
data/
└── CIFAKE/
    ├── train/
    └── test/
```

---

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/HAPTDF-DL.git
cd HAPTDF-DL
pip install -r requirements.txt
```

### Requirements

```
torch>=2.0.0
torchvision>=0.15.0
opencv-python>=4.8.0
scikit-learn>=1.3.0
numpy>=1.24.0
matplotlib>=3.7.0
Pillow>=10.0.0
scipy>=1.11.0
```

---

## Usage

### Quick Demo (Fusion Pipeline)

```python
from src.fusion import HAPTDFFusion

detector = HAPTDFFusion(mode='sensitive')  # or 'balanced'
result = detector.predict('path/to/image.png')

print(result['decision'])     # TAMPERED or AUTHENTIC
print(result['confidence'])   # fusion score
print(result['scores'])       # {'cnn': 0.72, 'sift': 0.04, 'prnu': 0.11}
```

### Watermarking

```python
from src.watermark import WatermarkEmbedder, WatermarkVerifier

# Embed (save as PNG to preserve LSBs)
embedder = WatermarkEmbedder(block_size=16, lsb_bits=2)
embedder.embed('input.png', 'watermarked.png')

# Verify
verifier = WatermarkVerifier(block_size=16)
score = verifier.verify('watermarked.png')  # score < 0.3 → TAMPERED
```

---

## Reproducing Results

Run notebooks in order:

```bash
# 1. Train Spatial CNN (Google Colab recommended, T4 GPU)
notebooks/01_CNN_Spatial_Training.ipynb

# 2. Train FFT CNN
notebooks/02_CNN_FFT_Training.ipynb

# 3-5. Run classical modules
notebooks/03_SIFT_RANSAC_Detection.ipynb
notebooks/04_PRNU_Analysis.ipynb
notebooks/05_Watermarking.ipynb

# 6. Fusion evaluation
notebooks/06_Fusion_Module.ipynb

# 7. Robustness analysis
notebooks/07_Robustness_Evaluation.ipynb
```

---

## Citation

If you use this work, please cite:

```
B. Erdem, "HAPTDF-DL: A Hybrid Active-Passive Tamper Detection Framework
Using Deep Learning and Signal Processing," COMP430 Term Project,
Abdullah Gul University, Kayseri, Turkey, 2026.
```

---

## Acknowledgements

The author used Claude (Anthropic) AI assistant for code generation, debugging, and manuscript preparation.

---

## License

This project is submitted as an academic term project for COMP430, Abdullah Gul University, Spring 2026. For academic use only.
