# Agentic AI for Smart Facility Operations and Optimization

An end-to-end industrial analytics, predictive maintenance, and operational management system designed to reduce unplanned downtime, track real-time equipment telemetry, and automate maintenance workflows.

---

## Overview

The ** Agentic AI for Smart Facility Operations and Optimization** connects raw Industrial IoT (IIoT) telemetry with shop-floor execution. It combines Exploratory Data Analysis (EDA), real-time sensor monitoring, automated failure detection, local Generative AI diagnostics via Ollama, and full lifecycle work-order management.
It is a Multi-agent System with 5 agents performing specific task

### Key Capabilities
* **Predictive Maintenance:** Real-time multi-variable anomaly detection ($TWF, HDF, PWF, OSF, RNF$).
* **Automated Ticketing:** Autonomous creation of prioritized work orders in SQLite upon failure detection.
* **Offline AI Diagnostics:** Local LLM integration (Llama 3.2 via Ollama) generating structured mechanical engineering reports.
* **Preventive Maintenance (PM):** Calendar-based scheduling, checklist tracking, and wear-based dynamic frequency recommendations.
* **Compliance & Reporting:** One-click dynamic PDF generation for official maintenance telemetry sheets using ReportLab.

---

## Tech Stack

* **Frontend & Dashboard:** Python, Streamlit (Custom Cyber Dark UI Theme, Horizontal Navigation)
* **Data Processing & Analytics:** Pandas, NumPy, Scikit-Learn
* **Visualization:** Plotly Express (Interactive Gauges, Box Plots, Donut Charts, Scatter Plots), Matplotlib, Seaborn
* **Database & Persistence:** SQLite3 (`facilityops.db`)
* **Local Generative AI:** Ollama API (`llama3.2`)
* **PDF Report Generation:** ReportLab

---

## Platform Modules

1. **System Authentication:** Secure session-based login with role-based profiles (Shop Floor Lead, Maintenance Engineer, Facility Ops Admin).
2. **Executive Dashboard:** High-level operational overview metrics, dataset structure statistics, failure mode donut charts, and tool wear distributions.
3. **Module 1: Exploratory Data Analysis (EDA):** Missing value profiling, descriptive statistics, feature histograms, correlation matrices, and parameter relationship analysis.
4. **Machine Explorer:** Asset-level telemetry deep dive featuring 5 real-time indicator arc gauges, pass/fail failure mode badges, and automated SQLite work order logging.
5. **AI Maintenance Assistant:** On-demand natural language diagnostics powered by a local Llama 3.2 instance via Ollama.
6. **Work Order Console:** Full CRUD management for maintenance records, active repair tracking, and one-click PDF telemetry sheet exports.
7. **Module 7: Preventive Maintenance:** Recurring service scheduling (Daily to Annual), interactive step-by-step checklists, and AI-driven frequency scaling for high-wear assets ($Tool\ Wear > 180\ \text{min}$).

---

## Project Structure

```text
├── app.py                     # Main Streamlit application script
├── data/
│   └── ai4i2020.csv           # Predictive maintenance dataset
├── facilityops.db             # Local SQLite database (auto-generated)
├── requirements.txt           # Python dependencies
└── README.md                  # Project documentation
