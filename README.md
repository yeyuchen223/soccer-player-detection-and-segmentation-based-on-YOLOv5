# Custom Object Detection and Instance Segmentation using YOLOv5 👁️

## Overview
This repository contains a customized implementation of the **YOLOv5** framework, specifically trained for object detection and instance segmentation tasks. Originally developed as part of a Digital Image Processing project, this repository includes not only the core YOLOv5 architecture but also the custom-trained model weights, making it ready for out-of-the-box inference and further fine-tuning.

## Features
* **Custom Trained Weights:** Includes highly optimized pre-trained weights for specific tasks:
  * `Detect.pt`: Model weights for bounding box object detection.
  * `Seg.pt`: Model weights for precise pixel-level instance segmentation.
* **Complete Pipeline:** Contains the full suite of YOLOv5 scripts for training (`train.py`), validation (`val.py`), and real-time inference (`detect.py`).
* **Custom Dataset Configuration:** Includes `usb.yaml` for custom dataset class definitions and path routing.
* **Chinese Font Support:** Integrated `.ttf` and `.otf` font files ensure proper rendering of Chinese labels on bounding boxes during visual inference.

## Tech Stack
* **Deep Learning Framework:** PyTorch
* **Architecture:** YOLOv5 (Ultralytics)
* **Language:** Python
* **Interactive Exploration:** Jupyter Notebook (`tutorial.ipynb`)

## Repository Structure
```text
.
├── classify/ & segment/ # Task-specific modules (classification & segmentation)
├── models/              # YOLOv5 network architecture definitions
├── utils/               # Utility functions (metrics, plotting, callbacks)
├── Img/                 # Directory for test/demo images
├── Detect.pt            # Custom-trained Object Detection weights
├── Seg.pt               # Custom-trained Instance Segmentation weights
├── usb.yaml             # Custom dataset configuration file
└── detect.py / train.py # Core scripts for inference and training
```

## Getting Started

### Prerequisites
* Python 3.8 or later
* PyTorch (version >= 1.7.0)

### Installation & Inference
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/yeyuchen223/your-repo-name.git](https://github.com/yeyuchen223/your-repo-name.git)
    ```

2.  **Run Object Detection Inference:**
    Use the custom `Detect.pt` weights to run inference on images located in the `Img/` folder:
    ```bash
    python detect.py --weights Detect.pt --source Img/ --data usb.yaml
    ```

3.  **Run Instance Segmentation Inference:**
    (If using the segmentation module, you can run the segmentation script with `Seg.pt`):
    ```bash
    python segment/predict.py --weights Seg.pt --source Img/ --data usb.yaml
    ```
    *Note: Inferred results (images with drawn bounding boxes or masks) will typically be saved in the `runs/detect/` or `runs/predict/` directory.*
