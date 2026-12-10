# MediNearby — AI-Powered Hyperlocal Medicine Discovery & Delivery Backend (India)

Welcome to **MediNearby**, a complete, production-architected Python + FastAPI backend built for hyperlocal medicine discovery, price comparison, batch-level FEFO inventory management, 3 specialized AI safety agents, and live delivery tracking.

---

## 1. Beginner-Friendly Windows Setup (Zero Coding Experience Needed)

### Step 1: Install Python 3.12+ and VS Code
1. Download and install **Python 3.12+** from [https://www.python.org/downloads/](https://www.python.org/downloads/).
   - **IMPORTANT**: During installation on Windows, check the box **"Add python.exe to PATH"** at the bottom of the installer window.
2. Download and install **Visual Studio Code (VS Code)** from [https://code.visualstudio.com/](https://code.visualstudio.com/).

### Step 2: Open the Project in VS Code
1. Extract `MediNearby_Backend.zip` to your computer (for example, `C:\MediNearby`).
2. Open **VS Code** → Click **File** → **Open Folder...** → Select the extracted `MediNearby` folder.

### Step 3: One-Click Run on Windows (`start.bat`)
You can launch the entire backend in two ways:

#### Option A: Double-click `start.bat` (Easiest)
Simply double-click `start.bat` in the project root folder, or run it in the VS Code terminal:
```bat
.\start.bat
```
`start.bat` automatically:
1. Creates an isolated Python virtual environment (`venv`).
2. Installs all required packages from `requirements.txt`.
3. Copies `.env.example` to `backend/.env`.
4. Initializes the local SQLite database (`medinearby.db`) with 26 tables and pre-seeded Indian pharmacies, medicines, and batches.
5. Starts the FastAPI server at **`http://127.0.0.1:8000`**.

#### Option B: Manual Terminal Commands in VS Code
Open a new terminal in VS Code (**Terminal** → **New Terminal**) and run:
```powershell
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
cd backend
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### Step 4: Open Swagger Interactive API Documentation
Once the server is running, open your web browser and go to:
- **Swagger UI (Interactive API Testing)**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **ReDoc API Reference**: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

---

## 2. Pre-Seeded Demo Accounts (Ready for Instant Testing)

When the server starts for the first time, it automatically seeds sample accounts, 3 verified pharmacies in Rohtak (Haryana), 6 structured medicines, and 36 non-expired inventory batches.

**Password for all demo accounts:** `MediNearby@123`

| Role | Mobile Number | Email | Description |
| :--- | :--- | :--- | :--- |
| **Customer** | `+919876543210` | `customer@medinearby.in` | Aarav Hooda (Rohtak Sector 14 GPS pre-set) |
| **Pharmacy 1** | `+919876543220` | `apollo.rohtak@medinearby.in` | Apollo Pharmacy - Sector 14 Market |
| **Pharmacy 2** | `+919876543221` | `medplus.modeltown@medinearby.in` | MedPlus Health Store - Model Town |
| **Pharmacy 3** | `+919876543222` | `wellness.medical@medinearby.in` | Jan Aushadhi & Wellness Medicos - PGIMS Road |
| **Delivery Rider** | `+919876543230` | `rider.ravi@medinearby.in` | Ravi Kumar Sangwan (Electric Two-Wheeler) |
| **Pharmacist Reviewer** | `+919876543298` | `pharmacist.reviewer@medinearby.in` | Meenakshi Iyer (Registered Pharmacist) |
| **Administrator** | `+919876543299` | `admin@medinearby.in` | Dr. Vikramaditya Sen (Chief Compliance Admin) |

**Local Demo Mobile OTP Code:** `123456`

---

## 3. How to Test the Complete Workflow in Swagger (`/docs`)

1. **Search Medicines (`GET /api/v1/medicines/search`)**:
   - Enter `q=Dolo` or `q=Paracetamol` or `q=Augmentin` and click **Execute**.
2. **Discover Nearby Pharmacies & Compare Prices (`GET /api/v1/pharmacies/discover-medicine`)**:
   - Keep default coordinates (`latitude=28.8955`, `longitude=76.6066`, `radius_km=5`) and enter `medicine_query=Dolo`.
   - Compare real-time distances, non-expired batch quantities, discounts, and estimated delivery minutes across nearby stores.
3. **Login & Authorize (`POST /api/v1/auth/login`)**:
   - Login with `username_or_mobile: "+919876543210"` and `password: "MediNearby@123"`.
   - Copy the `access_token` from the response, click the green **Authorize** button at the top right of Swagger, paste the token, and click **Authorize**.
4. **Place an Order (`POST /api/v1/orders/`)**:
   - Provide `pharmacy_id` and `medicine_id` from step 2. Stock is reserved atomically using FEFO (First-Expiry-First-Out).
5. **AI Agent 1 — Medicine Packaging Verification (`POST /api/v1/ai/medicine-verification`)**:
   - Upload packaging photos or test OCR overrides. Verify how expired batches, wrong brands/strengths, or low-confidence scans automatically block delivery until a licensed pharmacist reviews them.

---

## 4. Running Automated Pytest Suite

From the `backend/` folder (with `venv` activated), run:
```powershell
pytest -v
```
This runs the end-to-end automated tests verifying GPS discovery, expired batch blocking, Schedule H prescription gates, AI medicine verification safety locks, and OTP delivery completion.

---

## 5. Switching from Local SQLite to Production PostgreSQL + PostGIS

By default, `DATABASE_URL="sqlite:///./medinearby.db"` is used so you can run the project immediately on Windows without installing PostgreSQL.
When deploying to production:
1. Run `docker-compose up -d` to launch PostGIS 16, Redis 7, FastAPI, and Celery workers.
2. Or update `backend/.env` with `DATABASE_URL="postgresql+psycopg2://postgres:password@localhost:5432/medinearby"` and run `alembic upgrade head`.
