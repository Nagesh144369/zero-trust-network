# AegisZT — Zero Trust Network Security Demo Platform

A full-stack **Zero Trust Network Security** demonstration platform built with **React + Tailwind CSS** (frontend) and **Python FastAPI + SQLite** (backend).

> **Simulation Notice:** All network segments (`Admin`, `Employee`, `Finance`, `Guest`, `Database`), devices, and access requests are strictly simulated in software and stored in SQLite. This application never connects to or modifies real network interfaces, routers, or firewalls.

---

## Key Features

### 1. Dark Cybersecurity Frontend (React + Tailwind CSS + Recharts)
- **Zero Trust Login Gateway**: Credentials, MFA token, simulated location, and endpoint device certificate attestation with live API Gateway connection status pill.
- **Admin Full Control Center**: Real-time user approval/denial queue (`ALLOW` / `DENY`), per-user network segment toggles, complete forensic dossiers with risk indicators, and 1-click Emergency Non-Admin Session Revocation.
- **User Status Dashboard**: Personal trust score (0–100%), 4 live user status KPIs, segment access status matrix, status charts, and auto-refreshing user directory.
- **SOC Command Center & Overview**: KPI telemetry cards, AI Risk Score timeline chart, Risk Distribution donut chart, Microsegmentation enforcement stacked bar chart, and live Security Event feed.
- **Network Topology & Microsegmentation Simulator**: Interactive SVG topology of all 5 simulated segments (`Admin`, `Employee`, `Finance`, `Guest`, `Database`) routed through a central Zero Trust Policy Enforcement Engine with animated packet flows and detailed policy decision reasoning.
- **AI-Assisted Security Risk Assessment**: 6-factor explainable scoring across *User Identity*, *Device Trust*, *Session Validity*, *Login History*, *Access Permissions*, and *Unusual Access Patterns* with synthetic event generation and custom event tuning.
- **User Management (RBAC)**: Provision, edit roles, toggle MFA, suspend/activate identities (auto-revoking active sessions), and test live RBAC 403 enforcement.
- **Device Management**: Register endpoints, toggle compliance flags (Encryption, EDR, OS Patches, Hardware Cert), run live posture checks, or quarantine compromised devices.
- **Access Policies**: Full CRUD for priority-ordered microsegmentation policies that immediately control the simulator.
- **Security Monitoring & Audit Logs**: Filterable SOC event feed, active JWT session & continuous verification monitor, and SHA-256 hash-chained audit logs.

### 2. FastAPI + SQLite Backend
- PBKDF2-HMAC-SHA256 password hashing & JWT Bearer authentication (`PyJWT`)
- Role-Based Access Control (`admin`, `security_analyst`, `finance`, `employee`, `guest`)
- Device verification & posture scoring
- Continuous verification middleware & `/api/sessions/verify` endpoint with automatic session revocation on device quarantine or risk drift
- AI-assisted 6-factor risk engine (`backend/app/risk_engine.py`)
- Simulated 5-segment microsegmentation engine (`backend/app/microsegmentation.py`)
- Automatic SQLite database initialization & realistic sample seeding on startup
- Interactive Swagger UI (`/docs`) and ReDoc (`/redoc`)

---

## Demo Credentials

| Role | Username | Password | Default Device Posture |
|---|---|---|---|
| **Admin** (Full RBAC) | `admin` | `Admin@123` | `ADM-SEC-001` (Trusted) |
| **Security Analyst** | `s.novak` | `Analyst@123` | `SOC-WS-003` (Trusted) |
| **Finance Analyst** | `m.chen` | `Finance@123` | `FIN-WS-019` (Trusted) |
| **Employee** | `j.carter` | `Employee@123` | `ENG-LT-042` (Trusted) |
| **Guest Vendor** | `guest.vendor` | `Guest@123` | `BYOD-MAC-882` (Pending) |
| **Suspended User** *(test block)* | `r.keller` | `Finance@123` | Blocked (Account Suspended) |

---

## Running Locally

### Option A — 1-Click Batch File (Double-Click or CMD)
Simply double-click `run.bat` in File Explorer, or run in Command Prompt / PowerShell:
```cmd
run.bat
```
*(Starts both backend and frontend servers in independent windows and opens `http://127.0.0.1:5173` in your default browser).*

### Option B — PowerShell Script
```powershell
.\start-demo.ps1
```

### Option C — Start Manually in Two Terminals

**1. Backend API (http://127.0.0.1:8000)**
```powershell
cd backend
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

**2. Frontend Dashboard (http://127.0.0.1:5173)**
```powershell
cd frontend
npm run dev
```

Open **http://127.0.0.1:5173** for the dashboard and **http://127.0.0.1:8000/docs** for interactive OpenAPI documentation.

---

## Running Backend API Tests
```powershell
$env:PYTHONPATH="backend"
.\backend\.venv\Scripts\python.exe -m pytest backend\tests\test_api.py -v
```
