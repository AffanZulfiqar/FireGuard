

# 🔥 FireGuard

### AI-Powered Fire & Smoke Detection at the Edge

\<p align="center">   \<strong>Intelligent Detection • Edge Computing • Centralized Monitoring\</strong> \</p>

\<p align="center">   An academic research project exploring computer-vision-based fire and smoke detection using NVIDIA Jetson Nano and a centralized alert monitoring system. \</p>

\<p align="center">   \<a href="[https://youtu.be/1SLCU02BgzA](https://youtu.be/1SLCU02BgzA)">\<strong>▶️ Watch Video Demo\</strong>\</a> \</p>

---

## 🚀 Overview

FireGuard is an AI-based fire and smoke detection prototype designed to combine visual detection, edge computing, and alert monitoring into a unified system.

The project explores how computer vision can support early fire-event awareness through edge inference and centralized alert handling.

## ✨ Key Features

|            🔍 AI Detection            |       🖥️ Edge Computing      |     🚨 Alert Monitoring    |
| :-----------------------------------: | :---------------------------: | :------------------------: |
| Vision-based fire and smoke detection | NVIDIA Jetson Nano deployment | Centralized alert handling |

- Configurable detection behavior
- Alert acknowledgment workflow
- Edge-to-server system architecture
- Research-based evaluation and live testing

---

## 🧠 Model Evaluation

\<p align="center">   \<strong>Validation Performance\</strong> \</p>

| Metric         |   Score   |
| :------------- | :-------: |
| **mAP\@50**    | **80.5%** |
| **mAP\@50–95** | **51.9%** |
| **Precision**  | **81.1%** |
| **Recall**     | **74.4%** |
| **F1-score**   | **77.6%** |

\<sub>Results are reported from the thesis evaluation. Refer to the thesis for evaluation methodology and class-specific definitions.\</sub>

### Training Configuration

| Configuration       | Value                                       |
| :------------------ | :------------------------------------------ |
| Dataset             | Approximately 21,000 images                 |
| Training            | 200 epochs                                  |
| Optimizer           | SGD                                         |
| Selected checkpoint | Epoch 167                                   |
| Input image size    | 640 × 640                                   |
| Dataset split       | 70% Training / 20% Validation / 10% Testing |

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A[Camera Input] --> B[Edge Device]
    B --> C[Fire & Smoke Detection]
    C --> D[Detection Events]
    D --> E[Central Monitoring Server]
    E --> F[Alert Review & Acknowledgment]
```

## 🧪 Live Testing

**Test period:** 21–22 April 2026

| Test Observation    | Result |
| :------------------ | :----: |
| Alerts generated    | **18** |
| Alerts acknowledged | **18** |

These results represent the documented test period and do not imply guaranteed performance in all environments.

---

## ⚙️ Edge Deployment

| Component         | Platform              |
| :---------------- | :-------------------- |
| Edge Hardware     | NVIDIA Jetson Nano    |
| Software Platform | JetPack 4.6.1         |
| Detection         | Computer Vision Model |
| Monitoring        | Centralized Server    |

> FireGuard is a research prototype. No validated TensorRT deployment or quantified inference-latency benchmark is claimed.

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

1. Clone the repository.
2. Review the required dependencies and system requirements.
3. Configure the server and edge components.
4. Set the appropriate camera and detection settings.
5. Follow the installation instructions for your target environment.

### NVIDIA Jetson Nano

Refer to [**`JETSON_SETUP_GUIDE.txt`**](JETSON_SETUP_GUIDE.txt) for device-specific setup instructions.

---

## ⚠️ Limitations

FireGuard is an academic research prototype and is **not a certified fire-safety product**.

It must not replace approved fire alarms, smoke detectors, or emergency response systems.

The project does not claim certified life-safety performance, guaranteed detection in all environments, unlimited camera scalability, or verified sub-500-ms latency.

---

## 🔮 Future Work

- Broader real-world validation
- Robustness across lighting and environmental conditions
- Expanded multi-camera evaluation
- Improved edge-device optimization
- Enhanced audit and monitoring capabilities
- Further model deployment improvements

---

## 🎬 Video Demonstration

\<p align="center">   \<a href="[https://youtu.be/1SLCU02BgzA](https://youtu.be/1SLCU02BgzA)">     \<img src="[https://img.youtube.com/vi/1SLCU02BgzA/maxresdefault.jpg](https://img.youtube.com/vi/1SLCU02BgzA/maxresdefault.jpg)" alt="FireGuard Video Demo" width="80%">   \</a> \</p>

\<p align="center">   \<a href="[https://youtu.be/1SLCU02BgzA](https://youtu.be/1SLCU02BgzA)">▶️ Watch FireGuard on YouTube\</a> \</p>



