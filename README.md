
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D9488,45:2563EB,100:7C3AED&height=230&section=header&text=Predictive%20Asset%20Maintenance&fontSize=34&fontColor=ffffff&fontAlignY=38&desc=Governance-Aware%20AI%20for%20Clean-Energy%20Infrastructure&descAlignY=60&descSize=15&animation=fadeIn" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=760&lines=Predicting+Asset+Failures;Human-in-the-Loop+AI+Governance;Machine+Learning+for+Clean+Energy;Smarter+Predictions.+Better+Decisions." />

<br/>

<img src="https://img.shields.io/badge/Domain-AI%20%26%20Governance-8B5CF6?style=for-the-badge" />
<img src="https://img.shields.io/badge/Machine-Learning-0EA5E9?style=for-the-badge&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/Research-ICIDS%202026-059669?style=for-the-badge" />

<br/><br/>

**Predicting failures · Governing AI · Improving maintenance decisions**

</div>

---

## 📌 Project Overview

This research investigates a **Human-in-the-Loop (HITL) governance framework** that combines autonomous machine learning predictions with human engineering expertise to improve maintenance decisions in clean-energy infrastructure.

The study uses a controlled simulation of **3,000 asset lifetimes**, incorporating degradation patterns, sensor observations, operating conditions, and regime shifts.

The primary objective is to understand whether introducing human oversight into autonomous predictive maintenance systems can improve operational efficiency, reduce maintenance costs, and increase asset-life utilization.

## 📊 Research at a Glance

<table>
<tr>
<td align="center"><h2>3,000</h2>Simulated Asset Lifetimes</td>
<td align="center"><h2>30 Days</h2>Failure Prediction Horizon</td>
</tr>
<tr>
<td align="center"><h2>91%</h2>HITL Asset-Life Utilization</td>
<td align="center"><h2>47.9%</h2>Cost Reduction vs. Time-Based</td>
</tr>
</table>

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

The framework follows a multi-stage predictive maintenance pipeline, from synthetic asset degradation and sensor generation to risk prediction, maintenance decisions, governance, and evaluation.

