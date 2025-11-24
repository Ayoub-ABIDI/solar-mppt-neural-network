#  Solar MPPT Neural Network - Advanced Predictive Modeling


**Advanced Neural Network for Maximum Power Point Tracking Prediction in Solar Energy Systems**

</div>

## 📖 Table of Contents
- [Overview](#-overview)
- [Key Features](#-key-features)
- [Performance Highlights](#-performance-highlights)
- [Quick Start](#-quick-start)
- [Project Structure](#-project-structure)
- [Technical Architecture](#-technical-architecture)
- [Installation](#-installation)
- [Usage](#-usage)
- [Results](#-results)
- [Model Details](#-model-details)
- [Contributing](#-contributing)
- [License](#-license)
- [Citation](#-citation)

##  Overview

This project implements an advanced neural network pipeline for predicting Maximum Power Point Tracking (MPPT) parameters in solar photovoltaic systems. By leveraging real-world solar farm data and sophisticated feature engineering, the model achieves production-ready accuracy for voltage, current, and power prediction at the maximum power point.

The system transforms raw environmental and generation data into precise MPPT parameters, enabling highly efficient solar energy extraction and real-time monitoring capabilities.

##  Key Features

- **🔬 Multi-Head Neural Architecture**: Specialized output heads for voltage, current, and power prediction
- **📊 Advanced Feature Engineering**: Temporal, cyclical, and physical relationship features
- **⚡ Physical Model Integration**: Ensures V×I=P consistency through custom loss functions
- **📈 Comprehensive Evaluation**: Robust metrics and visualization dashboard
- **🚀 Production Ready**: Exceeds industry accuracy standards by 10-100x
- **🔄 Real-time Capable**: Optimized for deployment in monitoring systems

## 🏆 Performance Highlights

| Parameter | MAE | RMSE | R² Score | Error % |
|-----------|-----|------|----------|---------|
| **Voltage** | 0.0111V | 0.0174V | 0.9998 | 0.04% |
| **Current** | 0.0143A | 0.0193A | 1.0000 | 0.18% |
| **Power** | 0.4976W | 0.7178W | 1.0000 | 0.23% |

> **Industry Comparison**: Typical MPPT controllers operate at 2-5% error tolerance. Our model achieves **0.04-0.23% error** - representing a **10-100x improvement** over industry standards.

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- 8GB+ RAM recommended
- GPU support optional but recommended for training

### Installation & Setup

1. **Clone Repository**

git clone https://github.com/Ayoub-ABIDI/solar-mppt-neural-network.git
cd solar-mppt-neural-network
Install Dependencies

bash
pip install -r requirements.txt
Download Dataset

Visit Kaggle Solar Dataset : https://www.kaggle.com/datasets/anikannal/solar-power-generation-data?resource=download    

Download and extract the dataset

Place these files in the dataset/ folder:

Plant_1_Generation_Data.csv

Plant_1_Weather_Sensor_Data.csv

Run Pipeline


jupyter notebook notebooks/solar_mppt_pipeline.ipynb
📁 Project Structure
text
solar-mppt-neural-network/
│

├── 📁 notebooks/

│   └── solar_mppt_pipeline.ipynb      # Main pipeline notebook

│

├── 📁 dataset/

│   └── (dataset files)                # Place CSV files here

│

├── 📁 models/                         # Pre-trained models & scalers

│   ├── advanced_mppt_model.h5

│   ├── best_mppt_model.h5

│   ├── advanced_scaler_X.pkl

│   └── advanced_scaler_y.pkl

│

├── 📁 docs/

│   └── technical_architecture.md      # Detailed technical documentation

│

├── requirements.txt                   # Python dependencies

├── .gitignore                         # Git exclusion rules

└── README.md                          # This file

🏗️ Technical Architecture
Data Pipeline
Data Loading & Merging: Synchronizes generation and weather data

Feature Engineering:

Temporal features (hour, day, month)

Cyclical encoding (sine/cosine transformations)

Physical relationships (temperature differentials, efficiency ratios)

Rolling statistics for temporal patterns

Target Calculation: Physical model-based MPPT parameter estimation

Neural Network Architecture
python
Input (14 features)
    ↓
Feature Extraction Branch

├── Dense(128) → BatchNorm → Dropout(0.3)

├── Dense(256) → BatchNorm → Dropout(0.3)

├── Dense(128) → BatchNorm

    ↓
    
Specialized Output Heads

├── Voltage Head: Dense(64) → Dense(32) → Output(1)

├── Current Head: Dense(64) → Dense(32) → Output(1)

├── Power Head:  Dense(64) → Dense(32) → Output(1)

    ↓
    
Combined Output [Voltage, Current, Power]

Training Strategy

Optimizer: Adam (lr=0.001)


Loss Function: Weighted MSE (Power: 50%, Current: 30%, Voltage: 20%)


Regularization: Batch Normalization + Dropout


Callbacks: Early Stopping, Learning Rate Scheduling, Model Checkpointing


 Installation
Detailed Dependency Installation
bash
# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install core dependencies
pip install tensorflow==2.12.0
pip install pandas==1.5.3 numpy==1.21.6 matplotlib==3.5.3
pip install scikit-learn==1.0.2 seaborn==0.11.2 jupyter==1.0.0

# Or install from requirements
pip install -r requirements.txt

