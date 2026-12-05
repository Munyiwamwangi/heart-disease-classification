# Heart Disease Predictor — Full Stack

A full-stack machine learning web application that predicts the likelihood of heart disease using 13 clinical features. The backend is a Flask API serving a trained **Logistic Regression** model, and the frontend is a Vue 3 + Vite single-page app.

---

## 📁 Project Structure

```
heart-disease-predictor-stack/
├── backend/
│   ├── app.py              # Flask API server
│   ├── model.pkl           # Trained Logistic Regression model
│   ├── requirements.txt    # Python dependencies
│   └── heart-api/          # Conda virtual environment (Python 3.14)
└── frontend/
    ├── index.html          # HTML entry point
    ├── package.json        # Node dependencies & scripts
    ├── vite.config.js      # Vite build config
    └── src/
        ├── main.js         # Vue app bootstrap
        ├── style.css       # Global theme & color variables
        ├── App.vue         # Root component
        └── components/
            └── PredictionComponent.vue  # The main form UI
```

---

## 📄 File-by-File Explanation

### Backend

**`backend/app.py`** — Flask API server
- Loads the trained model from `model.pkl` using `joblib`
- Exposes two endpoints:
  - `POST /predict` — accepts 13 clinical features as JSON, returns `{"prediction": 0|1}`
  - `GET /health` — health check, returns `{"status": "ok", "model": "loaded"}`
- Validates that all 13 required fields are present and numeric
- Runs on port **5001** (5000 is taken by macOS AirPlay Receiver)

**`backend/model.pkl`** — The trained **Logistic Regression** model (scikit-learn)
- Trained on the UCI Heart Disease dataset
- Takes 13 features → outputs binary prediction (0 = no heart disease, 1 = heart disease)

**`backend/requirements.txt`** — Lists Flask, Flask-CORS, joblib, numpy, scikit-learn

**`backend/heart-api/`** — A Conda virtual environment with Python 3.14 and all dependencies pre-installed

### Frontend

**`frontend/index.html`** — HTML entry point; mounts the Vue app into `<div id="app">`

**`frontend/package.json`** — Defines the Vite dev server scripts (`npm run dev`, `npm run build`)

**`frontend/vite.config.js`** — Vite configuration with the Vue plugin

**`frontend/src/main.js`** — Bootstraps Vue: imports global styles and mounts `App.vue`

**`frontend/src/style.css`** — Global theme
- Defines CSS variables for colors (`--text`, `--text-h`, `--bg`, `--accent`, etc.)
- Supports both **light mode** and **dark mode** (via `prefers-color-scheme`)
- Sets base typography and resets

**`frontend/src/App.vue`** — Root component; simply renders `PredictionComponent`

**`frontend/src/components/PredictionComponent.vue`** — The main UI
- A form with 13 input fields (numbers, dropdowns)
- Sends the data to `http://localhost:5001/predict` via `fetch`
- Displays the prediction result (heart disease likely / not)
- Responsive: 3 columns on desktop, 2 on tablet, 1 on mobile

---

## 🧬 The 13 Features — Normal vs Abnormal Values

| # | Feature | Meaning | Healthy / Normal | Abnormal / Risky |
|---|---------|---------|-----------------|-------------------|
| 1 | **age** | Patient's age in years | 30–50 | 55+ (higher risk) |
| 2 | **sex** | 0 = female, 1 = male | — | Males have higher risk |
| 3 | **cp** (chest pain type) | 0 = typical angina, 1 = atypical angina, 2 = non-anginal, 3 = asymptomatic | 0, 1, 2 | **3 (asymptomatic) is the highest risk** |
| 4 | **trestbps** | Resting blood pressure (mm Hg) | 90–120 | 130+ (hypertension) |
| 5 | **chol** | Serum cholesterol (mg/dl) | 150–200 | 240+ (high cholesterol) |
| 6 | **fbs** | Fasting blood sugar > 120 mg/dl (0 = no, 1 = yes) | 0 | **1 (diabetic)** |
| 7 | **restecg** | Resting ECG: 0 = normal, 1 = ST-T abnormality, 2 = LV hypertrophy | 0 | 1 or 2 |
| 8 | **thalach** | Max heart rate achieved | 150–180 | Below 120 (poor fitness) |
| 9 | **exang** | Exercise-induced angina (0 = no, 1 = yes) | 0 | **1 (yes)** |
| 10 | **oldpeak** | ST depression induced by exercise | 0.0–1.0 | 2.0+ (significant) |
| 11 | **slope** | Slope of peak exercise ST segment: 0 = upsloping, 1 = flat, 2 = downsloping | 0 (upsloping) | **2 (downsloping) is worst** |
| 12 | **ca** | Number of major vessels colored by fluoroscopy | 0 | 1–3 (blocked vessels) |
| 13 | **thal** | Thalassemia: 0 = unknown, 1 = fixed defect, 2 = normal, 3 = reversible defect | 2 (normal) | **3 (reversible defect) is worst** |