```mermaid
flowchart TD
    A["Asset Degradation Simulation"] --> B["Sensor Data Generation"]
    B --> C["Data Preparation"]
    C --> D["ML Failure Risk Prediction"]
    D --> E["Probability Calibration"]
    E --> F["Maintenance Decision Engine"]

    F --> G["Autonomous Maintenance"]
    F --> H["Human-in-the-Loop Review"]

    H --> I["Drift Monitoring"]

    G --> J["Performance Evaluation"]
    I --> J

    J --> K["Governance Insights"]

    style A fill:#d1fae5,stroke:#059669,color:#064e3b
    style B fill:#d1fae5,stroke:#059669,color:#064e3b
    style D fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style E fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style H fill:#fef3c7,stroke:#d97706,color:#78350f
    style I fill:#fef3c7,stroke:#d97706,color:#78350f
    style K fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

## 🔬 Methodology

### 1. Asset Degradation Simulation

- Simulate 3,000 asset lifetimes.
- Generate synthetic degradation trajectories using a **Gamma Process**.
- Model different asset operating conditions.
- Introduce degradation patterns and regime shifts.

### 2. Sensor Data Generation

Five sensor channels represent different asset conditions:

| Sensor | Purpose |
|---|---|
| Vibration | Detect mechanical abnormalities |
| Temperature | Monitor thermal conditions |
| Oil Debris | Identify wear and contamination |
| Harmonic Distortion | Observe electrical irregularities |
| Operating Load | Track operational stress |

### 3. Failure Risk Prediction

A **Histogram-Based Gradient Boosting Classifier** estimates the probability of asset failure within the next 30 days.

The model learns patterns from simulated sensor observations and degradation indicators.

### 4. Probability Calibration

**Isotonic Regression** is applied to improve the reliability of predicted failure probabilities.

Probability calibration helps align model confidence with observed failure frequencies.

### 5. Maintenance Decision Strategies

Five maintenance policies are compared:

1. Run-to-Failure
2. Time-Based Maintenance
3. Autonomous Predictive Maintenance
4. Human-in-the-Loop Maintenance
5. Governed Predictive Maintenance (HITL + Drift Monitor)

### 6. Performance Evaluation

The strategies are evaluated using:

- Total maintenance costs
- Unplanned failures
- Scheduled interventions
- Asset-life utilization
- Human reviewer workload
- Performance under operating regime shifts

**Bootstrap confidence intervals** are used as part of the experimental evaluation.

---

## ⚖️ Maintenance Strategies

| Strategy | Description |
|---|---|
| Run-to-Failure | Maintenance occurs after asset failure. |
| Time-Based | Maintenance follows predefined schedules. |
| Autonomous Predictive | AI predictions independently guide maintenance decisions. |
| Human-in-the-Loop | Engineers review and influence AI-based decisions. |
| Governed Predictive | Human oversight is combined with drift monitoring. |

This comparison investigates the balance between autonomous AI decision-making and human engineering expertise.

---

## 📈 Key Research Findings

The controlled simulation produced the following results:

| Research Metric | Simulation Result |
|---|---:|
| Simulated asset lifetimes | **3,000** |
| Predictive maintenance cost reduction vs. time-based | **47.9%** |
| Additional cost reduction with HITL | **5.6%** |
| Additional cost reduction under regime shift | **7.4%** |
| HITL asset-life utilization | **91%** |
| Autonomous asset-life utilization | **77%** |
| Average engineer reviews | **~3.9 per asset-year** |

### Asset-Life Utilization

```text
Human-in-the-Loop       91%  ██████████████████
Autonomous Maintenance  77%  ███████████████
```

### Predictive Maintenance Cost Reduction

```text
Predictive Maintenance vs. Time-Based Maintenance

47.9%  ████████████████████████
```

### Key Observations

- Predictive maintenance reduced costs compared with time-based maintenance in the tested simulation.
- Human-in-the-loop maintenance produced additional cost savings.
- Human-assisted decisions achieved higher asset-life utilization than autonomous predictive maintenance.
- The effectiveness of human oversight depended on reviewer accuracy and response time.
- Drift monitoring did not produce measurable additional cost savings in the tested scenarios.

> **Note:** These values represent outcomes of a controlled simulation, not guarantees of performance in a real industrial deployment.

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

## 🛠️ Technologies & Concepts

<div align="center">

<img src="https://skillicons.dev/icons?i=python,numpy,sklearn" />

<br/><br/>

<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />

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

### Core Concepts

- **Predictive Maintenance:** Uses data and model predictions to inform maintenance before an asset fails.
- **Human-in-the-Loop (HITL):** Incorporates human expertise into an AI-supported decision process.
- **Probability Calibration:** Makes predicted probabilities more representative of observed event frequencies.
- **Concept Drift:** A change in the relationship between model inputs and outcomes over time.
- **Bootstrap Confidence Intervals:** Uses repeated resampling to estimate uncertainty around experimental metrics.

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

## 🚀 Future Research Directions

- Validate the framework using real-world industrial sensor data.
- Explore more advanced predictive maintenance algorithms.
- Investigate adaptive human escalation mechanisms.
- Improve concept drift detection and response.
- Evaluate the framework across different clean-energy assets.
- Study the long-term impact of human-AI collaboration.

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

**Research Title**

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

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:059669,50:0EA5E9,100:6366F1&height=140&section=footer&text=Responsible%20AI%20for%20Reliable%20Infrastructure&fontSize=19&fontColor=ffffff&animation=fadeIn" width="100%" />

**🌍 Building More Reliable Infrastructure Through Responsible AI**

*This repository accompanies the research study and documents its methodology, simulation framework, experimental evaluation, and findings.*

</div>
