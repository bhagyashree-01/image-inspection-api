# image-inspection-api
AI-powered Image Inspection REST API using FastAPI and YOLOv8

# Image Inspection API

An AI-powered image inspection REST API built using FastAPI, Python, YOLOv8n, and SQLite.

## 1. Project Overview

This project detects people and selected vehicles in uploaded images using a pretrained YOLOv8n model. It stores inspection results and object detections in an SQLite database.

## 2. Features

- Image upload (JPEG and PNG)
- YOLO-based object detection
- People and vehicle counting
- Confidence threshold configuration
- Inspection history
- Detection storage in SQLite
- Inspection status classification
- REST API using FastAPI
- Automated API tests using Pytest

## 3. Technologies Used

- Python 3.13
- FastAPI
- YOLOv8n
- Ultralytics
- OpenCV
- SQLAlchemy
- SQLite
- Pydantic
- Pytest

## 4. Project Structure

```text
image-inspection-api/
│
├── app/
│   ├── routes/
│   ├── schemas/
│   ├── db/
│   ├── ml/
│   └── main.py
│
├── data/
│   ├── samples/
│   └── ground_truth.csv
│
├── eval/
│   ├── evaluate.py
│   ├── get_counts.py
│   ├── evaluation_results.md
│   └── failure_cases/
│
├── tests/
│   └── test_api.py
│
├── yolov8n.pt
├── requirements.txt
└── README.md
```

## 5. Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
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

Initialize the database:

```bash
python -m app.init_db
```

Start the application:

```bash
python -m uvicorn app.main:app --reload
```

## 6. API Documentation

Open Swagger documentation:

http://127.0.0.1:8000/docs

### Main Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /inspections/ | Upload image |
| GET | /inspections/ | Get inspections |
| GET | /inspections/{id} | Get inspection details |
| GET | /inspections/{id}/image | Retrieve image |
| PUT | /inspections/{id} | Update inspection |
| POST | /inspections/{id}/reanalyze | Re-run detection |
| DELETE | /inspections/{id} | Delete inspection |
| PATCH | /detections/{id} | Correct detection |
| DELETE | /detections/{id} | Delete detection |
| GET | /stats | Get statistics |
| GET | /health | Health check |

## 7. Model Configuration

- Model: YOLOv8n
- Confidence threshold: 0.25 (default)
- NMS IoU threshold: 0.45
- Target classes: Person, Car, Truck, Bus, Motorcycle

Increasing the confidence threshold generally reduces false-positive detections but can also increase missed detections.

YOLO resizes and preprocesses input images before inference and returns detected classes, confidence scores, and bounding boxes.

## 8. Database

SQLite is used for persistent storage.

Two main tables:
- Inspections
- Detections

Each inspection can contain multiple detections.

## 9. Evaluation

The evaluation script compares predicted people counts against independently verified ground-truth counts at confidence thresholds 0.25, 0.50, and 0.70.

Preliminary results (20 images):

| Confidence | MAE | Exact Match Accuracy |
|---|---:|---:|
| 0.25 | 0.00 | 100.00% |
| 0.50 | 5.00 | 5.00% |
| 0.70 | 7.95 | 0.00% |

**Note:** These results are preliminary. Ground-truth counts must be independently verified before these metrics can be considered valid.

Run evaluation:

```bash
python eval/evaluate.py
```

## 10. Automated Testing

Run:

```bash
python -m pytest -v
```

Current test coverage includes:
- Health check
- Statistics
- Inspection listing
- Invalid inspection
- Invalid file upload
- Image upload
- Inspection retrieval by ID

Current result: 7 tests passed.

## 11. Future Improvements

- Improve detection accuracy in crowded scenes.
- Add annotated image output.
- Expand automated test coverage.
- Add authentication and authorization.
- Improve evaluation using a verified dataset.
- Add support for more object classes.

## 12. Author

Developed as an AI/ML practical assessment project.
