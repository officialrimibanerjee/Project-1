# 🛡️ GigShield — AI-Powered Parametric Insurance for India's Gig Economy

> **Guidewire DEVTrails 2026 — University Hackathon Submission**
> *Seed. Scale. Soar.*

---

## 📌 Table of Contents

- [Problem Statement](#-problem-statement)
- [Our Solution](#-our-solution)
- [Persona & Target Users](#-persona--target-users)
- [Core Features](#-core-features)
- [System Architecture](#-system-architecture)
- [Application Workflow](#-application-workflow)
- [Parametric Trigger Design](#-parametric-trigger-design)
- [Weekly Premium Model](#-weekly-premium-model)
- [AI/ML Integration](#-aiml-integration)
- [Fraud Detection System](#-fraud-detection-system)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Setup & Installation](#-setup--installation)
- [API Integrations](#-api-integrations)
- [Deliverables by Phase](#-deliverables-by-phase)
- [Team](#-team)

---

## 🚨 Problem Statement

India's platform-based delivery partners — working across **Zomato, Swiggy, Amazon, Flipkart, Zepto, Blinkit, Dunzo** — are the backbone of the digital economy. Yet they are completely exposed to income loss from events entirely outside their control:

| Disruption | Impact |
|---|---|
| Heavy Rainfall (> 35mm/hr) | Deliveries halted, zero earnings |
| Extreme Heat (> 44°C) | Outdoor work unsafe, lost hours |
| Severe Air Pollution (AQI > 300) | Platforms suspend outdoor operations |
| Unplanned Curfew / Civil Strike | Unable to access pickup/drop zones |
| Flash Floods / Waterlogging | Zone-wide delivery suspension |

**The result:** Gig workers lose **20–30% of monthly income** with no safety net, no employer protection, and no insurance.

> ⚠️ **Critical Constraint:** This platform covers **INCOME LOSS ONLY**. It explicitly excludes health insurance, life insurance, accident claims, and vehicle repair payouts.

---

## 💡 Our Solution

**GigShield** is an AI-enabled **Parametric Insurance Web Platform** that:

- Automatically **detects disruptions** via real-time data feeds (weather, AQI, civic alerts)
- **Triggers payouts automatically** — no claim filing required from the worker
- Uses **ML-based dynamic pricing** for fair, hyper-local weekly premiums
- Includes **intelligent fraud detection** to prevent system abuse
- Delivers **instant payouts** directly to the worker's UPI/bank account
- Supports **all delivery segments** under one unified platform

```
Disruption Detected → Trigger Verified → Claim Auto-Initiated → Payout in < 2 Hours
```

---

## 👤 Persona & Target Users

### All Delivery Segments Covered

GigShield supports **all platform-based delivery workers** under one roof, each with segment-specific risk profiles and triggers:

| Segment | Platforms | Key Risk Window | Unique Risk Factor |
|---|---|---|---|
| **Food Delivery** | Zomato, Swiggy | Lunch (12–2 PM), Dinner (7–10 PM) | Rain/heat during peak hours wipes out 50%+ earnings |
| **E-commerce Delivery** | Amazon, Flipkart, Meesho | Full day, sale periods | Curfews & floods block warehouse-to-home last mile |
| **Grocery / Q-Commerce** | Zepto, Blinkit, Dunzo | All day, 10-min delivery windows | AQI alerts & extreme heat hit continuous delivery cycles |

### User Personas

#### 🚴 Rajan — Food Delivery Partner (Zomato)
- Age: 24 | Earns: ~₹18,000/month
- Works dinner peak hours (6 PM–10 PM) — one rainstorm = ₹500 lost
- Needs: Simple Hindi UI, instant WhatsApp payout alert

#### 📦 Arjun — E-commerce Delivery Partner (Amazon Flex)
- Age: 30 | Earns: ~₹22,000/month
- Covers 30–40 deliveries/day across city zones
- Needs: Zone-level curfew alerts, daily income protection

#### 🛒 Priya — Grocery/Q-Commerce Partner (Zepto)
- Age: 22 | Earns: ~₹14,000/month
- Completes 80–100 hyper-local deliveries/day
- Needs: AQI + heat trigger coverage, UPI instant payout

#### 🖥️ Admin / Insurance Operations Manager (Secondary User)
- Monitors fraud alerts, loss ratios, zone-level claim analytics
- Needs predictive dashboard for next-week disruption probability

---

## ✨ Core Features

### Must-Have Features

| Feature | Description |
|---|---|
| **Worker Onboarding** | KYC via Aadhaar/PAN + delivery platform ID verification |
| **Segment Selection** | Worker chooses Food / E-commerce / Grocery at signup |
| **Weekly Policy Creation** | ₹29–₹79/week tiered plans, AI-adjusted per zone + segment |
| **Parametric Trigger Engine** | Auto-monitors 5 disruption types in real-time |
| **Zero-Touch Claims** | Disruption detected = claim auto-filed, no worker action needed |
| **Instant Payout** | UPI/bank transfer within 2 hours of trigger confirmation |
| **AI Risk Assessment** | XGBoost model scoring per zone, segment, and season |
| **Fraud Detection** | GPS validation, anomaly scoring, duplicate prevention |
| **Dual Dashboard** | Worker earnings view + Admin analytics + fraud queue |

### Innovation Features

- **Vernacular UI**: Hindi, Tamil, Telugu, Kannada support via i18next
- **WhatsApp Alerts**: Claim triggered → instant WhatsApp notification with payout amount
- **Trust Score System**: Consistent, fraud-free workers earn premium discounts over time
- **Week-Ahead Risk Forecast**: Predictive alert — *"High rain risk next week, your Shield is active"*
- **Segment-Adaptive Triggers**: Different threshold tuning per delivery segment's income pattern

---

## 🏗️ System Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                         GIGSHIELD WEB PLATFORM                       │
├─────────────────┬────────────────────────┬───────────────────────────┤
│   FRONTEND      │   BACKEND (Django)     │    AI / ML LAYER          │
│                 │                        │                           │
│   React.js      │   Django REST          │   Risk Scoring Model      │
│   (Web App)     │   Framework (DRF)      │   (XGBoost via scikit)    │
│                 │                        │                           │
│   Worker UI     │   Auth Module          │   Fraud Detection         │
│   Admin UI      │   Policy Module        │   (Isolation Forest)      │
│                 │   Claims Module        │                           │
│                 │   Payout Module        │   PostgreSQL DB           │
│                 │   Trigger Engine       │   Celery + Redis Queue    │
└─────────────────┴────────────────────────┴───────────────────────────┘
        │                     │                         │
        ▼                     ▼                         ▼
  ┌──────────┐       ┌─────────────────┐      ┌──────────────────────┐
  │  Browser │       │  External APIs  │      │  Payment Gateway     │
  │  (React) │       │  OpenWeatherMap │      │  Razorpay Test Mode  │
  └──────────┘       │  CPCB AQI API  │      │  UPI Simulator       │
                     │  NDMA (Mock)   │      └──────────────────────┘
                     │  Govt Curfew   │
                     │  (Mock Feed)   │
                     └─────────────────┘
```

---

## 🔄 Application Workflow

### 1. Worker Onboarding Flow

```
Worker visits GigShield Web App
             │
             ▼
Enter mobile number → OTP verification
             │
             ▼
Upload Aadhaar / PAN (KYC)
             │
             ▼
Select Delivery Segment: Food / E-commerce / Grocery
             │
             ▼
Enter Platform Partner ID (Zomato/Amazon/Zepto etc.)
             │
             ▼
Select primary delivery zone on map
             │
             ▼
AI Risk Profiling runs in background
(Zone history + Segment risk + Season)
             │
             ▼
Weekly Plan Recommended → Worker selects tier
             │
             ▼
Link UPI / Bank Account → Weekly auto-debit activated
             │
             ▼
✅ Policy Active — Coverage starts next Monday
```

### 2. Weekly Policy Management

```
Every Monday:
  ├── Premium auto-deducted via UPI
  ├── New policy ID generated for the week
  ├── Worker notified via WhatsApp: "Coverage active ₹49/week"
  └── Zone-level risk recalculated for new week

Worker Dashboard shows:
  ├── Current week: Active / Expired
  ├── Earnings protected this week: ₹X
  ├── Claims triggered this month: N events
  └── Trust Score & next renewal date
```

### 3. Zero-Touch Claim Flow (Core Innovation)

```
External Disruption Occurs
(e.g., Heavy Rain in Bangalore — 7 PM)
             │
             ▼
Celery Beat polls OpenWeatherMap every 15 min
             │
             ▼
Threshold Check: rain.1h > 35mm? → YES
             │
             ▼
Identify all workers in affected zone
(stored GPS last-known from app session)
             │
             ▼
For each worker in zone:
  ├── Active policy this week? → Check DB
  ├── Worker was online during event window? → Platform API / mock
  └── Fraud score < 0.3? → Call ML fraud endpoint
             │
             ▼
All checks pass → Claim record auto-created (status: APPROVED)
             │
             ▼
Payout amount calculated using earnings formula
             │
             ▼
Razorpay payout API called (test mode)
             │
             ▼
Worker receives WhatsApp:
"✅ GigShield: ₹350 credited to your UPI
 Reason: Heavy Rain — Bangalore South — 7–9 PM, 6 Mar"
```

---

## ⚡ Parametric Trigger Design

> All triggers use objective, third-party verifiable data. Workers never need to file a claim.

| Trigger | Event | Data Source | Threshold | Segments Affected |
|---|---|---|---|---|
| **T-01** | Heavy Rainfall | OpenWeatherMap API | > 35mm/hr for 30 min | Food, Grocery, E-comm |
| **T-02** | Extreme Heat | OpenWeatherMap API | > 44°C sustained 2 hrs | Food, Grocery |
| **T-03** | Severe Air Pollution | CPCB / WAQI AQI API | AQI > 300 for 3 hrs | All segments |
| **T-04** | Flood / Waterlogging | IMD + NDMA (Mock) | Zone flood alert issued | All segments |
| **T-05** | Curfew / Civil Disruption | Govt alert mock feed | Official curfew declared | All segments |

### Payout Formula

```
Payout = Base Daily Earning × Coverage % × (Disruption Hours ÷ Active Work Hours)

Minimum Floor: ₹100 per event
Maximum Cap:   Capped by weekly plan limit (₹500 / ₹1,000 / ₹2,000)

Example — Food Delivery, Rain Event:
  Rajan earns ₹700/day
  Rain event from 7–9 PM (2 hrs, peak dinner window = 40% of daily earnings)
  Payout = ₹700 × 0.40 × (2/8) = ₹70 → floored to ₹100 minimum
```

---

## 💰 Weekly Premium Model

### Pricing Tiers

| Plan | Weekly Premium | Max Weekly Payout | Triggers Covered |
|---|---|---|---|
| **Basic Shield** | ₹29 / week | ₹500 | Rain + Heat only |
| **Standard Shield** | ₹49 / week | ₹1,000 | All 5 triggers |
| **Premium Shield** | ₹79 / week | ₹2,000 | All 5 + priority payout (<1 hr) |

### AI-Driven Dynamic Premium Formula

```
Final Premium = Base Rate × Zone Risk Score × Claim History Factor × Season Multiplier × Segment Factor

Variables:
  Zone Risk Score      → 0.8 (safe zone) to 1.5 (flood-prone / AQI hotspot)
  Claim History Factor → 0.85 (loyal, clean record) to 1.3 (repeated claims)
  Season Multiplier   → 1.0 (Jan–Mar) | 1.3 (Apr–Jun) | 1.6 (Jul–Sep) | 1.1 (Oct–Dec)
  Segment Factor      → Food: 1.1 | E-commerce: 1.0 | Grocery: 1.2

Example:
  Plan: Standard Shield (₹49 base)
  Zone: Dharavi, Mumbai → Risk: 1.3
  Worker: 6 months, no fraud → History: 0.9
  Month: August → Season: 1.6
  Segment: Food Delivery → 1.1
  Final Premium = ₹49 × 1.3 × 0.9 × 1.6 × 1.1 = ₹100.8/week
```

---

## 🤖 AI/ML Integration

### 1. Risk Scoring Model — XGBoost

**Purpose:** Calculate dynamic weekly premium per worker

**Input Features:**

| Feature | Source |
|---|---|
| Delivery zone (lat/lon cluster) | Worker profile |
| Zone's historical disruption frequency (2 years) | IMD historical data |
| Worker's active hours (peak vs off-peak) | Platform API / declared |
| Platform tenure (months active) | Worker profile |
| Claim history count (last 6 months) | GigShield DB |
| Month of year (seasonal factor) | System date |
| Delivery segment | Worker profile |

**Output:** Risk score 0.0 – 2.0 → fed into premium multiplier

**Training:** Synthetic dataset built from IMD weather records + simulated worker profiles (~50,000 rows)

---

### 2. Fraud Detection — Isolation Forest

**Purpose:** Flag suspicious claims before payout is released

**Anomaly Signals:**

| Signal | How It's Checked |
|---|---|
| GPS at claim time vs disruption zone | Worker's last GPS ping vs event zone boundary |
| Worker platform activity during event | Mock platform API — was worker accepting orders? |
| Claim frequency vs zone baseline | Statistical z-score vs historical zone avg |
| Coordinated mass claims | Cross-worker cluster analysis (same zone + same 15-min window) |
| Device fingerprint | Same device filing claims for multiple worker IDs |

**Decision Logic:**
```
Fraud Score 0.0 – 0.3  → Auto-approve  → Instant payout
Fraud Score 0.3 – 0.6  → Hold 24 hrs  → Admin review queue
Fraud Score 0.6+       → Auto-reject   → Account flagged
```

---

### 3. Week-Ahead Forecast — Facebook Prophet

**Purpose:** Predict next week's disruption probability per zone

- Ingests 7-day weather forecast from OpenWeatherMap
- Outputs per-zone risk probability for each trigger type
- Shown on Admin dashboard: *"Mumbai North — Rain Trigger: 74% probability this week"*
- Shown on Worker app: *"⚠️ High risk week ahead — your Standard Shield is active and ready"*

---

## 🛡️ Fraud Detection System

### Three-Layer Architecture

```
LAYER 1 — Real-Time (fires at every claim trigger)
  ├── GPS boundary check: worker within disrupted zone ± 2km?
  ├── Platform activity check: was worker online during the event?
  ├── Zone event validation: did this disruption actually affect this area?
  └── Duplicate guard: has this worker already been paid for this event ID?

LAYER 2 — Daily Batch (Celery scheduled task, runs at 2 AM)
  ├── Per-worker anomaly scoring (Isolation Forest model)
  ├── Cross-worker cluster fraud detection
  ├── Claim frequency deviation from historical zone baseline
  └── Device fingerprint duplication check

LAYER 3 — Manual Review (Admin Dashboard)
  ├── All Layer 1/2 flags surface in Admin queue
  ├── Admin reviews evidence and approves / permanently rejects
  └── Outcome fed back as labelled data to retrain model monthly
```

### Duplicate Claim Prevention
- Each disruption event gets a unique `event_fingerprint` (zone + trigger + time window)
- Database unique constraint: one claim per `(worker_id, event_fingerprint)`
- Payout service is idempotent — retries will never double-transfer

---

## 🧰 Tech Stack

### Frontend

| Technology | Version | Purpose |
|---|---|---|
| **React.js** | 18.x | Web application framework |
| **Tailwind CSS** | 3.x | UI component styling |
| **React Query (TanStack)** | 5.x | Server state + caching |
| **React Router** | 6.x | Client-side routing |
| **i18next** | latest | Hindi, Tamil, Telugu, Kannada support |
| **Recharts** | latest | Analytics dashboard charts |
| **Axios** | latest | HTTP client for Django REST API |

### Backend

| Technology | Version | Purpose |
|---|---|---|
| **Python** | 3.11+ | Primary backend language |
| **Django** | 4.2 LTS | Core web framework |
| **Django REST Framework** | 3.14+ | REST API layer |
| **Celery** | 5.x | Async task queue (trigger engine, payouts) |
| **Redis** | 7.x | Celery broker + result backend + caching |
| **PostgreSQL** | 15.x | Primary relational database |
| **SimpleJWT** | latest | JWT authentication for React frontend |
| **Gunicorn** | latest | Production WSGI server |

### AI / ML

| Technology | Purpose |
|---|---|
| **scikit-learn + XGBoost** | Risk scoring model for premium calculation |
| **Isolation Forest (scikit-learn)** | Unsupervised fraud anomaly detection |
| **Facebook Prophet** | Week-ahead weather risk forecasting |
| **Pandas + NumPy** | Feature engineering and data preprocessing |
| **joblib** | Model serialization and loading in Django |

### External APIs & Integrations

| Service | Purpose | Mode |
|---|---|---|
| **OpenWeatherMap API** | Rain, heat, wind trigger monitoring | Free tier (live) |
| **WAQI / CPCB AQI API** | Air quality index monitoring | Free (live) |
| **IMD / NDMA** | Flood and disaster alerts | Mock / simulated |
| **Razorpay Test Mode** | Payout processing simulation | Sandbox |
| **WhatsApp Business API** | Worker claim status notifications | Mock |
| **DigiLocker / eKYC** | Aadhaar-based identity verification | Simulated |

### DevOps

| Technology | Purpose |
|---|---|
| **Docker + Docker Compose** | Multi-service containerization |
| **GitHub Actions** | CI/CD — lint, test, deploy pipeline |
| **Render / Railway** | Cloud hosting (free tier for demo) |
| **Nginx** | Reverse proxy (frontend + backend) |

---

## 📁 Project Structure

```
gigshield/
│
├── frontend/                          # React Web App
│   ├── public/
│   └── src/
│       ├── pages/
│       │   ├── Onboarding/            # KYC, registration, segment selection
│       │   ├── Dashboard/             # Worker weekly earnings dashboard
│       │   ├── Policy/                # Weekly plan selection & management
│       │   ├── Claims/                # Claim history + payout status
│       │   └── Admin/                 # Insurer analytics + fraud queue
│       ├── components/                # Reusable UI components
│       ├── hooks/                     # Custom React hooks
│       ├── services/                  # Axios API call functions
│       ├── i18n/                      # Language JSON files (hi, ta, te, kn)
│       └── App.jsx
│
├── backend/                           # Django Backend
│   ├── gigshield/                     # Django project settings
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── celery.py                  # Celery app config
│   │
│   ├── apps/
│   │   ├── accounts/                  # Worker auth, KYC, profiles
│   │   │   ├── models.py              # Worker, DeliverySegment
│   │   │   ├── serializers.py
│   │   │   ├── views.py               # Register, login, KYC endpoints
│   │   │   └── urls.py
│   │   │
│   │   ├── policies/                  # Weekly policy management
│   │   │   ├── models.py              # Policy, PricingTier
│   │   │   ├── serializers.py
│   │   │   ├── views.py               # Create/renew/view policies
│   │   │   └── premium_calculator.py  # Calls ML risk model
│   │   │
│   │   ├── claims/                    # Claim lifecycle
│   │   │   ├── models.py              # Claim, DisruptionEvent
│   │   │   ├── serializers.py
│   │   │   ├── views.py               # Claim history API
│   │   │   └── auto_claimer.py        # Auto-claim logic (called by trigger engine)
│   │   │
│   │   ├── payouts/                   # Payout processing
│   │   │   ├── models.py              # Payout, PayoutStatus
│   │   │   ├── razorpay_service.py    # Razorpay test mode integration
│   │   │   └── tasks.py               # Celery async payout task
│   │   │
│   │   ├── triggers/                  # Parametric trigger engine
│   │   │   ├── models.py              # TriggerEvent, TriggerLog
│   │   │   ├── engine.py              # Core trigger evaluation logic
│   │   │   ├── tasks.py               # Celery Beat scheduled polling tasks
│   │   │   └── api_clients/
│   │   │       ├── weather_client.py  # OpenWeatherMap API wrapper
│   │   │       ├── aqi_client.py      # WAQI AQI API wrapper
│   │   │       └── mock_clients.py    # NDMA + curfew mock feeds
│   │   │
│   │   └── fraud/                     # Fraud detection
│   │       ├── fraud_scorer.py        # Calls Isolation Forest model
│   │       ├── tasks.py               # Celery daily batch fraud job
│   │       └── admin_views.py         # Fraud review queue for Admin
│   │
│   ├── ml_models/                     # Serialized ML model files
│   │   ├── risk_model.pkl             # XGBoost risk scoring model
│   │   ├── fraud_model.pkl            # Isolation Forest model
│   │   └── forecast_model.pkl         # Prophet forecast model
│   │
│   ├── manage.py
│   └── requirements.txt
│
├── ml_training/                       # Offline ML training scripts
│   ├── train_risk_model.py
│   ├── train_fraud_model.py
│   ├── train_forecast_model.py
│   └── data/
│       └── synthetic_worker_dataset.csv
│
├── docs/
│   ├── architecture-diagram.png
│   ├── workflow-diagrams/
│   └── api-spec.yaml
│
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 🚀 Setup & Installation

### Prerequisites
- Python 3.11+
- Node.js 18+
- PostgreSQL 15+
- Redis 7+
- Docker & Docker Compose (recommended)

### Quick Start with Docker

```bash
# 1. Clone the repository
git clone https://github.com/your-team/gigshield.git
cd gigshield

# 2. Set up environment variables
cp .env.example .env
# Fill in your API keys in .env

# 3. Build and start all services
docker-compose up --build

# Access the app:
# Frontend:    http://localhost:3000
# Django API:  http://localhost:8000/api/
# API Docs:    http://localhost:8000/api/schema/swagger-ui/
# Admin Panel: http://localhost:8000/admin/
```

### Manual Setup (Without Docker)

```bash
# ── Backend (Django) ──────────────────────────────────
cd backend

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up PostgreSQL database
createdb gigshield_db

# Run migrations
python manage.py migrate

# Load initial data (tiers, zones)
python manage.py loaddata fixtures/initial_data.json

# Create superuser (Admin)
python manage.py createsuperuser

# Start Django dev server
python manage.py runserver

# ── Celery Worker (separate terminal) ─────────────────
celery -A gigshield worker --loglevel=info

# ── Celery Beat Scheduler (separate terminal) ──────────
celery -A gigshield beat --loglevel=info

# ── Frontend (React) ──────────────────────────────────
cd frontend
npm install
npm start
# App running at http://localhost:3000
```

### Environment Variables

```env
# Django
SECRET_KEY=your_django_secret_key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# Database
DB_NAME=gigshield_db
DB_USER=postgres
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432

# Redis & Celery
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/0

# External APIs
OPENWEATHER_API_KEY=your_openweather_key
WAQI_API_KEY=your_waqi_key

# Razorpay (Test Mode)
RAZORPAY_KEY_ID=rzp_test_xxxx
RAZORPAY_KEY_SECRET=your_test_secret

# WhatsApp (Mock / Meta Cloud API)
WHATSAPP_TOKEN=your_token
WHATSAPP_PHONE_ID=your_phone_id

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:3000
```

---

## 🔌 API Integrations

### Trigger Engine — Celery Beat Schedule

```python
# backend/gigshield/celery.py

CELERY_BEAT_SCHEDULE = {
    "poll-weather-triggers": {
        "task": "apps.triggers.tasks.poll_weather",
        "schedule": crontab(minute="*/15"),   # Every 15 minutes
    },
    "poll-aqi-triggers": {
        "task": "apps.triggers.tasks.poll_aqi",
        "schedule": crontab(minute="*/30"),   # Every 30 minutes
    },
    "daily-fraud-scan": {
        "task": "apps.fraud.tasks.daily_fraud_scan",
        "schedule": crontab(hour=2, minute=0), # Daily at 2 AM
    },
    "weekly-policy-renewal": {
        "task": "apps.policies.tasks.renew_weekly_policies",
        "schedule": crontab(day_of_week="monday", hour=0, minute=0),
    },
}
```

### Key Django REST API Endpoints

```
POST   /api/auth/register/              # Worker registration
POST   /api/auth/login/                 # JWT token obtain
GET    /api/workers/me/                 # Worker profile + risk score

POST   /api/policies/create/            # Create weekly policy
GET    /api/policies/active/            # Get current active policy
GET    /api/policies/history/           # Policy renewal history

GET    /api/claims/                     # Worker's claim history
GET    /api/claims/<id>/                # Individual claim detail

GET    /api/payouts/                    # Payout history + status

GET    /api/admin/dashboard/            # Admin analytics summary
GET    /api/admin/fraud-queue/          # Claims pending fraud review
PATCH  /api/admin/fraud-queue/<id>/     # Approve or reject flagged claim
GET    /api/admin/trigger-log/          # Trigger event log
```

### Razorpay Test Mode Payout

```python
# backend/apps/payouts/razorpay_service.py

import razorpay

client = razorpay.Client(auth=(settings.RAZORPAY_KEY_ID, settings.RAZORPAY_KEY_SECRET))

def initiate_payout(worker, amount_inr, claim):
    payout = client.payout.create({
        "account_number": "2323230074796898",   # Razorpay test VA
        "fund_account_id": worker.razorpay_fund_account_id,
        "amount": int(amount_inr * 100),         # Convert to paise
        "currency": "INR",
        "mode": "UPI",
        "purpose": "payout",
        "narration": f"GigShield | {claim.trigger_type} | {claim.event_date}"
    })
    return payout
```

---

## 📅 Deliverables by Phase

### ✅ Phase 1: Ideation & Foundation (March 4–20)
- [x] README.md with complete solution design (this document)
- [ ] GitHub repository created and link submitted
- [ ] 2-minute strategy + prototype walkthrough video uploaded

### 🔧 Phase 2: Automation & Protection (March 21–April 4)
- [ ] Worker registration, KYC, and segment selection flow (Django + React)
- [ ] Weekly policy creation with dynamic AI premium calculation
- [ ] Claims management UI and Django backend
- [ ] 3–5 parametric triggers wired to OpenWeatherMap + WAQI + mock APIs
- [ ] Zero-touch claim auto-processing via Celery tasks
- [ ] 2-minute demo video

### 🚀 Phase 3: Scale & Optimise (April 5–17)
- [ ] Advanced fraud detection with GPS spoof + Isolation Forest anomaly scoring
- [ ] Razorpay sandbox payout simulation with UPI flow
- [ ] Intelligent dual dashboard — Worker view + Admin insurer analytics
- [ ] Prophet-based week-ahead disruption probability for Admin
- [ ] 5-minute demo video (simulated disruption → auto-claim → payout)
- [ ] Final pitch deck PDF (persona + AI architecture + business model)

---

## 📋 Constraints Compliance Checklist

| Requirement | Status | Implementation |
|---|---|---|
| Income loss only (no health/vehicle) | ✅ Compliant | Trigger engine only fires income-loss events |
| Weekly pricing model | ✅ ₹29 / ₹49 / ₹79 per week | Celery resets + charges every Monday |
| Parametric triggers (no manual claims) | ✅ 5 triggers | Celery Beat polls every 15–30 min |
| AI/ML integration | ✅ 3 models | XGBoost + Isolation Forest + Prophet |
| Fraud detection | ✅ Multi-layer | Real-time + daily batch + admin review |
| Analytics dashboard | ✅ Dual | Worker earnings + Admin insurer view |
| All delivery segments | ✅ Covered | Food, E-commerce, Grocery/Q-Commerce |

---

## 👥 Team

| Name | Role |
|---|---|
| [Member 1] | Full-Stack (React + Django) |
| [Member 2] | ML/AI Engineer (Python, scikit-learn) |
| [Member 3] | Backend + DevOps (Django, PostgreSQL, Celery) |
| [Member 4] | UI/UX + Frontend (React, Tailwind CSS) |

**Institution:** [Your College / University Name]
**GitHub Repository:** [Add your repo link here]
**Phase 1 Demo Video:** [Add video link here]

---

*Built with ❤️ for India's gig workers — because no storm should steal their wages.*