---

## 🎯 What Results to Expect

### Healthy profile (should predict **0** — no heart disease):
```
age: 40, sex: 0, cp: 0, trestbps: 110, chol: 180, fbs: 0,
restecg: 0, thalach: 170, exang: 0, oldpeak: 0.0, slope: 0, ca: 0, thal: 2
```

### High-risk profile (should predict **1** — heart disease):
```
age: 65, sex: 1, cp: 3, trestbps: 150, chol: 300, fbs: 1,
restecg: 2, thalach: 100, exang: 1, oldpeak: 3.0, slope: 2, ca: 3, thal: 3
```

### How to play around with it:
1. Open **http://localhost:5173** in your browser
2. Start with the healthy profile above → click **"Predict heart disease"** → expect **"No heart disease predicted"**
3. Then change one risky value at a time (e.g., set `cp` to 3, or `ca` to 3, or `oldpeak` to 3.0) → click predict again → see how the prediction flips
4. Try the full high-risk profile → expect **"Heart disease likely"**
5. Use the **"Clear result"** button to reset the output
6. On mobile, the form stacks to a single column; on desktop it's 3 columns

---

## 🚀 How to Run

### Prerequisites
- Python 3.14+ (or use the bundled `heart-api` conda environment)
- Node.js 18+ and npm

### Backend (port 5001)

```bash
cd heart-disease-predictor-stack/backend

# Option A: Use the bundled conda environment
./heart-api/bin/python app.py

# Option B: Use your own environment
pip install -r requirements.txt
python app.py
```

### Frontend (port 5173)

```bash
cd heart-disease-predictor-stack/frontend
npm install
npm run dev
```

Then open **http://localhost:5173** in your browser.

---

## 🔌 API Reference

### `GET /health`
Returns the health status of the backend.

```bash
curl http://localhost:5001/health
```

**Response:**
```json
{
  "status": "ok",
  "model": "loaded"
}
```

### `POST /predict`
Accepts 13 clinical features and returns a binary prediction.

```bash
curl -X POST http://localhost:5001/predict \
  -H "Content-Type: application/json" \
  -d '{"age":40,"sex":0,"cp":0,"trestbps":110,"chol":180,"fbs":0,"restecg":0,"thalach":170,"exang":0,"oldpeak":0.0,"slope":0,"ca":0,"thal":2}'
```

**Response (healthy):**
```json
{
  "prediction": 0
}
```

**Response (high risk):**
```json
{
  "prediction": 1
}
```

**Error responses:**
- `400` — Missing required field(s) or non-numeric values
- `500` — Prediction failed

---

## 🧠 Model

- **Algorithm:** Logistic Regression (scikit-learn)
- **Dataset:** UCI Heart Disease dataset
- **Features:** 13 clinical features
- **Output:** Binary classification (0 = no heart disease, 1 = heart disease)
- **Serialization:** `joblib` pickle file (`model.pkl`)

---

## 🎨 Design Notes

- **Theme-aware:** Supports both light and dark mode via `prefers-color-scheme`
- **Responsive:** 3-column grid on desktop, 2-column on tablet, 1-column on mobile
- **Accessible:** Proper color contrast between text and backgrounds in both themes
- **Spacing:** Generous gaps between form fields (24px row / 28px column) so inputs never touch