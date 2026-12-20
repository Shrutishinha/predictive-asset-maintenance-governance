
<div align="center">

# 🌱 Predictive Asset Maintenance
### A Governance-Aware AI Simulation for Clean-Energy Infrastructure

<div align="center">

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=36BCF7&center=true&vCenter=true&width=750&lines=AI-Powered+Predictive+Maintenance;Human-in-the-Loop+AI+Governance;Machine+Learning+for+Clean+Energy;Smarter+Decisions.+Reliable+Infrastructure." alt="Typing SVG" />
</a>

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![AI](https://img.shields.io/badge/Artificial_Intelligence-8A2BE2?style=for-the-badge)
![ML](https://img.shields.io/badge/Machine_Learning-00A896?style=for-the-badge)
![Research](https://img.shields.io/badge/Research-ICIDS_2026-blue?style=for-the-badge)

<br/>

**Predicting failures. Governing AI. Improving maintenance decisions.**

</div>

---

## 📌 Research Overview

Can human expertise make AI-driven predictive maintenance more reliable?

This research explores a **Human-in-the-Loop (HITL) governance framework** that combines autonomous machine learning predictions with human engineering expertise to improve maintenance decisions in clean-energy infrastructure.

The study uses a controlled simulation of **3,000 asset lifetimes**, incorporating degradation patterns, sensor observations, operating conditions, and regime shifts.

### 🎯 Research Objectives

- Develop an ML-based predictive maintenance framework.
- Predict the probability of asset failure within the next 30 days.
- Compare autonomous and human-assisted maintenance strategies.
- Evaluate maintenance costs and asset-life utilization.
- Investigate operating regime shifts and concept drift.
- Assess the effectiveness of human oversight and governance mechanisms.

---

## ⚙️ System Architecture

The proposed framework follows a multi-stage predictive maintenance pipeline.

```mermaid
flowchart TD
    A["🌱 Asset Degradation Simulation"] --> B["📡 Sensor Data Generation"]
    B --> C["🧹 Data Preparation"]
    C --> D["🤖 ML Failure Risk Prediction"]
    D --> E["📊 Probability Calibration"]
    E --> F["⚖️ Maintenance Decision Engine"]
    F --> G["Autonomous Maintenance"]
    F --> H["Human-in-the-Loop Review"]
    H --> I["Drift Monitoring"]
    G --> J["📈 Performance Evaluation"]
    I --> J
    J --> K["💡 Governance Insights"]

    style A fill:#d1fae5,stroke:#059669,color:#064e3b
    style D fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style H fill:#fef3c7,stroke:#d97706,color:#78350f
    style K fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

---

## 🔬 Methodology

<details>
<summary><b>01. Asset Degradation Simulation</b></summary>

- Simulate 3,000 asset lifetimes.
- Generate synthetic degradation trajectories using a Gamma process.
- Model different asset operating conditions and failure patterns.

</details>

<details>
<summary><b>02. Sensor Data Generation</b></summary>

Generate five sensor channels:

- Vibration
- Temperature
- Oil debris
- Harmonic distortion
- Operating load

</details>

<details>
<summary><b>03. Failure Risk Prediction</b></summary>

Use a Histogram-Based Gradient Boosting Classifier to estimate the probability of asset failure within the next 30 days.

</details>

<details>
<summary><b>04. Probability Calibration</b></summary>

Apply isotonic regression to improve the reliability of predicted failure probabilities.

</details>

<details>
<summary><b>05. Maintenance Decision Strategies</b></summary>

Compare five maintenance policies:

1. Run-to-Failure
2. Time-Based Maintenance
3. Autonomous Predictive Maintenance
4. Human-in-the-Loop Maintenance
5. Governed Predictive Maintenance (HITL + Drift Monitor)

</details>

<details>
<summary><b>06. Performance Evaluation</b></summary>

Evaluate:

- Maintenance costs
- Unplanned failures
- Scheduled interventions
- Asset-life utilization
- Human reviewer workload
- Performance under operating regime shifts

</details>

---

## 📊 Key Research Findings

<div align="center">

| Research Metric | Simulation Result |
|:---|---:|
| Simulated asset lifetimes | **3,000** |
| Predictive maintenance cost reduction vs. time-based | **47.9%** |
| Additional cost reduction with HITL | **5.6%** |
| Additional cost reduction under regime shift | **7.4%** |
| HITL asset-life utilization | **91%** |
| Autonomous asset-life utilization | **77%** |
| Average engineer reviews | **~3.9 per asset-year** |

</div>

### 📈 Asset-Life Utilization

```text
Human-in-the-Loop       91%  ██████████████████
Autonomous Maintenance  77%  ███████████████
```

### 💰 Maintenance Cost Reduction

```text
Predictive vs. Time-Based Maintenance

47.9%  ████████████████████████
```

**Key Insight:** Human intervention improved maintenance outcomes when engineers provided accurate and timely assessments.

The drift monitor did not produce measurable additional cost savings in the tested scenarios.

---

## 🧪 Sensitivity Analysis

The research investigates how reviewer accuracy and response time influence the effectiveness of human oversight.

| Parameter | Key Finding |
|:---|:---|
| Reviewer judgment error | Benefits disappear above approximately 0.7 on the modeled log scale |
| Review response time | Benefits disappear at approximately 9 days |
| Reviewer accuracy | Higher accuracy improves HITL effectiveness |
| Response speed | Faster decisions improve maintenance outcomes |

---

## 🧠 Technologies & Concepts

<div align="center">

| Category | Technologies |
|:---|:---|
| Programming | Python |
| Machine Learning | Scikit-learn |
| Prediction Model | Histogram-Based Gradient Boosting |
| Calibration | Isotonic Regression |
| Simulation | Gamma Process |
| Evaluation | Bootstrap Confidence Intervals |
| AI Governance | Human-in-the-Loop Systems |
| Monitoring | Concept Drift Detection |

</div>

---

## 💡 Research Contribution

This study highlights that predictive maintenance is not merely a machine learning problem but also an organizational decision-making problem.

It explores how the combination of:

- Autonomous AI predictions
- Human engineering expertise
- Reviewer accuracy
- Operational response time
- Governance and monitoring mechanisms

can influence maintenance efficiency and asset utilization.

**Central Research Takeaway:**

> Effective AI governance requires more than accurate predictions. It requires timely human judgment, appropriate escalation, and reliable decision-making processes.

---

## ⚠️ Research Limitations

The findings are based on controlled synthetic simulations rather than real-world industrial deployments.

Further validation using real-world asset data is necessary before practical implementation in clean-energy infrastructure.

---

## 👩‍💻 Authors

<div align="center">

### Shruti Sinha & Soumya Shri

**Computer Science and Engineering**

Dronacharya College of Engineering  
Gurugram, Haryana, India

</div>

---

## 📄 Research Publication

**Title:** Predictive Asset Maintenance: A Governance-Aware Simulation Study of Multi-Tiered Human Escalation for Clean-Energy Infrastructure.

**Conference:** ICIDS 2026

**Research Areas:** Predictive Maintenance | AI Governance | Machine Learning | Human-in-the-Loop Systems

---

<div align="center">

### 🌍 Building More Reliable Infrastructure Through Responsible AI

*This repository accompanies the research study and documents its methodology, simulation framework, experimental evaluation, and findings.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:059669,50:0EA5E9,100:6366F1&height=110&section=footer" width="100%" />

</div>
