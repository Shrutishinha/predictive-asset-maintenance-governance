# 🌱 Predictive Asset Maintenance
### A Governance-Aware AI Simulation for Clean-Energy Infrastructure

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D9488,50:2563EB,100:7C3AED&height=230&section=header&text=Predictive%20Asset%20Maintenance&fontSize=34&fontColor=ffffff&fontAlignY=38&desc=Governance-Aware%20Artificial%20Intelligence&descAlignY=60&descSize=16&animation=fadeIn" width="100%"/>

<a href="https://readme-typing-svg.demolab.com">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2500&pause=800&color=38BDF8&center=true&vCenter=true&width=750&lines=Predicting+Asset+Failures;Human-in-the-Loop+AI+Governance;Machine+Learning+for+Clean+Energy;Smarter+AI.+Better+Decisions." />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/AI-Governance-8B5CF6?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Machine-Learning-0EA5E9?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Research-ICIDS%202026-059669?style=for-the-badge"/>

</div>


<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:059669,50:0EA5E9,100:6366F1&height=180&section=header&text=Predictive%20Asset%20Maintenance&fontSize=32&fontColor=ffffff&animation=fadeIn&desc=AI%20%7C%20Human%20Governance%20%7C%20Clean%20Energy&descSize=16&descAlignY=75" width="100%" />

