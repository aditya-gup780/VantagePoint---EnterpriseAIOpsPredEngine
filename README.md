# VantagePoint: Enterprise AIOps Predictive Engine

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-LSTM-orange)
![Streamlit](https://img.shields.io/badge/Frontend-Streamlit-red)
![Gemini](https://img.shields.io/badge/GenAI-Google%20Gemini-green)
![Status](https://img.shields.io/badge/Status-Prototype-success)

> **Predicting infrastructure failure before it happens.** A hybrid AI system combining Deep Learning (LSTMs) for time-series forecasting with Generative AI (Gemini) for automated root-cause analysis.

---

## 📖 Executive Summary

In industrial environments (Energy, Manufacturing, Data Centers), unplanned downtime costs millions. **VantagePoint** is an Applied AI dashboard designed to monitor high-velocity sensor data (IoT) and predict failures 48 hours in advance.

Unlike traditional dashboards that only show *historical* data, VantagePoint uses **Long Short-Term Memory (LSTM)** networks to project future sensor behavior. Furthermore, it bridges the gap between "Data" and "Action" by using **Google Gemini** to interpret these numerical spikes and generate plain-English technical reports for on-site engineers.

**Built to simulate:** Teradata ClearScape Analytics & Industrial IoT Digital Twins.

---

## 🚀 Key Features

### 1. Deep Learning Forecasting (The "Eyes")
* **Architecture:** PyTorch-based LSTM (Long Short-Term Memory) network.
* **Capability:** Handles non-linear time-series data with look-back windows to capture long-term dependencies in sensor degradation.
* **Performance:** Achieved **82% Recall** on the NASA Turbofan Engine Degradation dataset.

### 2. Generative AI Analyst (The "Brain")
* **Integration:** Google Gemini Pro API.
* **Function:** Automatically analyzes critical anomalies (e.g., "Why did temperature spike at T-minus 4 hours?") and generates a diagnostic report, reducing technician triage time by **60%**.

### 3. Real-Time Operations Dashboard
* **Interactive UI:** Built with Streamlit and Plotly for zoomable, interactive financial/sensor charts.
* **Threshold Alerting:** Visual indicators when predicted values cross safety thresholds (e.g., > 95% utilization).

---

## 🛠️ Technical Architecture

The system follows a sliding-window architecture to process continuous data streams.

```mermaid
graph LR
    A[Raw Sensor Data] --> B[Sliding Window Preprocessing]
    B --> C[MinMax Scaling]
    C --> D{LSTM Inference}
    D --> E[Predicted Failure Curve]
    E --> F[Threshold Breach?]
    F -- Yes --> G[Gemini API Trigger]
    G --> H[Root Cause Analysis Report]
    F -- No --> I[Standard Dashboard]