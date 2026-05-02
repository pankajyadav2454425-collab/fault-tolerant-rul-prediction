# 🔧 Fault-Tolerant Tool Wear Monitoring & RUL Prediction
### A Masked Learning Approach for Robust Drill-Bit Health Estimation

> **Master's Thesis Project** | Department of Industrial and Systems Engineering  
> Indian Institute of Technology Kharagpur | 2026  
> **Author:** Pankaj Yadav (25IM60R15) | **Supervisor:** Prof. Akhilesh Kumar

---

## 📌 Overview

This project presents a **Deep MLP with Masked Training** framework for predicting the **Remaining Useful Life (RUL)** of CNC drill bits — even when sensors malfunction mid-operation. It extends and outperforms the Kumar et al. (2019) HMM benchmark on the same IIT Kharagpur drilling dataset.

### Key Results at a Glance

| Model | Overall RMSE | EOL RMSE (last 5 holes) | Fault Tolerant? |
|-------|-------------|--------------------------|-----------------|
| Kumar 2019 (Linear) | ~2.99 holes | 0.740 holes | ❌ No |
| Kumar 2019 (Quadratic) | ~2.99 holes | 0.818 holes | ❌ No |
| Baseline GBM (ours) | 1.931 holes | 0.875 holes | ❌ No |
| **Proposed MLP (ours)** | **1.741 holes** | **0.692 holes** | **✅ Yes** |

**Our model beats the published benchmark by 6.5% on EOL RMSE** — the metric that matters most for replacement decisions.

---

## 🧠 Core Innovation: Masked Training

Traditional models assume sensors always work perfectly — an unrealistic assumption in real factories. Our model is trained with **intentional sensor corruption** (block masking), teaching it to maintain accuracy even when:

- Thrust sensor fails (middle 20–60% of readings corrupted)
- Torque sensor fails
- Both sensors partially or heavily corrupted (up to 60%)

Think of it like training someone to drive while occasionally covering one eye — after enough practice, they learn to compensate.

```
Five fault scenarios used during training:
  ┌─────────────────────────────────────────────────┐
  │ 1. Thrust Missing     → 25% of training batches │
  │ 2. Torque Missing     → 25% of training batches │
  │ 3. Both Partial (10–30%) → 20% of batches       │
  │ 4. Both Heavy (40–70%)   → 10% of batches       │
  │ 5. No Fault (clean)   → 20% of training batches │
  └─────────────────────────────────────────────────┘
```

---

## 📊 Dataset

- **Source:** Real drilling experiments, IIT Kharagpur (HAAS VF-1 CNC machining centre)
- **14 drill bits** run to complete failure in stainless steel
- **333 original holes** + **3,996 augmented variants** = **4,329 total training examples**
- **Sensors:** Thrust Force (N) + Torque (Nm) at 250 Hz
- **RUL range:** 0 to 44 holes remaining
- **Health States:** 3 (Excellent, Good, Poor) — identified by K-Means clustering

### Data Augmentation Strategy (12 variants per hole)
| Type | Variants | Simulates |
|------|----------|-----------|
| Noise | n1–n6 | Sensor noise (static) |
| Warped | w1–w4 | Variable drilling speed |
| Windowed | win1, win2 | Incomplete recordings |

---

## 🏗️ Methodology

```
Raw Sensor Signals (Thrust + Torque, 128 timesteps)
         │
         ▼
  [Fault Detection / Mask Flags]
         │
         ▼
  Feature Extraction (65 features)
  ┌──────────────────────────────────────┐
  │ Statistics    (20) — mean, max, min  │
  │ Dynamics      (8)  — rate of change  │
  │ Segments      (16) — quarter-wise    │
  │ Shape         (16) — trend, energy   │
  │ Cross-sensor  (5)  — thrust-torque   │
  └──────────────────────────────────────┘
         │
         ▼
  Deep MLP (67 inputs → 256 → 128 → 64 → 1)
         │
         ▼
  Output: RUL (holes) + Health State
```

### Model Architecture
```
Input Layer  : 67 nodes (65 features + 2 mask flags)
Hidden Layer 1: 256 neurons (ReLU)
Hidden Layer 2: 128 neurons (ReLU)
Hidden Layer 3: 64 neurons  (ReLU)
Output Layer : 1 node (Linear) → RUL prediction
```

**Training:** Adam optimizer, early stopping, Leave-One-Bit-Out cross-validation (12 folds)

---

## 📈 Results

### Fault Tolerance Performance (Bit #12 test case)

| Fault Condition | Baseline RMSE | Proposed RMSE | % Better | Proposed R² |
|----------------|--------------|--------------|---------|-------------|
| No Fault | 3.204 | 2.682 | +16.3% | 0.804 |
| Thrust Missing | 3.320 | 2.664 | +19.8% | 0.806 |
| Torque Missing | 2.136 | 3.662 | -71.5%* | 0.634 |
| Both Partial (30%) | 4.190 | 3.409 | +18.6% | 0.683 |
| Both Heavy (60%) | 4.180 | 3.962 | +5.2% | 0.572 |

*Torque-missing case reflects a specific bit-level challenge; average improvement across all fault types is positive.

### Health State Classification

| Health State | Proposed Accuracy |
|---|---|
| Excellent (HS-0) | 89% |
| Good (HS-1) | 80% |
| **Poor (HS-2)** | **95%** ← critical for safety |
| Overall | 87% |

---

## 📁 Repository Structure

