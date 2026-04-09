# 🏟 Stade de France — FNB Overstaffing Analysis

## 📌 Project Overview

Analysis of **staff lateness and absenteeism** at Stade de France events.  
Focus: **Food & Beverage (FNB)** department — bar, catering, and selling point staff.

> **Main Question:** What are the main factors behind unattendance and lateness among event staff?

For each event, we plan more staff than needed because many workers don't show up.  
This leads to **overstaffing** most of the time.  
The goal is to understand **why** — so we can reduce over-planning and improve service quality.

---

## 🎯 Objectives

- Identify **who** is late, **when**, and **where**
- Understand if this is a **recruitment** problem or an **operational** one
- Analyze schedules to find factors behind lateness and absenteeism
- Enable **predictions** to reduce overstaffing
- Use insights to **improve service quality** for customers

---

## 🔄 Pipeline: Raw Data → Dashboard

### Local (on machine — GDPR compliant)

```
all_event_files.xlsx ──→ EVENT_PIPE.ipynb    → Extract event data
all_hire_files.xlsx  ──→ HIRE_PIPE.ipynb     → Extract recruitment data
                         RGPD_PIPE.ipynb     → Merge + Anonymize (GDPR)
                              ↓
                         dataset.csv (clean, no personal data)
```

### Online (Google Colab)

```
dataset.csv
    ↓
STADEFRANCE_DATA-PROCESSING   → Data cleaning & feature engineering
    ↓
STADEFRANCE_DATA-ANALYSE      → Exploratory analysis & visualization
    ↓
Looker Studio Dashboard       → Final interactive reporting
```

---

## 👥 Job Roles

| Role | Description |
|------|-------------|
| **STAFF** | Seller inside a selling point |
| **RUNNER** | Seller working outside the selling point |
| **MAKER** | Sandwich maker |
| **MANAGER** | Responsible for a selling point team |
| **LEAD** | Responsible for managers in an area |

### Team Types

| Team | Description |
|------|-------------|
| **BASIC** | Working on a selling point |
| **VA** | Selling beer in an area with a bag |
| **VP** | Selling on seat |
| **LOG** | Logistician — supplies goods for other teams |
| **LAB** | Prepare sandwiches and raw food before events (cold chamber) |
| **ANX** | Small team for VIP service + hygiene testing |

---

## 🏪 Selling Points

| Type | Description |
|------|-------------|
| **SNACK** | Basic selling point inside the stadium |
| **CONTAINERS** | Outside stadium only, hot preparation |
| **BAR** | Outside stadium, drinks only, no sandwich preparation |
| **BOX** | Bar on Stage 2, VIP area |
| **PIT** | Open during concerts, on the pitch |
| **KIOSKS** | Inside stadium, no sandwich preparation |

The stadium has **6 stages** (zones).

---

## ⏱ Arrival Process

Each worker goes through **5 checkpoints**:

```
1. First Scan     → Outside stadium (arrival time recorded)
2. Accreditation  → Badge to enter the stadium
3. Locker Room    → Assigned working location
4. Start Work     → Begin shift at selling point
5. End Work       → Shift finished
```

This process allows us to track the **full working flow** of each person  
and identify **where delays happen**.

---

## 🔍 Key Insights

| # | Topic | Finding |
|---|-------|---------|
| 1 | **Gender** | No significant impact on lateness |
| 2 | **Geography** | No strong correlation between distance and delays |
| 3 | **Age & Role** | Younger staff and managers are more punctual |
| 4 | **Internal Process** | Avg 53 min between arrival and shift start — bottleneck! |
| 5 | **Retention** | Workers with most missions = least punctual (motivation drops) |

---

## 💡 Recommendations

1. **Fix the internal flow** — Redesign check-in, accreditation, locker room process → reduce delay by 50%
2. **Build a loyalty program** — Reward punctual workers with scheduling priority
3. **Monitor in real-time** — Deploy a punctuality dashboard per worker and per event

---

## 📊 Dashboard

🔗 [View Looker Studio Dashboard](#) *(replace with your actual link)*

---

## 🛠 Tools

- **Python** — Pandas, Seaborn, Matplotlib, Datetime
- **Google Colab** — Cloud notebooks for team collaboration
- **Google Drive** — Shared storage and version control
- **Looker Studio** — Interactive dashboard and final reporting

---

## 🔒 GDPR Compliance

- All personal data (names, phones, emails, addresses) **removed locally**
- Each person replaced with an **anonymous ID** (`pax_id`)
- No personal data uploaded to the cloud
- Processing done in **local Python notebooks only**

---

## 📁 Project Structure

```
Stadefrance-fnb-overstaffing-analysis/
│
├── README.md
├── .gitignore
│
├── notebooks/
│   ├── EVENT_PIPE.ipynb              # Extract event data
│   ├── HIRE_PIPE.ipynb               # Extract recruitment data
│   ├── RGPD_PIPE.ipynb               # Merge + Anonymize
│   ├── STADEFRANCE_DATA-PROCESSING.ipynb  # Cleaning & features
│   └── STADEFRANCE_DATA-ANALYSE.ipynb     # Analysis & visualization
│
├── data/
│   └── clean_dataset.csv             # Anonymized dataset only
│
├── images/
│   └── dashboard_screenshot.png      # Dashboard preview
│
└── presentation/
    └── PROJECT_DEFENCE.pdf           # Final presentation
```

---

## 👥 Team

- **Elif Sertcelik**
- **Ronan Potier**
- **Anıl Eser**

**Training:** Data Analyst | Liora | February 2026

---

## 📈 Dataset Overview

- **35,000+** raw shifts analyzed
- **28,652** shifts after cleaning
- **5,319** unique workers
- **12** job types
