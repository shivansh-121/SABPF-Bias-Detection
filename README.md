<div align="center">

# SABPF: Scalable Automated Bias Prioritization Framework
**An End-to-End Machine Learning Fairness Auditing Framework**

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://streamlit.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Fairlearn](https://img.shields.io/badge/fairlearn-supported-blue.svg)](https://fairlearn.org/)
[![Scikit-learn](https://img.shields.io/badge/scikit--learn-integrated-orange.svg)](https://scikit-learn.org/)

*Prioritize critical machine learning biases with rigorous statistical validation and interactive reporting.*

</div>

---

Machine learning models inherently risk amplifying historical biases present in their training data. **SABPF (Scalable Automated Bias Prioritization Framework)** solves this by providing an end-to-end Machine Learning pipeline and interactive dashboard that trains predictive models, discovers demographic biases across distinct subgroups, validates them with strict statistical tests, and ranks findings by severity to prevent "alert fatigue."

Designed for academic demonstrations, fairness analysis workflows, and applied responsible AI experimentation.

<details>
  <summary><b>📖 Table of Contents</b></summary>
  
  - [Features](#-features)
  - [System Architecture](#-system-architecture)
  - [Tech Stack](#-tech-stack)
  - [Installation & Quick Start](#-installation--quick-start)
  - [Usage Workflow](#-usage-workflow)
  - [Project Structure](#-project-structure)
  - [License](#-license)
</details>

---

## ✨ Features

- **🤖 Automated Model Training:** Train and evaluate multiple models (Logistic Regression, Random Forest, XGBoost, SVM) concurrently on real-world benchmark datasets or custom CSV uploads.
- **🔍 Comprehensive Bias Discovery:** Automatically scan for single-attribute (e.g., Race) and intersectional (e.g., Race + Gender) biases.
- **📊 Robust Fairness Metrics:** Compute Demographic Parity Difference (DPD), Disparate Impact Ratio (DIR), and Equal Opportunity Difference (EOD).
- **📈 Strict Statistical Validation:** Go beyond basic metrics with Z-Tests, Cohen's h effect size, Bootstrap Confidence Intervals, and False Discovery Rate (FDR) corrections.
- **🏆 Bias Severity Score (BSS):** Intelligently rank bias findings into Critical, High, Medium, and Low tiers to prioritize mitigation efforts.
- **📑 Governance Reporting:** One-click export of compliance-ready PDF and JSON governance artifacts.
- **💬 AI Assistant Integration:** Built-in conversational AI (via Gemini/Groq) to help interpret results and metrics.

---

## 🏗️ System Architecture

The framework is highly modular, splitting responsibilities cleanly:

1. **Data Management:** Handles ingestion of benchmark datasets (Adult Income, COMPAS, German Credit) and robust processing for custom uploads.
2. **Model Training Pipeline:** Dynamically builds and evaluates classifiers, calculating AUC-ROC and Accuracy.
3. **Bias Detection Engine:** The core analytical heart that isolates subgroups and computes disparity metrics.
4. **Statistical Validation Module:** Applies rigorous mathematics to ensure flagged biases are statistically significant, not just random noise.
5. **Interactive Dashboard:** A rich, user-friendly Streamlit web interface uniting all components.

---

## 💻 Tech Stack

- **Core & Data:** `Python`, `Pandas`, `NumPy`
- **Machine Learning:** `Scikit-learn`, `XGBoost`
- **Fairness & Statistics:** `Fairlearn`, `AIF360`, `SciPy`, `Statsmodels`
- **Frontend / UI:** `Streamlit`, `Plotly`
- **Reporting:** `ReportLab`

---

## 🚀 Installation & Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/your-username/SABPF-Bias-Detection.git
cd SABPF-Bias-Detection
```

### 2. Set up a virtual environment
```powershell
# Windows
python -m venv .venv
.venv\Scripts\Activate.ps1

# Linux / macOS
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create a `.env` file in the root directory based on the provided example to enable the AI assistant:
```env
GEMINI_API_KEY=your_key_here
GROQ_API_KEY=your_key_here
```

### 5. Launch the Dashboard
```bash
streamlit run ui/app.py
```
The application will be available at `http://localhost:8501`.

---

## 🧭 Usage Workflow

1. **Upload / Select Data:** Choose a built-in dataset or upload your own CSV, mapping the target variable and protected attributes.
2. **Train Models:** Select which classification models to train. Compare their base performance via ROC curves.
3. **Run Audit:** Execute the automated bias scan to discover disparities across subgroups.
4. **Prioritize:** Review the interactive heatmap and ranked dataframes sorted by the **Bias Severity Score**.
5. **Validate:** Check the "Statistical Report" tab to review p-values and effect sizes.
6. **Export:** Download the final compliance PDF/JSON artifacts.

---

## 📁 Project Structure

```text
SABPF-Bias-Detection/
├── bias/                   # Core analytical engine (metrics, statistical tests, ranking)
├── data/                   # Data ingestion and preprocessing loaders
├── docs/                   # Detailed technical documentation and reports
├── models/                 # Model training, evaluation, and saved artifacts
├── reports/                # PDF and JSON governance report generators
├── ui/                     # Streamlit frontend application
├── requirements.txt        # Project dependencies
├── .env.example            # Environment variables template
└── README.md               # Project documentation
```

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
<div align="center">
  <i>Built for responsible AI, fairness analysis, and robust machine learning governance.</i>
</div>