```
.
├── data/
│   ├── raw/                    # Original .mat files (dbhole.mat etc.)
│   ├── processed/              # Extracted features, augmented data
│   └── README_data.md          # Data format description
│
├── src/
│   ├── preprocessing/
│   │   ├── load_data.py        # Load .mat drilling data
│   │   ├── feature_extraction.py  # Extract 65 features per hole
│   │   ├── health_states.py    # K-Means health state labelling
│   │   └── augmentation.py     # Data augmentation (noise/warp/window)
│   │
│   ├── models/
│   │   ├── deep_mlp.py         # Proposed Deep MLP model
│   │   ├── baseline_gbm.py     # Baseline Gradient Boosting Machine
│   │   └── hmm_baseline.py     # Kumar 2019 HMM baseline (reference)
│   │
│   ├── training/
│   │   ├── masked_training.py  # Core masked training logic
│   │   ├── cross_validation.py # Leave-One-Bit-Out CV
│   │   └── train.py            # Main training script
│   │
│   ├── evaluation/
│   │   ├── metrics.py          # RMSE, R², MAE computation
│   │   ├── fault_testing.py    # Fault scenario injection & evaluation
│   │   └── evaluate.py         # Main evaluation script
│   │
│   └── visualization/
│       ├── plot_dataset.py     # Dataset & health state plots
│       ├── plot_results.py     # Model comparison plots
│       ├── plot_fault.py       # Fault tolerance analysis plots
│       └── plot_training.py    # Training convergence plots
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_fault_tolerance_analysis.ipynb
│   └── 05_results_visualization.ipynb
│
├── outputs/
│   ├── models/                 # Saved model weights
│   ├── plots/                  # Generated figures (plot1–plot5)
│   └── results/                # CSV results tables
│
├── reports/
│   ├── Pank_Final_MTP.pdf      # Final thesis report
│   ├── HMM_RUL_Report_v3.pdf  # HMM baseline implementation report
│   └── presentation/           # Slides (PPTX)
│
├── references/
│   └── Kumar2019_HMM_RUL.pdf  # Benchmark paper
│
├── requirements.txt
├── environment.yml
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

```bash
Python >= 3.8
CUDA (optional, for GPU training)
```

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/fault-tolerant-rul-prediction.git
cd fault-tolerant-rul-prediction

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Quick Start

```bash
# Step 1: Process raw data and extract features
python src/preprocessing/load_data.py --data_path data/raw/dbhole.mat

# Step 2: Label health states
python src/preprocessing/health_states.py

# Step 3: Train the proposed model
python src/training/train.py --model deep_mlp --masked True --epochs 80

# Step 4: Evaluate under all fault conditions
python src/evaluation/evaluate.py --model_path outputs/models/best_model.pt

# Step 5: Generate plots
python src/visualization/plot_results.py
```

### Run Full Pipeline

```bash
python run_pipeline.py --config configs/default.yaml
```

---

## 📦 Dependencies

See `requirements.txt` for full list. Core dependencies:

```
numpy, pandas, scipy          # Data processing
scikit-learn                  # GBM baseline, K-Means, metrics  
torch                         # Deep MLP training
matplotlib, seaborn           # Visualization
hmmlearn                      # HMM baseline (Kumar 2019)
```

---

## 🔬 Reproducibility

All experiments use **Leave-One-Bit-Out cross-validation** (12 folds, same protocol as Kumar et al. 2019) for fair comparison.

To exactly reproduce reported results:
```bash
python src/training/cross_validation.py --seed 42 --model deep_mlp_masked
```

---

## 📊 Plots

| Plot | Description |
|------|-------------|
| `plot1_dataset.png` | Dataset overview, health states, RUL progression |
| `plot2_comparison.png` | Baseline GBM vs Proposed MLP — per-bit RMSE |
| `plot3_fault_tolerance.png` | RMSE and R² under all fault scenarios |
| `plot4_training_hs.png` | Training convergence, health state transitions |
| `plot5_masking.png` | Masked sensor signal analysis |

---

## 📖 Citation

If you use this work, please cite:

```bibtex
@mastersthesis{yadav2026masked,
  title     = {A Masked Learning Approach for Fault-Tolerant Tool Wear Monitoring and RUL Prediction},
  author    = {Yadav, Pankaj},
  school    = {Indian Institute of Technology Kharagpur},
  year      = {2026},
  department= {Industrial and Systems Engineering}
}
```

Also cite the benchmark paper this work extends:

```bibtex
@article{kumar2019hmm,
  title   = {An HMM and polynomial regression based approach for remaining useful life and health state estimation of cutting tools},
  author  = {Kumar, Akhilesh and Chinnam, Ratna Babu and Tseng, Finn},
  journal = {Computers \& Industrial Engineering},
  volume  = {128},
  pages   = {1008--1014},
  year    = {2019}
}
```

---

## 🔭 Future Work

- **End-to-end sequence model:** BiLSTM / Transformer directly on raw 128-timestep signals
- **Sensor reconstruction head:** Output "corrected" sensor readings alongside RUL
- **Hybrid HMM + Deep Learning:** Combine Kumar's log-likelihood features with masked MLP
- **Online learning:** Continuous model updates as new holes are drilled
- **Other tools:** Apply to milling cutters, grinding wheels, turning inserts

---

## 📜 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- **Prof. Akhilesh Kumar**, IIT Kharagpur — for guidance and the drilling dataset
- Kumar et al. (2019) — for the benchmark HMM framework and evaluation protocol
- Fu & Yan (2024) — for the masked learning inspiration (*One Masked Model is All You Need*)
- Department of Industrial and Systems Engineering, IIT Kharagpur
