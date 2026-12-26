# Real-Time Vehicle Speed Detection System (YOLO11 + Perspective Transform)

Automated traffic speed estimation pipeline using **YOLO11 (`yolo11n.pt`)**, **Supervision (`sv`)** multi-object tracking, and **OpenCV perspective transformation** (`app.py`, `main.py`, `ptc.py`, `speed/`).

## What Makes It Different
- **Perspective-Calibrated Speed Math**: Instead of naive pixel-per-frame heuristics that fail under camera tilt, `app.py` and `main.py` project a 4-point road polygon (`SOURCE`) onto a metric bird's-eye rectangle (`TARGET_WIDTH=25m`, `TARGET_HEIGHT=250m`) via `cv2.getPerspectiveTransform`, computing speed in km/h from real-world displaced meters over `fps`.
- **Temporal Smoothing**: Buffers per-track vertical positions in `deque` structures to reduce bounding-box jitter.

## Pipeline Architecture
```mermaid
flowchart LR
  A["Traffic Video (vehicles1280x720.mp4)"] --> B["YOLO11 Detection + Supervision ByteTrack"]
  B --> C["Perspective Transform (SOURCE Polygon -> 25m x 250m Bird's-Eye)"]
  C --> D["Track Deque Displacement / FPS -> km/h Overlay"]
```

## Results
Real-time speed annotations and sample outputs are written to video under `outputs/` and `speed/data/`; quantitative ground-truth radar error metrics are not logged in the repository.

## Project Structure
```
Vehicle-Speed-Detection-System/
├── app.py                  # YOLO11 + Supervision perspective-transformed speed estimator
├── main.py                 # Extended polygon configuration speed estimator
├── ptc.py                  # Speed estimation script using speed.utilits helpers
├── test.py                 # Centroid-based pixel-to-meter prototype
├── yolo11n.pt              # Pretrained YOLO11 nano weights
├── speed/                  # Utilities, sample video (vehicles1280x720.mp4), notebooks & visuals
└── requirements.txt
```

## Tech Stack
Python · Ultralytics YOLO11 · Supervision (`sv`) · OpenCV · NumPy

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
