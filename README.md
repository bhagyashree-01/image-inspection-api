
# Image Inspection API

AI-powered Image Inspection REST API built using FastAPI and YOLOv8n.

## 1. Project Overview

This project provides an image inspection system that detects people and selected vehicles in uploaded images using a pretrained YOLO model.

It stores inspection results and detection details in an SQLite database.

## 2. Features

- Image upload (JPEG and PNG)
- YOLO object detection
- People counting
- Confidence threshold configuration
- Inspection history
- Detection management
- Reanalysis of images
- SQLite database persistence
- REST API documentation using Swagger UI
- Automated testing using Pytest

## 3. Technologies Used

- Python 3.13
- FastAPI
- YOLOv8n
- Ultralytics
- SQLAlchemy
- SQLite
- OpenCV
- Pillow
- Pytest

## 4. Model Configuration

- Model: YOLOv8n
- Default confidence threshold: 0.25
- NMS IoU threshold: 0.45
- Maximum people threshold: 5

Increasing the confidence threshold generally reduces false positives but may increase false negatives.

## 5. Installation

Clone the repository:

```bash
git clone https://github.com/bhagyashree-01/image-inspection-api.git
cd image-inspection-api
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 6. Run the Application

```bash
python -m uvicorn app.main:app --reload
```

Open Swagger documentation:

http://127.0.0.1:8000/docs

## 7. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /inspections/ | Upload and inspect image |
| GET | /inspections/ | Get inspections |
| GET | /inspections/{id} | Get inspection details |
| GET | /inspections/{id}/image | Retrieve image |
| PUT | /inspections/{id} | Update inspection |
| POST | /inspections/{id}/reanalyze | Reanalyse image |
| DELETE | /inspections/{id} | Delete inspection |
| PATCH | /detections/{id} | Correct detection |
| DELETE | /detections/{id} | Delete detection |
| GET | /stats | Get statistics |
| GET | /health | Health check |

## 8. Database

SQLite is used for persistent storage.

Two main tables:
- Inspections
- Detections

## 9. Evaluation

Evaluation dataset: 20 images.

Confidence thresholds:
- 0.25
- 0.50
- 0.70

Evaluation metrics:
- Mean Absolute Error (MAE)
- Exact Match Accuracy

Results must be reported using independently verified ground-truth people counts.

## 10. Testing

Run automated tests:

```bash
python -m pytest -v
```

## 11. Future Improvements

- Improve detection accuracy
- Add annotated image retrieval
- Add additional evaluation datasets
- Improve error handling
- Add authentication and authorization

## 12. Author

Bhagyashree Kale
