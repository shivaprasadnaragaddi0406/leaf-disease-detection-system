# 🌿 Leaf Disease Detection System

[![FastAPI](https://img.shields.io/badge/FastAPI-0.116+-009688.svg?style=flat&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-FF4B4B.svg?style=flat&logo=streamlit)](https://streamlit.io/)
[![Python](https://img.shields.io/badge/Python-3.8+-3776ab.svg?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Groq](https://img.shields.io/badge/Groq-Vision%20AI-orange.svg?style=flat)](https://groq.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat)](LICENSE)

An AI-powered plant leaf disease detection system with a **FastAPI REST backend & built-in web UI** (`app.py`), an interactive **Streamlit frontend** (`main.py`), and **Vercel serverless deployment** support (`api/index.py`, `vercel.json`).

Powered by **Groq Vision AI** (`qwen/qwen3.8-27b`), it performs plant/leaf validation, disease classification, severity scoring, confidence estimation, symptom and cause breakdown, and treatment recommendations.

---

## 🎯 Key Features

- **🔍 Vision-AI Disease Detection**: Analyzes leaf images to detect fungal, bacterial, viral, pest, and nutrient-related issues.
- **🛡️ Plant & Leaf Validation**: Rejects non-plant/invalid images and prompts for a valid plant leaf image.
- **📊 Severity & Confidence Scoring**: Categorizes severity (`mild`, `moderate`, `severe`) alongside a confidence percentage (0–100%).
- **📋 Symptoms, Causes & Treatment**: Returns structured lists of observed symptoms, possible causes, and recommended actions.
- **⚡ Dual Web Interfaces**:
  - **FastAPI Backend + Embedded HTML UI** (`app.py`) with interactive Swagger/ReDoc documentation.
  - **Streamlit App** (`main.py`) with real-time image preview and automatic direct-detector fallback if the FastAPI backend is offline.
- **☁️ Ready for Cloud Deployment**: Includes `vercel.json` and `api/index.py` for serverless FastAPI deployment on Vercel.

---

## 🏗️ Repository Structure

```text
leaf-disease-detection-system/
├── .streamlit/
│   └── config.toml           # Streamlit theme, server, and browser settings
├── Leaf Disease/
│   ├── config.py             # AppConfig dataclass and .env loader
│   └── main.py               # Core LeafDiseaseDetector engine & Groq client
├── Media/
│   ├── brown-spot-4 (1).jpg  # Sample leaf image for testing
│   └── video.gif             # Demo media asset
├── api/
│   └── index.py              # Vercel serverless entrypoint exporting FastAPI app
├── .env.example              # Environment variables template
├── .gitignore                # Git ignore rules
├── LICENSE                   # MIT License
├── README.md                 # Project documentation
├── app.py                    # FastAPI REST service and built-in HTML UI
├── main.py                   # Streamlit interactive web application
├── requirements.txt          # Python dependencies
├── run.bat                   # Windows batch launcher (FastAPI + Streamlit)
├── run.ps1                   # Windows PowerShell launcher
├── test_api.py               # API endpoint test script
├── utils.py                  # Base64 image conversion and detector helper utilities
└── vercel.json               # Vercel routing and build configuration
```

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.8+** (Python 3.10+ recommended)
- **Groq API Key** from [Groq Console](https://console.groq.com/)

### 1. Clone the Repository

```bash
git clone https://github.com/shivaprasadnaragaddi0406/leaf-disease-detection-system.git
cd leaf-disease-detection-system
```

### 2. Create and Activate a Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Copy `.env.example` to `.env` and add your Groq API key:

```bash
cp .env.example .env
```

```env
GROQ_API_KEY=your_groq_api_key_here

# Optional overrides
MODEL_NAME=qwen/qwen3.8-27b
MODEL_TEMPERATURE=0.3
MAX_COMPLETION_TOKENS=1024
LOG_LEVEL=INFO
LOG_FILE=disease_detection.log

# Optional: custom backend URL for Streamlit frontend (defaults to http://localhost:8000)
# LEAF_DISEASE_API_URL=http://localhost:8000
```

---

## 💻 Running the Application

### Option A: Windows Batch Launcher

Double-click `run.bat` or run it from a terminal to launch both FastAPI (`http://localhost:8000`) and Streamlit (`http://localhost:8501`).

### Option B: Run Services Manually

**1. Start the FastAPI Backend (and built-in HTML UI):**
```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```
- Web UI: [http://localhost:8000](http://localhost:8000)
- Swagger UI: [http://localhost:8000/docs](http://localhost:8000/docs)
- ReDoc: [http://localhost:8000/redoc](http://localhost:8000/redoc)

**2. Start the Streamlit Frontend:**
```bash
streamlit run main.py --server.port 8501
```
- Streamlit UI: [http://localhost:8501](http://localhost:8501)

*(If the FastAPI backend is not running, the Streamlit app falls back to running `LeafDiseaseDetector` directly in-process.)*

---

## 📡 API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves the interactive HTML UI (or JSON API info when `Accept: application/json` is sent). |
| `GET` | `/api/info` | Returns API status, version, and endpoint metadata as JSON. |
| `POST` | `/disease-detection-file` | Accepts an uploaded image (`multipart/form-data` field `file`) and returns diagnosis JSON. |
| `POST` | `/api/disease-detection-file` | Alias of `/disease-detection-file` for Vercel `/api` routing. |

**Sample JSON Response:**
```json
{
  "disease_detected": true,
  "disease_name": "Rice Blast",
  "disease_type": "fungal",
  "severity": "moderate",
  "confidence": 92.0,
  "symptoms": [
    "Distinct spindle-shaped or diamond-shaped lesions",
    "Lesions with grey or tan centers with dark margins"
  ],
  "possible_causes": [
    "Infection by the fungus Magnaporthe oryzae",
    "High humidity and excessive nitrogen application"
  ],
  "treatment": [
    "Apply recommended fungicides (e.g., Tricyclazole, Azoxystrobin)",
    "Improve field drainage and reduce excessive nitrogen fertilizer",
    "Remove and dispose of infected plant debris"
  ],
  "analysis_timestamp": "2026-10-28T16:06:09.383956+05:30"
}
```

---

## 🧪 Testing

With the FastAPI server running on `http://localhost:8000`, run:

```bash
python test_api.py
```

---

## ☁️ Vercel Deployment

This repository includes `vercel.json` and `api/index.py` configured for `@vercel/python`. Set `GROQ_API_KEY` in your Vercel project's Environment Variables before deploying.

---

## 🔗 Repository

- GitHub: [shivaprasadnaragaddi0406/leaf-disease-detection-system](https://github.com/shivaprasadnaragaddi0406/leaf-disease-detection-system)

## 📄 License

This project is licensed under the [MIT License](LICENSE).
