# OmniSign 3D: Bidirectional American Sign Language (ASL) Studio

[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow 2.16](https://img.shields.io/badge/TensorFlow-2.16-FF6F00?logo=tensorflow&logoColor=white)](https://tensorflow.org/)
[![Three.js](https://img.shields.io/badge/Three.js-r128-049EF4?logo=threedotjs&logoColor=white)](https://threejs.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Holistic-007FFF)](https://mediapipe.dev/)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![WLASL Dataset](https://img.shields.io/badge/Dataset-WLASL--2000-green)](https://dxli94.github.io/WLASL/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**OmniSign 3D** is a full-stack, bidirectional American Sign Language (ASL) translation and 3D motion synthesis studio built to bridge real-time communication between deaf and hearing communities. It combines **Sign-to-Text/Speech** gesture recognition via a lightweight neural ensemble with **Text-to-Sign** 3D kinematic animation on an expressive Three.js cartoon avatar (**"Leo"**) covering all **2,000 WLASL signs**.

<p align="center">
  <img src="paper_assets/app_preview.png" alt="OmniSign 3D Studio Web Interface" width="48%" />
  &nbsp;
  <img src="paper_assets/fig1_system_workflow.png" alt="OmniSign 3D End-to-End System Architecture" width="49%" />
</p>

---

## 📑 Table of Contents
- [Executive Overview](#-executive-overview)
- [Core Capabilities & Features](#-core-capabilities--features)
- [Machine Learning & Computer Vision Pipeline](#-machine-learning--computer-vision-pipeline)
- [Dataset Specifications & Benchmarks](#-dataset-specifications--benchmarks)
- [Research Paper, Presentations & Documentation](#-research-paper-presentations--documentation)
- [Project Directory Structure](#-project-directory-structure)
- [REST API Reference](#-rest-api-reference)
- [Quick Start & Installation Guide](#-quick-start--installation-guide)
- [Desktop OpenCV Mode](#-desktop-opencv-mode)
- [Keyboard Shortcuts Reference](#-keyboard-shortcuts-reference)
- [License & Citation](#-license--citation)

---

## 🌟 Executive Overview

American Sign Language (ASL) is a visual-gestural language with distinct syntax and spatial kinematics. Many existing ML systems operate in only one direction, remain limited to static fingerspelling alphabets, or depend on heavy 3D Convolutional Neural Networks (such as I3D) that require dedicated GPUs.

**OmniSign 3D** solves these challenges on standard CPU hardware through four pillars:
1. **Bidirectional Translation**: Real-time webcam / uploaded video recognition into grammatically formulated English and spoken audio, paired with instant Text-to-3D Sign synthesis.
2. **225-Dimensional Geometric Representation**: MediaPipe Holistic extracts **75 keypoints $\times 3$ coordinates** (33 pose landmarks + 21 left-hand joints + 21 right-hand joints), cutting input bandwidth by **99.8%** compared to raw 1080p video frames.
3. **Dual Neural Ensemble**: Combines a **Spatial-Temporal Transformer** (65% weight, 776,420 parameters) and an **Optimized Bidirectional LSTM** (35% weight, 1,491,684 parameters) via weighted softmax fusion, achieving **34.88% Top-1** and **67.83% Top-5** accuracy on WLASL-100 at **~78.4 ms CPU latency**.
4. **Expressive 3D Kinematic Synthesis**: Converts English sentences into fluid 3D motion using an **8-frame Hermite smoothstep ease-in-out** spline across **2,000 pre-computed WLASL sign trajectories** (`static_dataset/*.json`).

---

## ⚡ Core Capabilities & Features

### 1. Real-Time Vision Recognition (Sign → Text & Speech)
- **In-Browser Landmark Extraction**: Runs MediaPipe Holistic at 30+ FPS directly in the browser and streams 60-frame sliding windows (`[60, 225]`) to `/api/predict`.
- **Top-5 Confidence HUD**: Displays the top recognized gloss and runner-up probability bars in real time.
- **Live Transcription Tape**: High-confidence signs (`>= 65%` sustained across 3 consecutive predictions) append automatically as interactive chips—click any chip to replay that sign in 3D.
- **English Sentence Formulator (`/api/assemble-sentence`)**: Converts raw ASL gloss sequences into natural English with subject-verb agreement, infinitives (`want to ...`), gerunds (`enjoy ...ing`), indefinite articles (`a`/`an`), greetings, and question punctuation (`?`).
- **Voice Output**: Built-in Web Speech API Text-to-Speech (TTS) with optional Auto-Speak toggle.

### 2. Batch ASL Video File Transcriber (`/api/transcribe-video`)
- Drag-and-drop or upload `.mp4`, `.webm`, `.avi`, or `.mov` clips directly in the UI.
- Uses a 60-frame sliding window with a 30-frame stride on the Flask backend to extract time-stamped sign segments (`start_sec`, `end_sec`, `confidence`) and assemble a complete English sentence.

### 3. Bidirectional Sentence Synthesis (Text → 3D Sign)
- **NLP Normalizer & Gloss Compiler**: Cleans punctuation, maps 100+ synonyms and inflections (e.g., `mom` → `mother`, `laptop` → `computer`, `eating` → `eat`), skips stop words (`the`, `is`, `to`, `a`), and deduplicates adjacent glosses.
- **8-Frame Smoothstep Transition Blending**: Interpolates adjacent signs using cubic ease-in-out weighting $\alpha = 3t^2 - 2t^3$ for jerk-free joint motion.
- **Interactive Word Ribbon Timeline**: Highlights each active gloss badge during playback and lets users jump directly to any word in the sentence.

### 4. Multi-Avatar Three.js Studio & Export Suite
- **Multiple Avatars**: Switch between **Cartoon Leo** (procedural character with Pixar-style blinking eyes, breathing idle sway, 21 articulated finger joints per hand, and glowing motion ribbons), **Cartoon Robo** (`avatar.glb`), and **Cyber Hologram**.
- **Real-Time Customizer & Controls**: Instant hoodie color swatches, camera presets (Close-Up / Upper Body / Reset), 0.25x–2.0x playback speed, frame scrubber, PNG snapshot export, and WebM canvas video recording.
- **2,000-Sign Searchable Vocabulary Modal**: Browse and play all 2,000 WLASL signs organized across categories.

---

## 🔬 Machine Learning & Computer Vision Pipeline

<p align="center">
  <img src="paper_assets/fig4_landmark_feature_map.png" alt="225-Dimensional Holistic Landmark Vector & Spatial Normalization" width="90%" />
</p>

### 225-Dimensional Feature Extraction & Normalization
Each video frame captures **75 MediaPipe Holistic keypoints** in 3D Cartesian space $(x, y, z)$:
- **Pose Skeleton**: `33 landmarks × 3 = 99 dimensions`
- **Left Hand**: `21 joints × 3 = 63 dimensions`
- **Right Hand**: `21 joints × 3 = 63 dimensions`
- **Total Feature Vector**: `99 + 63 + 63 = 225 dimensions/frame` across $T = 60$ frames `(1, 60, 225)`.

To achieve camera-distance and position invariance (`normalize_sequence` & `interpolate_sequence` in [`app.py`](app.py)):
1. **Linear Temporal Interpolation**: Zero-filled dropped frames are linearly interpolated across time (`pandas.DataFrame.interpolate(method='linear', limit_direction='both')`).
2. **Nose-Centered Translation**: All $(x, y, z)$ points are shifted relative to the nose landmark `(frame[0], frame[1], frame[2])`.
3. **Shoulder-Width Scale Normalization**: Coordinates are divided by the Euclidean distance between left shoulder `(33, 34)` and right shoulder `(36, 37)`.

### Dual Neural Ensemble Architecture

1. **Spatial-Temporal Transformer (`transformer_wlasl_100.h5` — 65% Weight, 776,420 Params)**
   - Defined in [`train_model.py`](train_model.py).
   - `Conv1D(filters=128, kernel_size=3, padding='same', activation='relu')` for local temporal positional encoding.
   - **2 Stacked Transformer Encoder Blocks**: `LayerNormalization` → `MultiHeadAttention(num_heads=4, key_dim=128, dropout=0.4)` + residual `Add` → `LayerNormalization` → Feed-Forward (`Dense(256, relu)` → `Dropout(0.4)` → `Dense(128)`) + residual `Add`.
   - `GlobalAveragePooling1D` → `Dropout(0.5)` → `Dense(128, relu)` → `Dropout(0.5)` → `Dense(100, softmax)`.

2. **Optimized Bidirectional LSTM (`bilstm_wlasl_100_optimized.h5` — 35% Weight, 1,491,684 Params)**
   - `Masking` input layer to ignore trailing zero-padded frames.
   - Stacked bidirectional recurrent layers: `Bidirectional(LSTM(128, return_sequences=True))` → `Dropout(0.5)` → `Bidirectional(LSTM(256, return_sequences=False))` → `Dropout(0.5)`.
   - `Dense(128, relu)` → `Dropout(0.5)` → `Dense(100, softmax)`.

3. **Weighted Softmax Ensemble Fusion**
   $$\hat{y} = 0.65 \cdot P_{\text{Transformer}} + 0.35 \cdot P_{\text{BiLSTM}}$$

*(Also includes [`train_model_2000.py`](train_model_2000.py), a scaled 3-block / 8-head Transformer trainer for the full 2,000-class WLASL vocabulary.)*

---

## 📊 Dataset Specifications & Benchmarks

Evaluated on the **WLASL v0.3** (Word-Level American Sign Language) benchmark:

| Specification | WLASL-100 (Inference Ensemble) | WLASL-2000 (3D Trajectory Library) |
| :--- | :---: | :---: |
| **Number of Classes** | 100 glosses (`classes.json`) | 2,000 glosses (`classes_2000.json`) |
| **Video Dataset Size** | 2,038 clips | 21,083 clips (119 signers) |
| **Train / Val / Test Split** | 1,426 / 296 / 316 (70/15/15%) | 14,758 / 3,162 / 3,163 (70/15/15%) |
| **Input Tensor Shape** | `(60, 225)` | `(60, 225)` |
| **Pre-Computed 3D Assets** | 100 / 100 signs ready | **2,000 / 2,000 signs** (`static_dataset/`) |

### Recognition Performance & Baselines

| Model Architecture | Ensemble Weight | Parameters | Top-1 Acc. | Top-5 Acc. | Avg CPU Latency |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Spatial-Temporal Transformer** | 65% | 776K | 33.22% | 65.82% | 46.2 ms |
| **Optimized Bidirectional LSTM** | 35% | 1.49M | 31.01% | 62.97% | 38.1 ms |
| **OmniSign 3D Dual Ensemble** | **100%** | **2.27M** | **34.88%** | **67.83%** | **78.4 ms** |
| I3D ConvNet Baseline (Li et al.) | — | 25.4M | 32.48% | 57.34% | 265.0 ms |
| TGCN Graph Baseline (Li et al.) | — | 1.8M | 22.38% | 45.88% | 110.0 ms |

<p align="center">
  <img src="paper_assets/fig2_training_validation_curves.png" alt="Training and Validation Accuracy and Loss Curves" width="49%" />
  <img src="paper_assets/fig3_confusion_matrix.png" alt="Confusion Matrix and Minimal-Pair Analysis" width="49%" />
</p>

---

## 🎓 Research Paper, Presentations & Documentation

All academic documentation, review presentations, and printable source listings are included directly in this repository:

| Deliverable | File | Description |
| :--- | :--- | :--- |
| **Research Paper** | [`OmniSign_3D_Research_Paper_SFIT.docx`](OmniSign_3D_Research_Paper_SFIT.docx) | Full academic paper following IEEE references & institutional formatting ([`build_research_paper_docx.py`](build_research_paper_docx.py)) |
| **Phase-1 Presentation** | [`OmniSign_3D_Phase1_Official_Template.pptx`](OmniSign_3D_Phase1_Official_Template.pptx) | 17-slide Phase-1 problem, dataset, preprocessing & baseline BiLSTM review ([`generate_phase1_presentation.py`](generate_phase1_presentation.py)) |
| **Phase-2 Presentation** | [`OmniSign_3D_Phase2_Official_Template.pptx`](OmniSign_3D_Phase2_Official_Template.pptx) | 17-slide Phase-2 architecture, training, error analysis & 3D synthesis review ([`generate_presentation.py`](generate_presentation.py)) |
| **Phase-3 Presentation** | [`OmniSign_3D_Phase3_Official_Template.pptx`](OmniSign_3D_Phase3_Official_Template.pptx) | 19-slide Final Review deck with literature tables, comparisons & deliverables ([`generate_phase3_presentation.py`](generate_phase3_presentation.py)) |
| **Core Source Code PDF** | [`Project_Source_Code_small.pdf`](Project_Source_Code_small.pdf) | High-density 30-page syntax-highlighted PDF of core ML, vision & UI logic ([`build_compact_source_code_pdf.py`](build_compact_source_code_pdf.py)) |

---

## 📁 Project Directory Structure

```text
ASL-translator/
├── app.py                                    # Flask REST backend, ensemble inference & NLP engine
├── index.html                                # Studio UI, Three.js 3D avatars & MediaPipe client
├── live_test.py                              # Standalone desktop OpenCV real-time recognizer
├── requirements.txt                          # Python dependencies
├── classes.json                              # 100 WLASL benchmark gloss labels
├── classes_2000.json                         # 2,000 WLASL vocabulary gloss labels
├── avatar.glb                                # 3D PBR Cartoon Robo character asset
│
├── transformer_wlasl_100.h5                  # Trained Spatial-Temporal Transformer weights
├── bilstm_wlasl_100_optimized.h5             # Trained Optimized BiLSTM weights
│
├── static_dataset/                           # 2,000 pre-computed 3D sign trajectory JSON files
│   ├── hello.json
│   ├── mother.json
│   └── ... (2,000 total .json files)
│
├── train_model.py                            # WLASL-100 Transformer training script
├── train_model_2000.py                       # Scaled WLASL-2000 Transformer training script
├── extract_features_parallel.py              # Multiprocess MediaPipe 225-dim feature extractor
├── split_directories.py                      # WLASL train/val/test video partition script
│
├── paper_assets/                             # Studio UI preview, architecture & benchmark plots
├── generate_paper_assets.py                  # Matplotlib figure generator
├── build_research_paper_docx.py              # Research paper (.docx) compiler
├── build_compact_source_code_pdf.py          # Two-column syntax-highlighted PDF generator
├── generate_phase1_presentation.py           # Phase-1 deck generator
├── generate_presentation.py                  # Phase-2 deck generator
├── generate_phase3_presentation.py           # Phase-3 deck generator
├── OmniSign_3D_Research_Paper_SFIT.docx      # Academic research paper
├── OmniSign_3D_Phase1_Official_Template.pptx # Phase-1 presentation
├── OmniSign_3D_Phase2_Official_Template.pptx # Phase-2 presentation
├── OmniSign_3D_Phase3_Official_Template.pptx # Phase-3 presentation
└── Project_Source_Code_small.pdf             # Compact core logic PDF listing
```

---

## 📡 REST API Reference

| Endpoint | Method | Purpose | Request / Key Response Fields |
| :--- | :---: | :--- | :--- |
| `/` | `GET` | Serve web studio | Serves [`index.html`](index.html) |
| `/api/status` | `GET` | Backend telemetry | `{status, models, ensemble_weights, num_classes, total_3d_signs, input_shape}` |
| `/api/health` | `GET` | Health probe | `{status, timestamp, models_loaded}` |
| `/api/vocabulary` | `GET` | Sign catalog & categories | `{count, total_dataset_classes, total_3d_signs, classes, all_classes, signs_3d, categories}` |
| `/api/predict` | `POST` | Real-time sign prediction | **In:** `{"landmarks": [[225 floats], ...]}` → **Out:** `{prediction, confidence, percent, top_predictions, latency_ms}` |
| `/api/translate-text` | `GET`/`POST` | Sentence to 3D keyframes | **In:** `{"sentence": "..."}` → **Out:** `{input_text, asl_glosses, skipped_words, word_timings, total_frames, frames}` *(aliases: `/api/get-motion`, `/api/motion`)* |
| `/api/assemble-sentence` | `POST` | Glosses to English sentence | **In:** `{"words": ["doctor", "give", "medicine"]}` → **Out:** `{asl_glosses, english_sentence}` |
| `/api/transcribe-video` | `POST` | Full video file transcription | **In:** multipart form `video` or `file` → **Out:** `{success, filename, duration_sec, fps, total_frames, recognized_words, english_sentence, segments}` |

---

## 🚀 Quick Start & Installation Guide

### Prerequisites
- **Python 3.10 or 3.11** (recommended for TensorFlow 2.16 + MediaPipe compatibility)
- Modern browser with WebGL support (Chrome, Edge, Firefox, Brave)
- Webcam for live gesture recognition

### Setup & Launch
```bash
# 1. Clone the repository
git clone https://github.com/joelvarghese023-ship-it/ASL-translator.git
cd ASL-translator

# 2. Create and activate virtual environment
python -m venv sign_lang_env

# Windows:
.\sign_lang_env\Scripts\activate
# macOS / Linux:
source sign_lang_env/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the Studio server
python app.py
```
Then open **[http://localhost:5000](http://localhost:5000)** in your browser.

---

## 🖥️ Desktop OpenCV Mode

To run standalone real-time webcam gesture recognition in an OpenCV window:
```bash
python live_test.py
```
- Displays live pose/hand skeleton overlays, prediction banner, confidence gauge, FPS counter, and Top-3 candidate bars.
- Press <kbd>q</kbd> to exit.

---

## ⌨️ Keyboard Shortcuts Reference

| Key | Action |
| :---: | :--- |
| <kbd>Space</kbd> | Play / Pause 3D avatar animation |
| <kbd>&larr;</kbd> / <kbd>&rarr;</kbd> | Step backward / forward 1 frame |
| <kbd>L</kbd> | Toggle animation looping |
| <kbd>C</kbd> | Toggle webcam stream on / off |
| <kbd>R</kbd> | Reset 3D camera orbit view |
| <kbd>V</kbd> | Open / Close 2,000-Sign Vocabulary Modal |
| <kbd>Esc</kbd> | Close active modal |

---

## 📄 License & Citation

This project is licensed under the **MIT License** — see [`LICENSE`](LICENSE) for details.

```bibtex
@misc{omnisign3d2026,
  author = {Joel Joe Varghese},
  title = {OmniSign 3D: Bidirectional American Sign Language Recognition and 3D Kinematic Motion Synthesis},
  year = {2026},
  publisher = {GitHub},
  howpublished = {\url{https://github.com/joelvarghese023-ship-it/ASL-translator}}
}
```
