

# 🔥 FireGuard

### AI-Powered Fire & Smoke Detection at the Edge

<p align="center">
  <strong>Intelligent Detection • Edge Computing • Centralized Monitoring</strong>
</p>

<p align="center">
  An academic research project exploring computer-vision-based fire and smoke detection using NVIDIA Jetson Nano and a centralized alert monitoring system.
</p>

---

## 🚀 Overview

FireGuard is an AI-powered fire and smoke detection prototype that integrates computer vision, edge computing, and centralized alert monitoring into a unified system.

The system performs object detection at the edge and transmits confirmed detection events to a central monitoring application, where operators can review and acknowledge alerts.

## ✨ Key Features

| 🔍 AI Detection | 🖥️ Edge Computing | 🚨 Alert Monitoring |
|:---:|:---:|:---:|
| Three-class object detection | NVIDIA Jetson Nano deployment | Centralized alert handling |

- Fire, smoke, and other-class detection
- Configurable detection thresholds and frame settings
- Consecutive-frame alert confirmation
- Snapshot and short-clip evidence capture
- Centralized alert acknowledgment workflow
- Edge-to-server communication
- Camera management and monitoring

---

## 🧠 Model Evaluation

**Validation Performance**

| Metric | Score |
|:---|:---:|
| **mAP@50** | **80.5%** |
| **mAP@50–95** | **51.9%** |
| **Precision (class-averaged)** | **81.1%** |
| **Recall (class-averaged)** | **74.4%** |
| **F1-score** | **77.6%** |

### Class-wise Average Precision

| Detection Class | AP@50 |
|:---|:---:|
| Fire | 89.4% |
| Smoke | 87.9% |
| Other | 63.7% |

<sub>Metrics are from the best validation checkpoint at epoch 167. Values are rounded from the thesis training results.</sub>

### Training Configuration

| Configuration | Value |
|:---|:---|
| Model | Ultralytics YOLO26s |
| Dataset | FireSmokeDataset-2 (Roboflow) |
| Dataset size | Approximately 21,000 annotated images |
| Detection classes | Fire, Smoke, Other |
| Training epochs | 200 |
| Optimizer | SGD |
| Best checkpoint | Epoch 167 |
| Input resolution | 640 × 640 |
| Dataset partition | 70% Training / 20% Validation / 10% Testing |

<sub>The dataset partition follows the conventional split supplied with the dataset. Exact image counts per split were not separately recorded in the training artefacts.</sub>

---

## 🏗️ System Architecture

The architecture follows an edge-to-application workflow, from camera input and local inference to centralized event storage and operator monitoring.

```mermaid
flowchart LR
    A[Camera Input] --> B[NVIDIA Jetson Nano]
    B --> C[YOLO26s Detection]
    C --> D[Alert Confirmation]
    D --> E[FastAPI Server]
    E --> F[SQLite Database]
    E --> G[PySide6 Monitoring Application]
    F --> G
    G --> H[Alert Review & Acknowledgment]
```

---

## 🧪 Live Testing

**Test period:** 21–22 April 2026

| Test Observation | Result |
|:---|:---:|
| Alerts generated | **18** |
| Alerts acknowledged | **18** |

These observations are based on the documented live test sessions and retained system records. They demonstrate end-to-end system operation during testing, not guaranteed performance in every environment or a formal external-operator trial.

---

## ⚙️ Edge Deployment

| Component | Technology / Platform |
|:---|:---|
| Edge Hardware | NVIDIA Jetson Nano |
| Software Platform | JetPack 4.6.1 |
| Detection Model | Ultralytics YOLO26s |
| Deep Learning Framework | PyTorch |
| Communication | Token-authenticated WebSocket |
| Backend | FastAPI |
| Database | SQLite |
| Desktop Application | PySide6 |

### Alert Confirmation

FireGuard uses temporal alert gating to reduce false alerts caused by isolated detections:

- Requires **10 consecutive positive frames** by default before confirming an alert.
- Enforces a **10-second per-camera cooldown** by default.
- Both settings are configurable through the application.

> FireGuard is a research prototype. A validated TensorRT deployment and quantified inference-latency benchmark are not claimed.

---

## 📁 Project Structure

```text
FireGuard/
├── edge/                   # Edge detection component
├── server/                 # Server-side monitoring
├── model/                  # Model-related files
├── app.py                  # Application entry point
├── JETSON_SETUP_GUIDE.txt  # Jetson deployment guide
├── FireGuard_Setup.iss     # Installer configuration
└── README.md
```

---

## 🛠️ Getting Started

### Desktop control centre (Windows 10/11, Python 3.10+)

```powershell
git clone https://github.com/AffanZulfiqar/FireGuard.git
cd FireGuard
python -m venv server\venv
server\venv\Scripts\activate
pip install -r server\requirements.txt
python app.py
```

The embedded server listens on port 8000 (API documentation at `http://localhost:8000/docs`). Settings, including the edge token, are changed in the application's Settings screen; there is no `.env` file.

### NVIDIA Jetson Nano (JetPack 4.6.1)

Follow `JETSON_SETUP_GUIDE.txt` to flash JetPack and install NVIDIA's CUDA-enabled PyTorch. Then:

```bash
git clone https://github.com/AffanZulfiqar/FireGuard.git
cd FireGuard/edge
pip install -r requirements.txt
# Copy your trained weights to edge/best.pt (weights are not in the repository)
# Edit config.yaml: server.url (ws://PC_IP:8000/ws/edge), server.token, cameras
python main.py
```

The token in `edge/config.yaml` must match the edge token in the desktop Settings screen. The edge pipeline starts idle and begins monitoring when the desktop application connects. Never commit real camera credentials or tokens.

### Testing on one PC (no Jetson)

Run `start_background_edge.bat` to start the edge process on the same Windows machine, pointed at `ws://127.0.0.1:8000/ws/edge`. It needs a virtual environment at `edge\edge_venv` and `best.pt` in `edge\`.



## ⚠️ Limitations

FireGuard is an academic research prototype and is **not a certified fire-safety product**.

It must not replace approved fire alarms, smoke detectors, or emergency response systems.

The project does not claim:

- Certified life-safety performance
- Guaranteed detection in all environments
- Unlimited camera scalability
- Verified inference-latency performance
- A validated TensorRT deployment

---

## 🔮 Future Work

- Broader real-world validation
- Improving detection of difficult distractor examples
- Robustness across lighting and environmental conditions
- TensorRT optimization and measured edge-device benchmarking
- Expanded multi-camera and multi-site support
- Enhanced security, authentication, and audit capabilities
- Further model deployment improvements

---

## 🎬 Video Demonstration

<p align="center">
  <a href="https://youtu.be/1SLCU02BgzA">
    <strong>▶️ Watch FireGuard on YouTube</strong>
  </a>
</p>

---

