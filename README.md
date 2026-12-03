
# 🧠 WESAD Hybrid Stress Detection

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Research-blue)
![Dataset](https://img.shields.io/badge/Dataset-WESAD-green)
![Validation](https://img.shields.io/badge/Validation-LOSO-orange)
![Status](https://img.shields.io/badge/Publication-In%20Preparation-yellow)

## 📖 Research Title

**Sensor-Availability-Aware Hybrid Deep Learning for Subject-Independent Stress Detection Under Missing Physiological Modalities**

---

## 🔍 Research Overview

This research investigates robust physiological stress detection when one or more wearable sensors are unavailable.

The proposed framework dynamically selects between respiration-only and multimodal classifiers according to sensor availability, aiming to improve classification performance and operational reliability.

## 🎯 Research Contributions

- Sensor-availability-aware hybrid model routing.
- Physiological modality selection.
- Missing-modality robustness through modality dropout.
- Adaptive attention-based feature fusion.
- Subject-independent evaluation using LOSO cross-validation.
- Participant-level statistical analysis.

---

## 📊 Dataset Description

The experiments use the publicly available **WESAD (Wearable Stress and Affect Detection)** dataset.

| Parameter | Description |
|:---|---:|
| Participants | 15 |
| Physiological modalities | 6 |
| Total windows | 6,540 |
| Stress windows | 1,964 |
| Non-stress windows | 4,576 |
| Window duration | 10 seconds |
| Window overlap | 50% |
| Sensor availability configurations | 42 |
| Evaluation protocol | LOSO |

### Physiological Signals

| Signal | Description |
|:---:|:---|
| ECG | Electrocardiography |
| EDA | Electrodermal activity |
| EMG | Electromyography |
| RESP | Respiration |
| BVP | Blood volume pulse |
| TEMP | Skin temperature |

🔗 **Dataset:** https://doi.org/10.24432/C57K5T

> The original and processed datasets are not included in this repository.

---

## ⚙️ Proposed Framework

The proposed RESP-first hybrid framework selects a suitable classifier based on physiological sensor availability.

```mermaid
flowchart TD
    A[Physiological Signals] --> B{RESP Available?}
    B -->|Yes| C[RESP-only CNN]
    B -->|No| D{Selected Model Supported?}
    D -->|Yes| E[Validation-Selected Multimodal CNN]
    D -->|No| F[CNN-MD10 Rescue Model]
    C --> G[Stress Probability]
    E --> G
    F --> G
    G --> H[Stress / Non-stress]
```

The framework maintains prediction availability by switching between previously trained classifiers without requiring additional training during inference.

---

## 📈 Experimental Results

### Classification Performance

| Model | Complete F1 | Missing F1 | Missing PR-AUC |
|:---|---:|---:|---:|
| Conventional CNN | 0.6138 | 0.5187 | 0.8312 |
| CNN with Modality Dropout | 0.6353 | 0.5493 | 0.8540 |
| Adaptive Attention CNN | 0.6337 | 0.5707 | 0.8442 |
| **RESP-First Hybrid** | **0.7900** | **0.6972** | 0.8671 |
| Validation-Selected Hybrid | 0.7348 | 0.6612 | **0.8845** |

### Key Findings

| Performance indicator | Result |
|:---|---:|
| Complete-input F1-score | **0.7900** |
| Missing-modality F1-score | **0.6972** |
| Absolute missing F1 improvement over CNN | **17.85 percentage points** |
| Operational coverage | **100%** |
| Evaluated sensor configurations | **42** |
| Holm-adjusted p-value against CNN | **0.0040** |

The RESP-first hybrid maintained operational coverage across all 42 evaluated sensor configurations.

Compared with the conventional CNN, it achieved a statistically significant missing-modality F1 improvement on the panel of 41 common sensor configurations (Holm-adjusted p = 0.0040).

---

## 🛠️ Technologies

- **Programming:** Python
- **Deep Learning:** PyTorch
- **Machine Learning:** Scikit-learn
- **Signal Processing:** SciPy
- **Data Analysis:** NumPy and Pandas
- **Visualization:** Matplotlib
- **Research Environment:** Jupyter Notebook
- **Version Control:** Git and GitHub

---

## 📂 Repository Structure

```text
WESAD-Hybrid-Stress-Detection/
│
├── notebooks/
│
├── outputs/
│   └── final_hybrid_model/
│       ├── figures/
│       ├── metrics/
│       └── methodology.txt
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Rakat-3/WESAD-Hybrid-Stress-Detection.git

cd WESAD-Hybrid-Stress-Detection
```

### 2. Create a Virtual Environment

```bash
python -m venv wesad_env
```

Activate the environment on Windows:

```cmd
wesad_env\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch JupyterLab

```bash
python -m jupyterlab
```

---

## 🔬 Reproducing the Experiments

1. Download the original WESAD dataset.
2. Place the dataset inside `data/raw/WESAD/`.
3. Adjust local project paths in the notebooks if necessary.
4. Execute the notebooks sequentially from `00` to `16`.
5. Review the generated experimental metrics and figures.

All intermediate datasets and model checkpoints must be regenerated locally.

---

## ⚠️ Research Limitations

The experiments have the following limitations:

- A single physiological dataset.
- A limited population of 15 participants.
- Simulated rather than physical sensor failures.
- A single base random seed.
- No independent external dataset validation.

Independent validation is required to establish broader generalizability and practical applicability.

---

## 👨‍💻 Author

### Rakat Murshed

Machine Learning Research Assistant  
Max Planck Institute for Empirical Aesthetics

**Research Interests:** Machine Learning, Deep Learning, Biomedical Signal Processing and Computer Vision.

- 📧 Email: [rakatmurshed13@gmail.com](mailto:rakatmurshed13@gmail.com)
- 🌐 Portfolio: [Personal Research Portfolio](https://rakat-3.github.io/rakat-portfolio/)
- 💻 GitHub: [Rakat-3](https://github.com/Rakat-3)

---

## 📝 Publication Status

The manuscript is currently under preparation for journal submission.

Publication details and citation information will be updated following publication.

---

## 📜 License

A software license has not yet been assigned to this repository.

---

<p align="center">
  <strong>Machine Learning · Biomedical Signal Processing · Wearable Health Monitoring</strong>
</p>

<p align="center">
  © 2026 Rakat Murshed
</p>
