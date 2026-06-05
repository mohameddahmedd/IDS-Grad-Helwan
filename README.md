# 🛡️ HOLMES IDS — Hybrid Online Learning Model for Enhanced Security
**Graduation Project — Faculty of Computers and Artificial Intelligence, Capital University (2025)**

---

## 📌 Overview

**HOLMES IDS** is a hybrid Intrusion Detection System that combines both anomaly-based and signature-based detection techniques to identify and prevent known and unknown cyber threats in real-time network traffic.

The system features a **modern React SPA frontend** powered by a **Flask JSON API backend**, real-time live capture with flow-based anomaly detection, TLS/HTTPS traffic analysis, SHAP/LIME model explainability, a continual learning pipeline for model improvement, and an analytics query builder for threat hunting.

---

## 🚀 Features

### Core Detection
- ✅ **Signature-Based Detection** — Custom rule engine matching packet payloads against known attack patterns (SQLi, XSS, XXE, Command Injection, WannaCry, etc.)
- 🤖 **Anomaly-Based Detection** — Machine learning using Stacking Classifier (RF, DT, KNN, LR) + Isolation Forest for unknown attack detection
- 📡 **Real-Time Live Capture** — Scapy `sniff()` with selectable network interface, per-packet signature matching, and flow-based anomaly detection every 10 seconds
- ⏱️ **NTP-Synchronized Timestamps** — Accurate alert timing via NTP time synchronization

### Advanced Features
- 🔐 **TLS/HTTPS Traffic Decryption** — Upload PCAP + SSLKEYLOGFILE for full HTTP decryption; TLS metadata extraction (SNI, JA3 fingerprints) without keylog
- 🧠 **SHAP/LIME Explainability** — Per-alert explanations showing which features drove the anomaly detection, with interactive charts and a feature glossary
- 🔄 **Continual Learning** — Store live capture flow features, admin relabeling, full model retraining with SMOTE balancing, evaluation gate (F1 ≥ 0.95, FPR ≤ 5%), model promotion/rollback
- 🔍 **Analytics Query Builder** — GUI-based query builder supporting multi-table queries (alerts, logs, rules, users, training_data) with conditions, ordering, and detection patterns (brute-force, port scan, DoS spike)

### UI & Management
- ⚛️ **React SPA Frontend** — Modern single-page application built with React 19 + Vite, Bootstrap 5.3 dark theme
- 🔒 **Authentication & RBAC** — Cookie-session + CSRF protection with 4 roles (Admin, Signature Analyst, Anomaly Analyst, Live Operator)
- 👥 **Admin Panel** — User creation, deletion, and role management
- 🔍 **Alert Management** — Sortable tables, selective delete, and reset
- 📊 **Dashboard** — Real-time alert visualization, logs, top source/target IPs
- 📁 **PCAP Upload** — Analyze captured traffic files with signature detection + TLS analysis
- 📂 **CSV Upload** — Batch anomaly prediction on flow feature datasets
- 🏷️ **Retrain Dashboard** — Filter samples by label/source/date, pagination, human relabeling, retraining history

---

## 🛠️ Technology Stack

### Backend (Python)

| Component          | Technology                   | Version  |
|--------------------|------------------------------|----------|
| Web Framework      | Flask                        | 3.1.0    |
| Authentication     | Flask-Login + Werkzeug       | 0.6.3    |
| ML Models          | scikit-learn (StackingClassifier + IsolationForest) | 1.6.1 |
| Explainability     | SHAP, LIME                   | 0.46.0   |
| Class Balancing    | imbalanced-learn (SMOTE)     | 0.12.4   |
| Packet Processing  | Scapy                        | 2.6.1    |
| TLS Decryption     | tshark (Wireshark CLI)       | External |
| Time Sync          | ntplib                       | 0.4.0    |
| Database           | SQLite (WAL mode)            | stdlib   |
| Data Processing    | pandas, numpy                | 2.2.3, 2.1.3 |

### Frontend (JavaScript)

| Component          | Technology                   | Version  |
|--------------------|------------------------------|----------|
| Framework          | React                        | 19.1.0   |
| Build Tool         | Vite                         | 7.3.1    |
| Routing            | React Router DOM             | 7.13.1   |
| CSS Framework      | Bootstrap (Dark Mode)        | 5.3.3    |
| Icons              | Font Awesome                 | 6.5.0    |
| Charts             | Chart.js                     | 4.4.7    |

### Dataset
| Item    | Detail |
|---------|--------|
| Dataset | CIC-IDS-2017 (cleaned, full week) |
| Testing | pytest unit tests |

---

## 📂 Project Structure

