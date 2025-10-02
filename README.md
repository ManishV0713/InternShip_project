# InternShip_project

Alternating Pattern Detection & Classification using YOLOv8

This project performs real-time object detection and alternating pattern classification using a custom-trained YOLOv8 model. It identifies objects such as mark, unmarked, empty, and boundary, and determines if the detected pattern is alternating (horizontal/vertical).

📁 Folder Structure
├── Dataset/                
├── trained_model/
│   └── detect/
│       └── training/
│           └── weights/
│               └── best.pt           # Custom trained YOLOv8 weights
├── detection&classification_code.ipynb  # Jupyter Notebook with all detection logic
├── Performance_evaluation.pdf        # Report or metrics about model performance
├── yolov8n.pt                        # Base YOLOv8 model before training




🛠 Requirements
Install the required dependencies:

pip install ultralytics
pip install opencv-python
pip install numpy


How to Run

1. Real-Time Detection via Webcam

Runs detection using your device's webcam and overlays classification results.
model = YOLO("trained_model/detect/training/weights/best.pt")
# Starts webcam and processes frames


2. Detection on a Single Image

Modify the image path in the code:
results = model("Dataset/test/images/your_image.jpg")

