# Ultrasound B-lines Detection

This repository contains a trained YOLOv8 model (`best.pt`) for detecting B-lines in lung ultrasound images — a key finding in pulmonary edema, COVID-19, and other respiratory conditions.

## 📦 Files
- `best.pt` — Trained YOLOv8 model for B-line detection.

## 🧠 Training Info
- Model: YOLOv8n
- Classes: 1 (B-line)
- Framework: Ultralytics YOLOv8
- Input size: 640x640

## 🧪 Quick Test (Python)
```python
from ultralytics import YOLO
model = YOLO("best.pt")
results = model("your_image.jpg")
results.show()