```
HOLMES_IDS/
├── DB/                          # SQLite database (IDS.db)
├── Models/                      # Pre-trained ML models
│   ├── Models/                  # Stacking classifier + Isolation Forest
│   ├── Scaler/                  # MinMax scaler
│   ├── Label Encoder/           # Label encoder
│   ├── Features_Order/          # Feature order manifest (20 features)
│   ├── Dt/                      # Training dataset (CIC-IDS-2017)
│   ├── candidate/               # Candidate models (after retraining)
│   └── rollback/                # Rollback models (before promotion)
│
├── frontend/                    # React SPA (Vite)
│   ├── src/
│   │   ├── api/
│   │   │   └── client.js        # API client (fetch wrapper + CSRF)
│   │   ├── components/
│   │   │   ├── AlertsTable.jsx  # Sortable alerts table
│   │   │   ├── FlashMessages.jsx# Flash message system
│   │   │   ├── Footer.jsx       # Page footer
│   │   │   ├── Layout.jsx       # Main layout (Navbar + Footer)
│   │   │   ├── Navbar.jsx       # Navigation bar
│   │   │   └── ProtectedRoute.jsx # Role-based route guard
│   │   ├── context/
│   │   │   └── AuthContext.jsx  # Authentication state (React Context)
│   │   ├── pages/
│   │   │   ├── LoginPage.jsx    # Login form
│   │   │   ├── SignaturePage.jsx# Signature IDS dashboard
│   │   │   ├── AnomalyPage.jsx  # Anomaly IDS dashboard
│   │   │   ├── LiveCapturePage.jsx # Live capture + alert management
│   │   │   ├── PcapUploadPage.jsx  # PCAP upload + TLS analysis
│   │   │   ├── CsvUploadPage.jsx   # CSV upload for anomaly detection
│   │   │   ├── RulesPage.jsx    # Signature rules viewer
│   │   │   ├── AdminPage.jsx    # User management panel
│   │   │   ├── ExplainPage.jsx  # SHAP/LIME explanations
│   │   │   ├── RetrainPage.jsx  # Continual learning dashboard
│   │   │   └── AnalyticsPage.jsx# Analytics query builder
│   │   ├── styles/              # CSS stylesheets
│   │   ├── App.jsx              # Root component + routing
│   │   └── main.jsx             # Entry point
│   ├── package.json
│   └── vite.config.js           # Vite config (API proxy → Flask :8000)
│
├── uploads/                     # Uploaded PCAP/CSV files
├── tests/                       # pytest test suite
│
├── UI.py                        # Flask entry point (loads models, starts server)
├── api_auth.py                  # JSON API — authentication (CSRF, login, logout)
├── api_routes.py                # JSON API — all feature endpoints
├── app_state.py                 # Shared global state (models, rules, config)
├── auth.py                      # Authentication & RBAC (4 roles)
├── analytics.py                 # Analytics query builder engine
│
├── packet.py                    # Scapy packet parsing & normalization
├── flow.py                      # Flow grouping & feature extraction (20 features)
├── rule.py                      # Signature rule class & matching engine
├── match_rule.py                # Standalone rule matcher
├── RuleProcessor.py             # Rule file parser & DB loader
├── signature_IDS.py             # Signature-based detection engine
├── anomaly_IDS.py               # Anomaly-based detection (ML)
├── live_capture.py              # Real-time capture (3 daemon threads)
│
├── explainability.py            # SHAP/LIME alert explanations
├── continual_learning.py        # Model retraining pipeline
├── tls_decrypt.py               # TLS decryption & metadata extraction
├── ntp_time.py                  # NTP time synchronization
│
├── alert.py                     # Alert data model
├── log.py                       # Log data model
├── alert_analyzer.py            # Alert statistics (top IPs)
├── DB.py                        # Database connection & table management
├── evaluate_anomaly.py          # Model evaluation script
│
└── requirements.txt             # Python dependencies
```

---

## 🔧 Installation & Running

