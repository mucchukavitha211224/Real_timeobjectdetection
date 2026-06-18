# 🚀 Real-Time LiDAR and Camera Fusion for Intelligent Object Detection

A real-time perception system that combines **YOLOv8-based object detection** with **LiDAR sensor fusion** to improve environmental awareness for autonomous driving and robotic applications. The system estimates object distances, visualizes a Bird's Eye View (BEV) radar, and provides an interactive Heads-Up Display (HUD) with collision alerts and real-time analytics.

---

## 📖 Overview

Modern autonomous systems rely on multiple sensors to accurately perceive their surroundings. Cameras provide rich visual information, while LiDAR offers precise depth measurements. This project integrates both modalities into a unified perception pipeline capable of detecting objects, estimating distances, and visualizing the surrounding environment in real time.

When LiDAR data is unavailable, the system automatically switches to simulated LiDAR generated from camera detections, making the project suitable for both hardware-based deployments and software-only demonstrations.

---

## ✨ Key Features

- Real-time object detection using **YOLOv8**
- Camera and LiDAR sensor fusion
- Monocular distance estimation
- Support for real LiDAR datasets
- Automatic simulated LiDAR generation
- Bird's Eye View (BEV) radar visualization
- Interactive Heads-Up Display (HUD)
- Object confidence and distance visualization
- Collision warning system with multiple alert levels
- Real-time FPS monitoring
- Webcam input support
- Video recording capability
- Screenshot capture functionality

---

## 🏗️ System Architecture

```text
Camera Stream
      │
      ▼
YOLOv8 Object Detection
      │
      ▼
Distance Estimation
      │
      ▼
LiDAR Processing
      │
      ▼
Sensor Fusion
      │
      ▼
HUD Rendering + BEV Radar
      │
      ▼
Real-Time Visualization
```

---

## 🛠️ Technology Stack

| Category | Technologies |
|----------|--------------|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Deep Learning | YOLOv8 (Ultralytics) |
| Data Processing | NumPy, Pandas |
| Machine Learning | Scikit-learn (DBSCAN) |
| Sensor Fusion | Camera + LiDAR |
| Visualization | OpenCV HUD & BEV |

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/lidar-camera-fusion.git
cd lidar-camera-fusion
```

Install dependencies

```bash
pip install ultralytics opencv-python numpy pandas scikit-learn
```

---

## ▶️ Usage

Run using webcam

```bash
python lidar_camera_fusion_realtime.py
```

Use a LiDAR dataset

```bash
python lidar_camera_fusion_realtime.py --lidar lidar_with_pose.csv
```

Use another YOLO model

```bash
python lidar_camera_fusion_realtime.py --model yolov8s.pt
```

Record output

```bash
python lidar_camera_fusion_realtime.py --record output.mp4
```

---

## 📊 Core Components

- YOLOv8-based object detection
- Monocular distance estimation
- LiDAR preprocessing and filtering
- DBSCAN point cloud clustering
- LiDAR-to-camera projection
- Sensor fusion engine
- Bird's Eye View (BEV) radar
- Interactive HUD visualization
- Multi-level collision alert system

---

## 🚘 Applications

- Autonomous Vehicles
- Advanced Driver Assistance Systems (ADAS)
- Mobile Robotics
- Smart Surveillance
- Warehouse Automation
- Indoor Navigation
- Robotics Research
- Intelligent Transportation Systems

---

## 🔬 Future Enhancements

- Multi-object tracking (DeepSORT/ByteTrack)
- ROS2 integration
- TensorRT acceleration
- 3D object detection
- Lane detection
- Semantic segmentation
- Multi-camera support
- GPS and IMU integration
- Real-time object trajectory prediction

---

## 📸 Results
<img width="1600" height="787" alt="WhatsApp Image 2026-06-18 at 2 31 03 PM (2)" src="https://github.com/user-attachments/assets/5b09605b-9962-4161-8def-f2c5f0e55a14" />
---

### Bird's Eye View (BEV)

> <img width="1600" height="787" alt="WhatsApp Image 2026-06-18 at 2 31 04 PM" src="https://github.com/user-attachments/assets/38d1b8b0-8b34-4ee2-9e7d-dc6049e46e4b" />


---

### Sensor Fusion Visualization

> <img width="1600" height="787" alt="WhatsApp Image 2026-06-18 at 2 31 03 PM (3)" src="https://github.com/user-attachments/assets/e4d7dd84-0b14-48cd-87a4-2e826a1be0f3" />


---

### Collision Warning Dashboard

> <img width="1600" height="850" alt="WhatsApp Image 2026-06-18 at 2 31 04 PM (1)" src="https://github.com/user-attachments/assets/4dbfc75f-5539-4724-9438-b175bd46aa2f" />



## 👩‍💻 Author

**Kavitha**

B.Tech – Computer Science and Engineering (data science)

Passionate about Computer Vision, Artificial Intelligence, Robotics, Autonomous Systems, and Deep Learning.

---
