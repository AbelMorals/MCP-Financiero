<p align="right">
  <strong>🇬🇧 English</strong> | <a href="./README.es.md">🇪🇸 Español</a>
</p>

# 🧠 Financial Co-Pilot (MCP Financiero)

**Financial Co-Pilot** is a full-stack financial analytics web application developed for the **Banorte Challenge (Reto Banorte)**. It enables individuals and SMEs to upload financial records in Excel format (`.xlsx` / `.xls`), automatically analyze income and expenses, run interactive *"What-If"* projections, and receive AI-powered risk assessments and personalized goal plans using **Google Gemini**.

---

## ✨ Key Features

- **Excel Data Ingestion:** Automatic schema detection for **Personal** and **Business (SME)** spreadsheets.
- **Descriptive Analytics & Charts:** KPI summary cards (Total Income, Total Expenses, Net Balance) and interactive category breakdown charts built with **Recharts**.
- **Predictive Expense Modeling:** Next-month expense forecasting using **Scikit-learn** (`LinearRegression` + `OneHotEncoder`).
- **"What-If" Scenario Simulator:** Simulate fixed or percentage adjustments to income and expense categories over 1 to 60 months.
- **AI Financial Co-Pilot (Google Gemini):**
  - Automated executive diagnosis, key risks, qualitative scenarios, and mitigation strategies.
  - Interactive goal-planning chat tailored to the user's actual financial metrics.

---

## 📸 Screenshots

> *Add your screenshots inside `docs/screenshots/` (`dashboard.png` and `simulator.png`) so they render automatically here:*


![Financial Dashboard & AI Analysis](./docs/screenshots/dashboard.png)
![What-If Simulator & Goal Co-Pilot](./docs/screenshots/simulator.png)


---

## 🧰 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, Axios, Recharts, FontAwesome |
| **Backend** | Python, FastAPI, Uvicorn, Pandas, Scikit-learn, OpenPyXL |
| **AI** | Google Gemini API (official `google-genai` SDK) |

---

## 📁 Project Structure

```text
MCP-Financiero/
├── Backend/
│   ├── app/
│   │   ├── main.py          # FastAPI routes, CORS, request validation
│   │   └── processor.py     # Data cleaning, ML prediction, simulator & Gemini AI
│   ├── .env.example         # Backend environment variables template
│   └── requirements.txt
├── Frontend/
│   ├── src/
│   │   ├── Components/      # Login screen
│   │   ├── views/           # MainView, UploadView (dashboard), DetailView (simulator + AI chat)
│   │   └── App.jsx
│   ├── .env.example         # Frontend environment variables template
│   └── package.json
├── README.md                # English documentation
└── README.es.md             # Spanish documentation
```

---

## ⚙️ Local Setup & Installation

### Prerequisites
- **Python 3.10+**
- **Node.js 18+**
- A **Google Gemini API Key** from [Google AI Studio](https://aistudio.google.com/apikey)

### 1. Backend (FastAPI)

```bash
cd Backend

# Create and activate a virtual environment
python -m venv venv
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# macOS / Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

Create a `Backend/.env` file (based on `Backend/.env.example`):

```env
GEMINI_API_KEY="your-gemini-api-key"
GEMINI_MODEL="gemini-3.5-flash-lite"
```

Start the API server:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

- API health check: `http://127.0.0.1:8000/`
- Interactive Swagger docs: `http://127.0.0.1:8000/docs`

### 2. Frontend (React + Vite)

In a new terminal:

```bash
cd Frontend
npm install
```

Create a `Frontend/.env` file (based on `Frontend/.env.example`):

```env
VITE_API_URL=http://127.0.0.1:8000
```

Run the development server:

```bash
npm run dev
```

Open `http://localhost:5173/` in your browser.

---

## 📊 Expected Excel Format

The backend automatically detects the file type based on its column headers:

| File Type | Required Columns | Optional Columns | Notes |
| :--- | :--- | :--- | :--- |
| **Personal Finance** | `id_usuario`, `monto`, `tipo`, `fecha` | `categoria`, `descripcion` | `tipo` must be `ingreso` or `gasto` |
| **Business (SME)** | `empresa_id`, `fecha`, `tipo`, `concepto`, `monto` | `categoria` | `tipo` must be `ingreso` or `gasto` |

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Health check |
| `POST` | `/api/v1/analisis/financiero` | Upload an Excel file (`file`) and receive descriptive, predictive, and AI analysis |
| `POST` | `/api/v1/metas/generar-plan` | Generate a step-by-step AI financial plan for a user goal |
| `POST` | `/api/v1/simulacion/proyectar` | Run a multi-month *"What-If"* balance projection |

---

## 📄 License

This project is licensed under the terms specified in [Backend/LICENSE](./Backend/LICENSE).
