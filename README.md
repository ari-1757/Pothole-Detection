# Pothole Detection using YOLO

## 📌 Overview

This project implements **pothole detection** using the **YOLO (You Only Look Once)** object detection model. The system automatically detects potholes from images or video streams, making it suitable for **road safety analysis, smart city infrastructure, and maintenance planning**.

YOLO is chosen for its **real-time performance**, high accuracy, and ability to detect objects in a single forward pass of the network.

---

## 🚀 Features

* Real-time pothole detection
* Supports images, videos, and live camera feeds
* High-speed inference using YOLO
* Easy dataset customization and retraining
* Scalable for smart city and GIS applications

---

## 🧠 Model Architecture

* **Model Used:** YOLO (YOLOv5 / YOLOv8 – configurable)
* **Framework:** PyTorch
* **Detection Type:** Single-stage object detection
* **Classes:**

  * `pothole`

---

## 📂 Project Structure

```
Pothole-Detection-YOLO/
│
├── data/
│   ├── images/
│   │   ├── train/
│   │   └── val/
│   ├── labels/
│   │   ├── train/
│   │   └── val/
│   └── data.yaml
│
├── models/
│   └── yolov8.yaml
│
├── runs/
│   └── detect/
│
├── train.py
├── detect.py
├── requirements.txt
└── README.md
```

---

## 📊 Dataset

* Annotated pothole images in **YOLO format**
* Each label file contains:

  ```
  class_id x_center y_center width height
  ```
* Image formats supported: `.jpg`, `.png`

You can use:

* Custom road images
* Public datasets (e.g., Kaggle pothole datasets)

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/pothole-detection-yolo.git
cd pothole-detection-yolo
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🏋️ Training the Model

Update `data.yaml` with dataset paths:

```yaml
train: data/images/train
val: data/images/val
nc: 1
names: ['pothole']
```

Run training:

```bash
yolo train model=yolov8n.pt data=data.yaml epochs=50 imgsz=640
```

---

## 🔍 Detection / Inference

### Image Detection

```bash
yolo detect model=best.pt source=road.jpg
```

### Video Detection

```bash
yolo detect model=best.pt source=road_video.mp4
```

### Live Camera

```bash
yolo detect model=best.pt source=0
```

---

## 📈 Results

* Bounding boxes drawn around detected potholes
* Confidence score displayed
* Output saved in `runs/detect/`

---

## 🛠 Applications

* Smart city road monitoring
* Automated road maintenance systems
* Autonomous vehicle navigation support
* Government infrastructure planning

---

## 🔮 Future Enhancements

* Severity classification (small, medium, large potholes)
* GPS-based pothole mapping
* Mobile deployment (Android / iOS)
* Integration with GIS systems

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 👤 Author

**Arihara Suthan**
AI / ML Enthusiast

---

## ⭐ Acknowledgements

* Ultralytics YOLO
* Open-source pothole datasets
* PyTorch community

---

Feel free to ⭐ this repository and contribute!
