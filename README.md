# \# WESAD Hybrid Stress Detection

# 

# \## Research Title

# 

# Sensor-Availability-Aware Hybrid Deep Learning for Subject-Independent Stress Detection Under Missing Physiological Modalities

# 

# \## Overview

# 

# This research investigates robust physiological stress detection when one or more wearable sensors are unavailable. The proposed framework dynamically selects between respiration-only and multimodal classifiers according to sensor availability.

# 

# \## Research Contributions

# 

# \- Sensor-availability-aware hybrid model routing.

# \- Physiological modality selection.

# \- Missing-modality robustness through modality dropout.

# \- Adaptive attention-based feature fusion.

# \- Subject-independent evaluation using LOSO cross-validation.

# \- Participant-level statistical analysis.

# 

# \## Dataset

# 

# The research uses the publicly available WESAD dataset.

# 

# \- Participants: 15

# \- Physiological modalities: 6

# \- Total windows: 6,540

# \- Stress windows: 1,964

# \- Non-stress windows: 4,576

# \- Window duration: 10 seconds

# \- Sensor availability configurations: 42

# 

# Dataset: https://doi.org/10.24432/C57K5T

# 

# The original and processed datasets are not included in this repository.

# 

# \## Proposed Framework

# 

# When respiration is available, the framework uses a respiration-only CNN. Otherwise, it switches to a validation-selected multimodal classifier. A rescue model is used when the selected classifier cannot operate with the available sensors.

# 

# \## Key Results

# 

# | Model | Complete F1 | Missing F1 | Missing PR-AUC |

# |---|---:|---:|---:|

# | Conventional CNN | 0.6138 | 0.5187 | 0.8312 |

# | CNN with Modality Dropout | 0.6353 | 0.5493 | 0.8540 |

# | Adaptive Attention CNN | 0.6337 | 0.5707 | 0.8442 |

# | RESP-First Hybrid | 0.7900 | 0.6972 | 0.8671 |

# | Validation-Selected Hybrid | 0.7348 | 0.6612 | 0.8845 |

# 

# The RESP-first hybrid maintained operational coverage across all 42 evaluated sensor configurations.

# 

# Compared with the conventional CNN, it achieved a statistically significant missing-modality F1 improvement across the 41 common sensor configurations (Holm-adjusted p = 0.0040).

# 

# \## Repository Structure

# 

# &#x20;   WESAD-Hybrid-Stress-Detection/

# &#x20;   ├── notebooks/

# &#x20;   ├── outputs/

# &#x20;   │   └── final\_hybrid\_model/

# &#x20;   │       ├── figures/

# &#x20;   │       ├── metrics/

# &#x20;   │       └── methodology.txt

# &#x20;   ├── requirements.txt

# &#x20;   ├── .gitignore

# &#x20;   └── README.md

# 

# \## Installation

# 

# Clone the repository:

# 

# &#x20;   git clone https://github.com/Rakat-3/WESAD-Hybrid-Stress-Detection.git

# &#x20;   cd WESAD-Hybrid-Stress-Detection

# 

# Create and activate a Python environment on Windows:

# 

# &#x20;   python -m venv wesad\_env

# &#x20;   wesad\_env\\Scripts\\activate

# 

# Install the required dependencies:

# 

# &#x20;   pip install -r requirements.txt

# 

# Launch Jupyter:

# 

# &#x20;   python -m jupyterlab

# 

# \## Reproducing the Experiments

# 

# 1\. Download the original WESAD dataset.

# 2\. Place the dataset inside data/raw/WESAD/.

# 3\. Adjust local project paths in the notebooks if necessary.

# 4\. Execute the notebooks sequentially from 00 to 16.

# 5\. Review the generated experimental metrics and figures.

# 

# All intermediate datasets and model checkpoints must be regenerated locally.

# 

# \## Research Limitations

# 

# The experiments use a single dataset, 15 participants, simulated sensor unavailability and one base random seed. Independent external validation is required to establish broader generalizability.

# 

# \## Author

# 

# Rakat Murshed

# 

# \## Publication Status

# 

# Manuscript under preparation for journal submission.

# 

# \## License

# 

# A software license has not yet been assigned.



