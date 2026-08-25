# CNC Thermal Error Prediction using CNN-Transformer

A deep learning pipeline for **real-time thermal error prediction and compensation** in CNC machine tools using multivariate sensor time-series data. The model combines **1D CNNs, Transformer Encoders, physics-inspired feature engineering, and SHAP explainability** to model nonlinear thermal drift and improve machining precision.

> Built as the final project for **ME3301 – Thermal Error Compensation in CNC Machine Tools** at IIT Madras.

---

## Project Overview

Thermal expansion in CNC machine tools causes dimensional inaccuracies as machine components heat up during machining. Traditional regression models struggle to capture long-term thermal drift, sensor interactions, and nonlinear hysteresis.

This project develops a **hybrid CNN-Transformer architecture** that predicts tool-tip thermal displacement from sequential temperature sensor readings, enabling accurate real-time compensation.

### Highlights

- Hybrid **CNN + Transformer Encoder** architecture for multivariate time-series prediction.
- **Physics-inspired feature engineering** capturing thermal drift, gradients, rolling statistics, and hysteresis.
- **Dual-objective learning** for displacement and displacement trend prediction.
- **SHAP explainability** for interpreting sensor importance.
- Designed for deployment in **real-time CNC thermal compensation systems**.

---

## Model Architecture

Input Sequence (18 × 11 Features)

        │

Physics-Inspired Feature Engineering

        │

1D CNN Feature Extractor

        │

Positional Encoding

        │

Transformer Encoder (Multi-Head Attention)

        │

CLS Token Representation

        │

Dual Prediction Heads

 ├── Thermal Displacement
 └── Displacement Slope

---

## Physics-Inspired Feature Engineering

Instead of using raw temperature readings alone, the pipeline engineers physically meaningful features that reflect heat transfer and thermal accumulation.

| Feature | Purpose |
|--------|---------|
| Drift Features | Capture long-term heat accumulation within machine components. |
| Difference Features | Estimate temperature gradients causing uneven expansion. |
| Rolling Mean / Std | Smooth transient sensor noise and model gradual heat flow. |
| Lag Features | Encode delayed thermal response and hysteresis behavior. |

Additional preprocessing includes:

- Sliding window encoding (`18` previous timesteps).
- Min-Max normalization.
- Gaussian noise augmentation for sensor uncertainty.

---

## Dataset

Multivariate time-series collected from CNC machine temperature sensors.

### Input Features

- Ambient temperature
- Reference bed temperature
- Coolant wall temperature
- Transformer bed temperature
- Spindle front temperature
- Spindle rear temperature
- Additional thermal sensor channels
- Time index

### Target

- Tool-tip diameter displacement (thermal error)

Dataset characteristics:

- ~6,000 sequential samples.
- 11 sensor features.
- Approximately 30 machining days.

---

## Training Pipeline

- 1D CNN feature extractor.
- Transformer Encoder with positional encoding.
- Multi-head self-attention for temporal dependency learning.
- Dual-head regression objective.
- MAE-based optimization with auxiliary slope prediction.

---

## Results

| Metric | Score |
|--------|--------|
| **R² Score** | **99.37%** |
| **MAE** | **0.6925** |
| **RMSE** | **0.8968** |

The model accurately captures nonlinear thermal behavior while maintaining low prediction error suitable for precision manufacturing.

---

## Explainability (SHAP)

SHAP analysis identifies the most influential sensors affecting thermal displacement.

Key observations:

- **Spindle rear temperature** is the dominant contributor to thermal drift.
- Coolant wall temperature reflects heat removal efficiency.
- Reference bed temperature captures the machine's baseline thermal state.
- Nonlinear spindle-speed interactions justify the Transformer-based architecture.

---

## Repository Structure

```
cnc-thermal-error-prediction/
├── notebooks/
│   └── model.ipynb
├── src/
│   ├── preprocessing.py
│   ├── feature_engineering.py
│   ├── model.py
│   └── evaluation.py
├── results/
├── data/
├── requirements.txt
└── README.md
```

---

## Tech Stack

- **Python**
- **PyTorch**
- **Transformers**
- **1D CNN**
- **SHAP**
- **NumPy / Pandas**
- **Scikit-learn**
- **Matplotlib**

---

## Future Improvements

- Online learning for machine-specific calibration.
- Physics-informed loss functions using thermal expansion equations.
- Real-time deployment through edge inference on CNC controllers.
- Uncertainty estimation for safety-critical manufacturing.

---

## Author

**Chinmayi Krishna**  
B.Tech Mechanical Engineering, IIT Madras
