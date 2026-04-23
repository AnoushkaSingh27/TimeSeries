# Time-Series Forecasting Pipeline

**Name:** Anoushka Singh  
**Roll No:** 102303312  
**Subgroup:** 3C23  

This repository contains the implementation of a time-series forecasting pipeline built from scratch for academic evaluation.

### Setup and Parameters
The parameters for the models were algorithmically derived from the roll number `102303312`:
- **Window Size:** 13
- **Prediction Horizon:** 1
- **Hidden Size:** 14
- **Model Assigned:** Custom RNN (Last digit '2' is EVEN)

### Contents
- `102303312_assignment_pipeline.ipynb`: A complete Jupyter Notebook containing:
  - Custom data windowing functions.
  - Multi-Layer Perceptron (MLP) baseline model.
  - Custom RNN model built from scratch.
  - PyTorch's Prebuilt LSTM and Transformer models for comparison.
  - Training loops and evaluation metrics (MSE, RMSE, MAE).
  - Ablation study comparing window sizes (6, 13, and 26).
  - Detailed markdown explanations and inline comments answering the 'WHY' behind design choices.

### Datasets Evaluated
1. **Electricity Production Dataset**: Shows strong cyclical seasonality.
2. **Apple Stock Dataset**: Fetched via `yfinance`, illustrating behavior on non-stationary financial data.
