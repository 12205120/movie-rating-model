# Movie Rating Model API (Prototype)

<p>
  <img src="https://img.shields.io/badge/Python-0B1221?style=flat-square&logo=python&logoColor=22D3EE" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-0B1221?style=flat-square&logo=flask&logoColor=F8FAFC" alt="Flask" />
  <img src="https://img.shields.io/badge/Status-Early%20Prototype-0B1221?style=flat-square&logo=clockify&logoColor=FACC15" alt="Status: Early Prototype" />
</p>

## Project Overview

An **early-stage Flask API scaffold** (`app.py`) outlining health and prediction endpoints for a movie rating prediction service.

> **Status Transparency**: No trained ML model is currently integrated in this repository. The `/predict` endpoint returns a **placeholder JSON response** (`"7.5 stars"`), and `requirements.txt` is currently empty.

## Current Endpoints

| Method | Route | Description | Current Response |
| :---: | :--- | :--- | :--- |
| `GET` | `/` | Service health message | `"Movie Rating Prediction Model API is running!"` |
| `POST` | `/predict` | Placeholder prediction route | `{"status": "success", "prediction": "7.5 stars"}` |

## Project Structure

```text
movie-rating-model/
├── app.py             # Minimal Flask API skeleton
├── requirements.txt   # Currently empty
└── README.md
```

## Installation & Running Locally

```bash
git clone https://github.com/12205120/movie-rating-model.git
cd movie-rating-model
pip install flask
python app.py
```

By default, Flask starts in debug mode at `http://127.0.0.1:5000`.

Test the endpoint:

```bash
curl -X POST http://127.0.0.1:5000/predict
```

## Limitations & Planned Improvements

- **Integrate Real Model**: Train and serialize a regression or recommendation model (e.g., scikit-learn / collaborative filtering) and load it cleanly at startup.
- **Request Validation**: Accept and validate JSON movie metadata inputs (`pydantic` or explicit checks) on `/predict`.
- **Populate Dependencies**: Pin `flask` and ML dependencies inside `requirements.txt`.
- **Production Readiness**: Disable `debug=True`, serve with Gunicorn/Waitress, and add unit tests for endpoints.

## Author

**Shaik Rameez** — [GitHub @12205120](https://github.com/12205120)
