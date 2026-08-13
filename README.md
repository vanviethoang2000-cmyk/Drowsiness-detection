# 🚗 Drowsiness Detection System

A real-time driver drowsiness detection system using **EfficientNet-B2** for feature extraction and an **Ensemble Voting Classifier** (SVM + Random Forest + KNN) for classification. The system monitors the driver's face via webcam and alerts when drowsiness or microsleep is detected.

## 📋 Table of Contents

- [Features](#-features)
- [System Architecture](#-system-architecture)
- [Project Structure](#-project-structure)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [Usage](#-usage)
- [Pipeline Overview](#-pipeline-overview)
- [Limitations & Future Work](#-limitations--future-work)
- [Author](#-author)

## ✨ Features

- **Real-time face detection** using MediaPipe FaceMesh
- **AI-powered drowsiness classification** with 3 classes: Awake, Sleep, Microsleep
- **EfficientNet-B2 backbone** for robust feature extraction (GAP + GMP → 2816-dim features)
- **Ensemble Voting** combining SVM, Random Forest, and KNN with automatic weight optimization
- **Heuristic analysis** using Eye Aspect Ratio (EAR) and Mouth Aspect Ratio (MAR)
- **GPU acceleration** with FP16 inference and async prediction pipeline
- **Audio alerts** via TTS (Text-to-Speech) and system sounds
- **Sliding window microsleep detection** (75% threshold over 60 frames)

## 🏗 System Architecture

```
Webcam → MediaPipe FaceMesh → EAR/MAR Analysis ─┐
                                                  ├── Final Decision → Alert System
Face Crop → EfficientNet-B2 → Ensemble Voting ───┘
```

## 📁 Project Structure

```
Drowsiness Detection/
│
├── data/                    # Dataset directory (user-provided)
│   ├── train/               #   Training data (awake/sleep/microsleep)
│   └── test/                #   Test data (awake/sleep/microsleep)
│
├── models/                  # Saved model weights
│
├── src/                     # Core source code
│   ├── extract_features.py  # Feature extraction with EfficientNet-B2
│   ├── train.py             # Model training with GridSearchCV
│   ├── voting.py            # Ensemble voting classifier
│   ├── test_model.py        # Independent test set evaluation
│   └── bone_final.py        # Real-time detection application
│
├── utils/                   # Utility scripts
│   ├── check_gpu.py         # GPU/CUDA availability checker
│   ├── check_result.py      # Prediction result viewer
│   └── count_data.py        # Dataset statistics counter
│
├── docs/                    # Documentation
│   └── han_che.md           # Limitations & future work (Vietnamese)
│
├── .gitignore               # Git ignore rules
├── README.md                # This file
├── requirements.txt         # Python dependencies
└── CHANGES.md               # Development changelog
```

## 💻 Requirements

- Python 3.8+
- NVIDIA GPU with CUDA support (recommended for real-time inference)
- Webcam (for real-time detection mode)

## 🛠 Installation

1. **Clone the repository:**
```bash
git clone https://github.com/vanviethoang2000-cmyk/Drowsiness-detection.git
cd drowsiness-detection
```

2. **Create a virtual environment (recommended):**
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Verify GPU setup:**
```bash
python utils/check_gpu.py
```

## 🚀 Usage

### Step 1: Prepare Data

Place your dataset in the `data/` directory following this structure:
```
data/
├── train/
│   ├── awake/        # Each subfolder = 1 video (30 frames)
│   ├── sleep/
│   └── microsleep/
└── test/
    ├── awake/
    ├── sleep/
    └── microsleep/
```

### Step 2: Extract Features
```bash
python src/extract_features.py
```
This uses EfficientNet-B2 to extract 1408-dim feature vectors from each frame, then generates:
- `X_seq.npy` — Sequential features for LSTM (shape: `[N, 30, 1408]`)
- `X_flat.npy` — Flattened features for classical ML (shape: `[N, 2816]`)

### Step 3: Train Models
```bash
python src/train.py
```
Trains SVM, Random Forest, and KNN with GridSearchCV + Nested Cross-Validation.

### Step 4: Create Ensemble (Voting)
```bash
python src/voting.py
```
Combines the 3 best models using Voting Classifier with automatic weight optimization.

### Step 5: Evaluate on Test Set
```bash
python src/test_model.py
```
Generates classification report, confusion matrix, and misclassified samples report.

### Step 6: Run Real-time Detection
```bash
python src/bone_final.py
```

**Keyboard shortcuts during real-time detection:**
| Key | Action |
|-----|--------|
| `P` | Toggle probability display |
| `L` | Toggle facial landmarks |
| `S` | Toggle status messages |
| `D` | Toggle device info |
| `Q` | Quit |

## 🔄 Pipeline Overview

```
1. extract_features.py  →  Feature extraction (EfficientNet-B2)
2. train.py             →  Model training (SVM, RF, KNN + GridSearchCV)
3. voting.py            →  Ensemble voting (Hard/Soft + Weight optimization)
4. test_model.py        →  Independent test evaluation
5. bone_final.py        →  Real-time webcam detection
```

## ⚠️ Limitations & Future Work

### Current Limitations
- Limited dataset size; microsleep is especially hard to act/collect
- Fixed resolution (640×480), not adaptive to lighting conditions
- FPS ranges 20-30fps depending on hardware
- Heavily relies on AI prediction

### Future Development
- Collect video data from 50+ diverse subjects
- Implement HDR processing (tone mapping) for better image quality
- Add face detection confidence filter to skip low-quality frames
- Incorporate blink rate and eye closure ratio for more accurate detection

## ✍️ Author

- **Van Viet Hoang** — [GitHub Profile](https://github.com/vanviethoang2000-cmyk)
