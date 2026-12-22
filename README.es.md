<p align="right">
  <a href="./README.md">🇬🇧 English</a> | <strong>🇪🇸 Español</strong>
</p>

# 🧠 Co-Piloto Financiero (MCP Financiero)

**Co-Piloto Financiero** es una aplicación web full-stack de análisis financiero desarrollada para el **Reto Banorte**. Permite a usuarios personales y PYMEs cargar sus registros financieros en formato Excel (`.xlsx` / `.xls`), analizar automáticamente sus ingresos y gastos, simular escenarios *"What-If"* y obtener recomendaciones y planes de metas generados por IA con **Google Gemini**.

---

## ✨ Características Principales

- **Carga inteligente de Excel:** Detección automática de formato para archivos de **Finanzas Personales** o **Finanzas de Empresa (PYME)**.
- **Análisis descriptivo y gráficas:** Tarjetas de indicadores (Total Ingresos, Total Gastos, Balance Neto) y gráfica interactiva de gastos por categoría con **Recharts**.
- **Modelo predictivo de gastos:** Proyección de gastos del próximo mes usando **Scikit-learn** (`LinearRegression` + `OneHotEncoder`).
- **Simulador de escenarios "What-If":** Permite simular cambios porcentuales o de monto fijo en ingresos y categorías de gasto de 1 a 60 meses.
- **Copiloto Financiero con IA (Google Gemini):**
  - Diagnóstico ejecutivo, riesgos clave, escenarios cualitativos y acciones de mitigación.
  - Chat interactivo para crear planes paso a paso enfocados en metas financieras reales.

---

## 📸 Capturas de Pantalla

> *Guarda tus capturas dentro de `docs/screenshots/` (`dashboard.png` y `simulator.png`) y descomenta las líneas de abajo para mostrarlas aquí:*

![Dashboard Financiero y Análisis IA](./docs/screenshots/dashboard.png)
![Simulador What-If y Copiloto de Metas](./docs/screenshots/simulator.png)

---

## 🧰 Stack Tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Frontend** | React 19, Vite, Axios, Recharts, FontAwesome |
| **Backend** | Python, FastAPI, Uvicorn, Pandas, Scikit-learn, OpenPyXL |
| **IA** | Google Gemini API (SDK oficial `google-genai`) |

---

## 📁 Estructura del Proyecto

```text
MCP-Financiero/
├── Backend/
│   ├── app/
│   │   ├── main.py          # Endpoints FastAPI, CORS y validación
│   │   └── processor.py     # Limpieza de datos, ML, simulador e IA (Gemini)
│   ├── .env.example         # Plantilla de variables de entorno del Backend
│   └── requirements.txt
├── Frontend/
│   ├── src/
│   │   ├── Components/      # Pantalla de inicio de sesión
│   │   ├── views/           # MainView, UploadView (dashboard), DetailView (simulador + chat IA)
│   │   └── App.jsx
│   ├── .env.example         # Plantilla de variables de entorno del Frontend
│   └── package.json
├── README.md                # Documentación en inglés
└── README.es.md             # Documentación en español
```

---

## ⚙️ Instalación y Ejecución Local

### Prerrequisitos
- **Python 3.10+**
- **Node.js 18+**
- Una **API Key de Google Gemini** desde [Google AI Studio](https://aistudio.google.com/apikey)

### 1. Backend (FastAPI)

```bash
cd Backend

# Crear y activar entorno virtual
python -m venv venv
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# macOS / Linux:
source venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt
```

Crea el archivo `Backend/.env` (usando `Backend/.env.example` como base):

```env
GEMINI_API_KEY="tu-api-key-de-gemini"
GEMINI_MODEL="gemini-3.5-flash-lite"
```

Ejecuta el servidor:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

- Verificación de estado: `http://127.0.0.1:8000/`
- Documentación interactiva (Swagger): `http://127.0.0.1:8000/docs`

### 2. Frontend (React + Vite)

En una nueva terminal:

```bash
cd Frontend
npm install
```

Crea el archivo `Frontend/.env` (usando `Frontend/.env.example` como base):

```env
VITE_API_URL=http://127.0.0.1:8000
```

Inicia la aplicación:

```bash
npm run dev
```

Abre `http://localhost:5173/` en tu navegador.

---

## 📊 Formato de Excel Esperado

El backend detecta automáticamente el tipo de archivo según las columnas:

| Tipo de Archivo | Columnas Requeridas | Columnas Opcionales | Notas |
| :--- | :--- | :--- | :--- |
| **Finanzas Personales** | `id_usuario`, `monto`, `tipo`, `fecha` | `categoria`, `descripcion` | `tipo` debe ser `ingreso` o `gasto` |
| **Finanzas de Empresa** | `empresa_id`, `fecha`, `tipo`, `concepto`, `monto` | `categoria` | `tipo` debe ser `ingreso` o `gasto` |

---

## 🔌 Endpoints de la API

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/` | Verificación de estado de la API |
| `POST` | `/api/v1/analisis/financiero` | Recibe un Excel (`file`) y devuelve análisis descriptivo, predictivo y de IA |
| `POST` | `/api/v1/metas/generar-plan` | Genera un plan financiero paso a paso con IA para la meta del usuario |
| `POST` | `/api/v1/simulacion/proyectar` | Ejecuta una simulación *"What-If"* de balance a varios meses |

---

## 📄 Licencia

Este proyecto se distribuye bajo los términos indicados en [Backend/LICENSE](./Backend/LICENSE).