<a href="https://git.io/typing-svg">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=3000&pause=1000&color=36BCF7&center=true&vCenter=true&width=750&lines=AI-Powered+Predictive+Maintenance;Human-in-the-Loop+AI+Governance;Machine+Learning+for+Clean+Energy;Smarter+Decisions.+Reliable+Infrastructure." alt="Typing SVG" />
</a>

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![AI](https://img.shields.io/badge/Artificial_Intelligence-8A2BE2?style=for-the-badge)
![ML](https://img.shields.io/badge/Machine_Learning-00A896?style=for-the-badge)
![Research](https://img.shields.io/badge/Research-ICIDS_2026-blue?style=for-the-badge)

**Predicting Failures | Governing AI | Improving Maintenance Decisions**

</div>

---

## 📑 Table of Contents

- [Research Overview](#-research-overview)
- [Research Objectives](#-research-objectives)
- [System Architecture](#️-system-architecture)
- [Methodology](#-methodology)
- [Maintenance Strategies](#-maintenance-strategies)
- [Key Research Findings](#-key-research-findings)
- [Sensitivity Analysis](#-sensitivity-analysis)
- [Technologies and Concepts](#-technologies--concepts)
- [Research Contribution](#-research-contribution)
- [Limitations](#️-research-limitations)
- [Authors](#-authors)
- [Research Publication](#-research-publication)

---

## 📌 Research Overview

Can human expertise make AI-driven predictive maintenance more reliable?

This research investigates a **Human-in-the-Loop (HITL) governance framework** that combines autonomous machine learning predictions with human engineering expertise to improve maintenance decisions in clean-energy infrastructure.

The study uses a controlled simulation of **3,000 asset lifetimes**, incorporating degradation patterns, sensor observations, operating conditions, and regime shifts.

The primary objective is to understand whether introducing human oversight into autonomous predictive maintenance systems can improve operational efficiency, reduce maintenance costs, and increase asset-life utilization.

**Research Focus:**

`Predictive Maintenance` · `Machine Learning` · `AI Governance` · `Human-in-the-Loop Systems` · `Clean Energy Infrastructure`

---

## 🎯 Research Objectives

- Develop a machine learning-based predictive maintenance framework.
- Estimate the probability of asset failure within the next 30 days.
- Compare autonomous and human-assisted maintenance strategies.
- Evaluate maintenance costs and asset-life utilization.
- Investigate the impact of operating regime shifts on model performance.
- Assess the effectiveness of human oversight and governance mechanisms.
- Explore the role of drift monitoring in maintaining reliable AI decisions.

---

## ⚙️ System Architecture

The proposed framework follows a multi-stage predictive maintenance pipeline.

<div align="center">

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

</div>

### Workflow Explanation

1. **Asset Simulation:** Generate synthetic degradation trajectories.
2. **Sensor Generation:** Collect simulated operating and degradation indicators.
3. **Data Preparation:** Prepare sensor observations for model training.
4. **Failure Prediction:** Estimate the probability of failure within 30 days.
5. **Probability Calibration:** Improve the reliability of predicted probabilities.
6. **Decision Engine:** Select appropriate maintenance actions.
7. **Human Oversight:** Allow engineers to review selected maintenance decisions.
8. **Drift Monitoring:** Monitor changes in operating conditions.
9. **Performance Evaluation:** Compare costs, failures, interventions, and asset utilization.

---

## 🔬 Methodology

<details>
<summary><b>01. Asset Degradation Simulation</b></summary>

- Simulate 3,000 asset lifetimes.
- Generate synthetic degradation trajectories using a Gamma process.
- Model different asset operating conditions.
- Introduce degradation patterns and regime shifts.

</details>

<details>
<summary><b>02. Sensor Data Generation</b></summary>

Generate five sensor channels representing different asset conditions:

| Sensor | Purpose |
|---|---|
| Vibration | Detect mechanical abnormalities |
| Temperature | Monitor thermal conditions |
| Oil Debris | Identify wear and contamination |
| Harmonic Distortion | Observe electrical irregularities |
| Operating Load | Track operational stress |

</details>

<details>
<summary><b>03. Failure Risk Prediction</b></summary>

A **Histogram-Based Gradient Boosting Classifier** is used to estimate the probability of asset failure within the next 30 days.

The model learns patterns from simulated sensor observations and degradation indicators.

</details>

<details>
<summary><b>04. Probability Calibration</b></summary>

Apply **Isotonic Regression** to improve the reliability of predicted failure probabilities.

Probability calibration helps align model confidence with observed failure frequencies.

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

Evaluate the performance of each maintenance strategy using:

- Total maintenance costs
- Unplanned failures
- Scheduled interventions
- Asset-life utilization
- Human reviewer workload
- Performance under operating regime shifts

Bootstrap confidence intervals are used as part of the experimental evaluation.

</details>

---

## ⚖️ Maintenance Strategies

The research compares five different approaches to asset maintenance.

| Strategy | Description |
|---|---|
| Run-to-Failure | Maintenance occurs after asset failure. |
| Time-Based | Maintenance follows predefined schedules. |
| Autonomous Predictive | AI predictions independently guide maintenance decisions. |
| Human-in-the-Loop | Engineers review and influence AI-based decisions. |
| Governed Predictive | Human oversight is combined with drift monitoring. |

The comparison helps investigate the balance between autonomous AI decision-making and human engineering expertise.

---

## 📊 Key Research Findings

The simulation produced the following results:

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

**Predictive Maintenance vs. Time-Based Maintenance**

```text
47.9%  ████████████████████████
```

### 🔍 Key Observations

- Predictive maintenance reduced costs compared with time-based maintenance in the tested simulation.
- Human-in-the-loop maintenance produced additional cost savings.
- Human-assisted decisions achieved higher asset-life utilization than autonomous predictive maintenance.
- The effectiveness of human oversight depended on reviewer accuracy and response time.
- Drift monitoring did not produce measurable additional cost savings in the tested scenarios.

---

## 🧪 Sensitivity Analysis

The research investigates how reviewer accuracy and response time influence the effectiveness of human oversight.

| Parameter | Key Finding |
|---|---|
| Reviewer Judgment Error | Benefits disappear above approximately 0.7 on the modeled log scale. |
| Review Response Time | Benefits disappear when response time reaches approximately 9 days. |
| Reviewer Accuracy | More accurate human assessments improve HITL effectiveness. |
| Response Speed | Faster human assessments improve maintenance outcomes. |

### Research Interpretation

Human oversight is not automatically beneficial.

Its effectiveness depends on the quality of engineering judgment and how quickly reviewers respond to AI-generated maintenance recommendations.

---

## 🧠 Technologies & Concepts

<div align="center">

### Programming and Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)

</div>

| Category | Technologies and Concepts |
|---|---|
| Programming | Python |
| Machine Learning | Scikit-learn |
| Prediction Model | Histogram-Based Gradient Boosting |
| Probability Calibration | Isotonic Regression |
| Simulation | Gamma Process |
| Evaluation | Bootstrap Confidence Intervals |
| AI Governance | Human-in-the-Loop Systems |
| Monitoring | Concept Drift Detection |
| Analytics | Predictive Analytics |

---

## 💡 Research Contribution

This study highlights that predictive maintenance is not merely a machine learning problem but also an organizational decision-making problem.

It investigates how combining:

- Autonomous AI predictions
- Human engineering expertise
- Reviewer accuracy
- Operational response time
- Governance and monitoring mechanisms

can influence maintenance efficiency and asset utilization.

### 🌍 Central Research Takeaway

> Effective AI governance requires more than accurate predictions. It requires timely human judgment, appropriate escalation, and reliable decision-making processes.

The study emphasizes the importance of designing AI systems where human expertise complements rather than simply replaces autonomous machine learning decisions.

---

## ⚠️ Research Limitations

The findings are based on controlled synthetic simulations rather than real-world industrial deployments.

The simulation provides a controlled environment for comparing maintenance strategies, but its results may not fully represent the complexity of actual clean-energy infrastructure.

Further validation using real-world asset data is necessary before practical deployment.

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

**Research Title:**

*Predictive Asset Maintenance: A Governance-Aware Simulation Study of Multi-Tiered Human Escalation for Clean-Energy Infrastructure.*

**Conference:** ICIDS 2026

**Research Areas:**

- Predictive Maintenance
- Artificial Intelligence
- Machine Learning
- AI Governance
- Human-in-the-Loop Systems
- Clean-Energy Infrastructure

---

## 🌱 Future Research Directions

- Validate the framework using real-world industrial sensor data.
- Explore more advanced predictive maintenance algorithms.
- Investigate adaptive human escalation mechanisms.
- Improve concept drift detection and response.
- Evaluate the framework across different clean-energy assets.
- Study the long-term impact of human-AI collaboration.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:059669,50:0EA5E9,100:6366F1&height=120&section=footer&text=Responsible%20AI%20for%20Reliable%20Infrastructure&fontSize=19&fontColor=ffffff&animation=fadeIn" width="100%" />

**🌍 Building More Reliable Infrastructure Through Responsible AI**

*This repository accompanies the research study and documents its methodology, simulation framework, experimental evaluation, and findings.*

![Visitors](https://komarev.com/ghpvc/?username=Shrutisinha&label=Project+Visitors&color=0e75b6&style=flat)

</div>
