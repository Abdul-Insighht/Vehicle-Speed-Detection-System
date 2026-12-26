# Real-Time Vehicle Speed Detection System (YOLO11 + Perspective Transform)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![YOLO11](https://img.shields.io/badge/Ultralytics-YOLO11-00FFFF)](https://github.com/ultralytics/ultralytics)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)


Automated traffic speed estimation system using **YOLO11**, multi-object tracking, and **OpenCV perspective transformation** to compute real-world vehicle speeds in km/h from monocular traffic video.

## Overview
Naive pixel-per-frame speed estimation breaks down under camera tilt and perspective foreshortening. This system maps a calibrated 4-point road polygon onto a metric bird's-eye plane (`25m x 250m`) and tracks per-vehicle displacement over video frame rate to estimate accurate speeds.

## Key Features & What Makes It Different
- **Perspective-Calibrated Speed Estimation**: Transforms angled traffic-camera coordinates into a metric top-down grid via `cv2.getPerspectiveTransform`, correcting perspective distortion.
- **Temporal Displacement Smoothing**: Buffers per-track positions in sliding queues to suppress bounding-box jitter across frames.

## System Pipeline
```mermaid
flowchart LR
  A["Traffic Video Stream"] --> B["YOLO11 Detection & ByteTrack"]
  B --> C["Perspective Transform (25m x 250m Bird's-Eye)"]
  C --> D["Temporal Displacement / FPS -> km/h Overlay"]
```

## Results
Real-time speed annotations and sample outputs are written to video under `outputs/`; quantitative ground-truth radar error metrics are not logged in the repository.

## Project Structure
```
Vehicle-Speed-Detection-System/
├── app.py                  # Perspective-transformed speed estimator
├── main.py                 # Extended polygon configuration speed estimator
├── ptc.py                  # Speed estimation using utility helpers
├── test.py                 # Centroid-based pixel-to-meter prototype
├── yolo11n.pt              # Pretrained YOLO11 nano weights
├── speed/                  # Utilities, sample video, notebooks & visuals
└── requirements.txt
```

## Tech Stack
Python · Ultralytics YOLO11 · Supervision · OpenCV · NumPy

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Vehicle-Speed-Detection-System.git
cd Vehicle-Speed-Detection-System
pip install -r requirements.txt
python app.py --source_video_path speed/data/vehicles1280x720.mp4 --target_video_path outputs/result.mp4
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