### Prerequisites
- **Python 3.10+**
- **Node.js 18+** and **npm** (for the React frontend)
- [Npcap](https://npcap.com/) (Windows) or libpcap (Linux) for live capture
- [Wireshark / tshark](https://www.wireshark.org/) (optional, for TLS decryption)

### 1. Backend Setup

```bash
git clone https://github.com/mohameddahmedd/IDS-Grad-Helwan.git
cd IDS-Grad-Helwan

# Create virtual environment
python -m venv .venv

# Activate (Windows)
.venv\Scripts\activate

# Activate (Linux/Mac)
source .venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt

# Start the backend (port 8000)
python UI.py
```

### 2. Frontend Setup

```bash
cd frontend

# Install Node.js dependencies
npm install

# Start the dev server (port 5174)
npm run dev
```

### 3. Open in Browser

- **Development:** http://localhost:5174 (Vite dev server - proxies API to Flask)
- **Default login:** `admin` / `admin`

> **Note:** Both the backend (`python UI.py`) and frontend (`npm run dev`) must be running simultaneously during development. The Vite dev server automatically proxies `/api/*` requests to Flask on port 8000.

### Production Build (optional)

```bash
cd frontend
npm run build
# Output: frontend/dist/ — serve via Flask or Nginx
```

> On Linux, live capture may require `sudo`. On Windows, run as Administrator if Npcap requires it.

---

## 🔒 Authentication & Roles

| Role                  | Access |
|-----------------------|--------|
| **Admin**             | All pages + User management + Retrain + Analytics |
| **Signature Analyst** | Signature IDS, PCAP upload, Rules, Analytics |
| **Anomaly Analyst**   | Anomaly IDS, CSV upload, Explainability, Analytics |
| **Live Operator**     | Live Capture + Alert management |

Admins can create, delete, and change roles for users from the **Admin Panel**.

---

## 🌐 API Endpoints

### Authentication (`/api/auth`)

| Method | Endpoint            | Auth | Description              |
|--------|---------------------|------|--------------------------|
| GET    | `/api/auth/csrf`    | No   | Get CSRF token           |
| GET    | `/api/auth/me`      | No   | Check current session    |
| POST   | `/api/auth/login`   | No   | Login (JSON body)        |
| POST   | `/api/auth/logout`  | CSRF | Logout                   |

### Features (`/api`)

| Method | Endpoint                       | Roles                          | Description                   |
|--------|--------------------------------|--------------------------------|-------------------------------|
| GET    | `/api/signature/dashboard`     | admin, signature_analyst       | Signature alerts + rules      |
| GET    | `/api/anomaly/dashboard`       | admin, anomaly_analyst         | Anomaly alerts + stats        |
| POST   | `/api/uploads/csv`             | admin, anomaly_analyst         | Upload CSV for anomaly detection |
| POST   | `/api/uploads/pcap`            | admin, signature_analyst       | Upload PCAP for signature detection |
| GET    | `/api/rules`                   | admin, signature_analyst       | List all rules                |
| GET    | `/api/live/status`             | all authenticated              | Live capture status + alerts  |
| POST   | `/api/live/start`              | admin, live_operator           | Start capture                 |
| POST   | `/api/live/stop`               | admin, live_operator           | Stop capture                  |
| POST   | `/api/live/clear`              | admin, live_operator           | Clear all alerts              |
| POST   | `/api/live/delete`             | admin, live_operator           | Delete selected alerts        |
| GET    | `/api/admin/users`             | admin                          | List users + roles            |
| POST   | `/api/admin/users`             | admin                          | Create user                   |
| DELETE | `/api/admin/users/:id`         | admin                          | Delete user                   |
| PUT    | `/api/admin/users/:id/role`    | admin                          | Update user role              |
| GET    | `/api/explain/:alert_id`       | admin, anomaly_analyst         | SHAP + LIME explanation       |
| GET    | `/api/retrain/dashboard`       | admin                          | Training stats + history      |
| POST   | `/api/retrain/start`           | admin                          | Start retraining              |
| POST   | `/api/retrain/label`           | admin                          | Label training sample         |
| POST   | `/api/analytics/query`         | admin, sig/anomaly analyst     | Execute analytics query       |

---

## 🔐 TLS/HTTPS Decryption

HOLMES IDS can analyze encrypted TLS/HTTPS traffic in two ways:

1. **Full Decryption** — Upload a PCAP with the corresponding `SSLKEYLOGFILE` to decrypt and inspect HTTP requests within TLS sessions.
2. **Metadata Extraction** — Without a keylog, the system extracts SNI (Server Name Indication) and JA3 fingerprints from TLS handshakes.

To capture TLS keys, set the `SSLKEYLOGFILE` environment variable before browsing:
```bash
# Windows
set SSLKEYLOGFILE=C:\sslkeys.log

# Linux/Mac
export SSLKEYLOGFILE=~/sslkeys.log
```

---

## 🧠 Explainability (SHAP/LIME)

Each anomaly alert has an **Explain** button that generates:
- **SHAP** waterfall chart showing feature contributions (TreeExplainer / KernelExplainer)
- **LIME** local explanation with feature weights
- **Feature Glossary** explaining what each of the 20 network flow features means

---

## 🔄 Continual Learning

The system supports ongoing model improvement:
1. **Data Collection** — Live capture stores flow features automatically in batches of 50
2. **Admin Relabeling** — Human-verified labels stored separately from model predictions
3. **Filter & Select** — Filter samples by label, source, date range, labeled status
4. **Retraining** — Full model retrain using original CIC-IDS-2017 + human-labeled data, with SMOTE balancing
5. **Evaluation Gate** — Candidate models must pass F1 ≥ 0.95 and FPR ≤ 5% for promotion
6. **Rollback** — Previous model preserved for rollback if needed

---

## 🔍 Analytics Query Builder

The analytics page provides a GUI query builder that supports:
- **Multi-table queries** — alerts, logs, rules, users, training_data
- **Conditions** — Column-based filtering with operators (=, !=, >, <, >=, <=, LIKE, IN)
- **Ordering** — Sort by any column, ASC or DESC
- **Detection patterns** — Brute-force detection, port scan detection, DoS spike detection
- **Parameterized queries** — All queries use parameterized SQL to prevent injection

---

## 🧪 Running Tests

```bash
pip install pytest
python -m pytest tests/ -v
```

Tests cover: packet parsing, rule matching, flow extraction, alerting, and database operations.

---

## 📄 License

This project is for academic use. Feel free to fork and build on it, giving credit where it's due.

---

## Contact

- GitHub: [mohameddahmedd](https://github.com/mohameddahmedd)
