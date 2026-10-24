# Pothole Detection using YOLO

A computer vision project for detecting potholes on road surfaces using YOLO, trained on a dataset of approximately 5,000 images.

## Features
- **Accurate Detection:** Trained on ~5,000 road images to identify potholes under various conditions.
- **Count & Visualize:** Highlights detected potholes with bounding boxes and counts total occurrences.
- **User-Friendly GUI:** Includes an interactive desktop interface for testing images quickly.

## Installation

1. Clone or download this repository.
2. Install the required dependencies:

```bash
pip install ultralytics pillow opencv-python
```

## How to Use

### 1. Run the GUI (Recommended)
Launch the graphical interface to upload and test images interactively:
```bash
python gui.py
```

### 2. Run Inference via Script
Perform detection directly via Python:
```bash
python detect.py
```

### 3. Training
To train or fine-tune models using your dataset:
```bash
python train.py
```

## Project Structure
- `gui.py` - Desktop application interface to test and view pothole detections.
- `detect.py` - Inference script for single image detection and pothole counting.
- `train.py` - Script for training YOLO models.
- `data.yaml` - Dataset configuration file.
