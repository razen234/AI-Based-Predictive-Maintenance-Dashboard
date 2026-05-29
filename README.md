# AI-Based Predictive Maintenance Dashboard

An AI-powered Predictive Maintenance System developed using **Python, Machine Learning, and Power BI** to monitor industrial machine health, detect abnormal sensor behavior, and predict possible machine failures before breakdown occurs.

---

# Project Overview

This project focuses on predictive maintenance for industrial machines using sensor data such as:

- Vibration
- Temperature
- Acoustic Signals
- Current
- IMF Features

The system analyzes machine behavior patterns and predicts potential failures using a **Random Forest Classifier**. The prediction results are visualized in an interactive **Power BI Dashboard** for real-time monitoring and predictive alert analysis.

# Dashboard Preview

## Main Dashboard

![Main Dashboard](images/dashboard.png)

Displays:
- KPI cards
- Machine health distribution
- Failure probability gauge
- Predictive alerts overview

---

## Sensor Monitoring Dashboard

![Sensor Monitoring](images/monitoring.png)

Displays:
- Temperature trends
- Vibration monitoring
- Acoustic signal analysis
- Real-time sensor behavior

---

## Predictive Alerts Dashboard

![Predictive Alerts](images/alert.png)

Displays:
- High-risk machines
- Failure probability analysis
- Critical alert notifications
- Predictive maintenance insights
---

# Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Random Forest Classifier
- Power BI
- GitHub

---

# Machine Learning Workflow

## 1. Data Preprocessing
- Removed unnecessary columns
- Encoded machine IDs
- Balanced dataset using upsampling
- Feature engineering for monitoring analysis

---

## 2. Exploratory Data Analysis (EDA)
Performed:
- Statistical analysis
- Correlation analysis
- Heatmap visualization
- Failure distribution analysis

---

## 3. Model Training

Used:

```python
RandomForestClassifier