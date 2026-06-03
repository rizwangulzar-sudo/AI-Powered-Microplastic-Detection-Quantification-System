<img width="2685" height="1240" alt="download" src="https://github.com/user-attachments/assets/6d544a22-67f2-4452-8101-7c97b2c1a3cc" />

# 🔬 AI-Powered Microplastic Detection & Quantification System

> Automated detection, classification, and quantification of microplastic particles in microscope images using deep learning.

---

## Overview

Manual microplastic analysis under a microscope is slow, labor-intensive, and prone to human error. This system replaces that process with a YOLOv8-based AI pipeline that detects, classifies, and counts microplastic particles in microscope images — delivering results in under 2 seconds.

---

## Key Results

| Metric | Value |
|---|---|
| Real image particles detected | 46 |
| Average detection confidence | 78.3% |
| Average estimated particle size | 82.9 µm |
| Processing time | < 2 seconds |
| Manual counting equivalent | 2–4 hours |

---

## Features

- **Automated detection** — identifies microplastic particles in any microscope image
- **3-class classification** — Fragment, Fiber, and Film particle types
- **Size estimation** — estimates particle size in micrometers (µm)
- **Statistical dashboard** — auto-generates charts and summary tables
- **PDF report generation** — produces a professional 4-page research report automatically

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10 | Core language |
| YOLOv8-nano | Object detection model |
| OpenCV | Image processing |
| Pandas | Data analysis |
| Matplotlib | Visualization & PDF report |
| Google Colab | Training environment (T4 GPU) |

---

## Project Structure

```
microplastic_data/
├── train/
│   ├── images/          # 80 training images
│   └── labels/          # YOLO format annotations
├── val/
│   ├── images/          # 20 validation images
│   └── labels/
└── results/
    ├── annotated_grid.png
    ├── statistics_dashboard.png
    ├── all_detections.csv
    └── Microplastic_Final_Report.pdf

runs/detect/microplastic_detector/
└── weights/
    └── best.pt          # Trained model weights
```

---

## Quickstart

```python
from ultralytics import YOLO

# Load trained model
model = YOLO('runs/detect/microplastic_detector/weights/best.pt')

# Run on any microscope image
annotated_img, results_df = analyze_image('your_image.jpg', model)
```

---

## Particle Classes

| Class | Description | Color |
|---|---|---|
| Fragment | Broken plastic pieces, irregular shape | 🔴 Red |
| Fiber | Thin plastic threads or filaments | 🟢 Green |
| Film | Flat, thin plastic sheets | 🔵 Blue |

---

## Model Details

- **Architecture** — YOLOv8-nano (transfer learning)
- **Training data** — 80 synthetic microscope images
- **Epochs** — 30
- **Image size** — 640 × 640 px
- **Size estimation** — based on 100× magnification (1 px ≈ 2 µm)

---

## Future Work

- Train on real-world microscopy datasets (e.g. MPDS — Alfred Wegener Institute)
- Deploy as a web application for field researchers
- Add polymer type classification using spectroscopy data
- Support multiple magnification levels

---

## Institution

**King Saud University** — Environmental Science Department  
Built as an MVP proof-of-concept for AI-assisted microplastic research.

---

## License

MIT License — free to use, modify, and distribute with attribution.
