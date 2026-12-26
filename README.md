# Real-Time Vehicle Speed Detection System (YOLO11 + Perspective Transform)

Automated traffic speed estimation system using **YOLO11** (`yolo11n.pt`), multi-object tracking, and camera perspective transformation (`app.py`, `main.py`, `ptc.py`, `speed/`).

## Uniqueness & Key Capabilities
- **Perspective-Calibrated Speed Estimation**: Maps 2D pixel displacements into real-world road distances via perspective transformation (`ptc.py`), eliminating camera-angle distortion.
- **Interactive Monitoring**: Includes a web interface (`app.py`) and annotated video outputs (`outputs/`).

## Quick Start
```bash
git clone https://github.com/Abdul-Insighht/Vehicle-Speed-Detection-System.git
cd Vehicle-Speed-Detection-System
pip install -r requirements.txt
streamlit run app.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)
