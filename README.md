
::: {align="center"}
`<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D9488,45:2563EB,100:7C3AED&height=250&section=header&text=Predictive%20Asset%20Maintenance&fontSize=34&fontColor=ffffff&fontAlignY=38&desc=Governance-Aware%20AI%20for%20Clean-Energy%20Infrastructure&descAlignY=60&descSize=15&animation=fadeIn" width="100%" alt="Predictive Asset Maintenance banner"/>`{=html}

`<a href="https://readme-typing-svg.demolab.com">`{=html}
`<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=760&lines=Predicting+Asset+Failures;Human-in-the-Loop+AI+Governance;Machine+Learning+for+Clean+Energy;Smarter+Predictions.+Better+Decisions." alt="Animated project tagline"/>`{=html}
`</a>`{=html}

`<br/>`{=html}

`<img src="https://img.shields.io/badge/Domain-AI%20%26%20Governance-8B5CF6?style=for-the-badge&logo=probot&logoColor=white" alt="AI and governance"/>`{=html}
`<img src="https://img.shields.io/badge/Machine-Learning-0EA5E9?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Machine learning"/>`{=html}
`<img src="https://img.shields.io/badge/Research-ICIDS%202026-059669?style=for-the-badge" alt="ICIDS 2026 research"/>`{=html}

`<br/>`{=html}`<br/>`{=html}

**Predicting failures · Governing AI · Improving maintenance decisions**

[Research Overview](#-research-overview) ·
[Architecture](#️-system-architecture) · [Methodology](#-methodology) ·
[Findings](#-key-research-findings) ·
[Technologies](#-technologies--concepts)
:::📌 At a Glance
<table>
<tr>
<td align="center" width="25%">
<strong>{=html}3,000`</strong>`{=html}`
`{=html}`<sub>`{=html}Simulated
asset lifetimes`</sub>`{=html}
</td>
<td align="center" width="25%">
<strong>{=html}30
days`</strong>`{=html}`
`{=html}`<sub>`{=html}Failure prediction
horizon`</sub>`{=html}
</td>
<td align="center" width="25%">
<strong>{=html}91%`</strong>`{=html}`
`{=html}`<sub>`{=html}HITL
asset-life utilization`</sub>`{=html}
</td>
<td align="center" width="25%">
<strong>{=html}47.9%`</strong>`{=html}`
`{=html}`<sub>`{=html}Cost
reduction vs. time-based`</sub>`{=html}
</td>
</tr>
</table>
Research focus: Can human expertise make AI-driven predictive
maintenance more reliable?

📑 Table of Contents
- Research Overview
- Research Objectives
- System Architecture
- Workflow Explanation
- Methodology
- Maintenance Strategies
- Key Research Findings
- Sensitivity Analysis
- Technologies and Concepts
- Research Contribution
- Limitations
- Future Research Directions
- Authors
- Research Publication
🔍 Research Overview
This research investigates a Human-in-the-Loop (HITL) governance
framework that combines autonomous machine learning predictions with
human engineering expertise to improve maintenance decisions in
clean-energy infrastructure.

The study uses a controlled simulation of 3,000 asset lifetimes,
incorporating degradation patterns, sensor observations, operating
conditions, and regime shifts.

The primary objective is to understand whether introducing human
oversight into autonomous predictive maintenance systems can improve
operational efficiency, reduce maintenance costs, and increase
asset-life utilization.
Research focus
Predictive Maintenance · Machine Learning · AI Governance ·
Human-in-the-Loop Systems · Clean Energy Infrastructure
🎯 Research Objectives
- Develop a machine learning-based predictive maintenance framework.
- Estimate the probability of asset failure within the next 30 days.
- Compare autonomous and human-assisted maintenance strategies.
- Evaluate maintenance costs and asset-life utilization.
- Investigate the impact of operating regime shifts on model
  performance.
- Assess the effectiveness of human oversight and governance
  mechanisms.
- Explore the role of drift monitoring in maintaining reliable AI
  decisions.
⚙️ System Architecture
The framework follows a multi-stage predictive maintenance pipeline,
from synthetic asset degradation and sensor generation to risk
prediction, maintenance decisions, governance, and evaluation.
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

    classDef data fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef model fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef human fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef output fill:#ede9fe,stroke:#7c3aed,color:#4c1d95

    class A,B,C data
    class D,E model
    class H,I human
    class K output
```
Workflow Explanation
1. Asset simulation: Generate synthetic degradation trajectories.
2. Sensor generation: Collect simulated operating and degradation
   indicators.
3. Data preparation: Prepare sensor observations for model
   training.
4. Failure prediction: Estimate the probability of failure within
   30 days.
5. Probability calibration: Improve the reliability of predicted
   probabilities.
6. Decision engine: Select appropriate maintenance actions.
7. Human oversight: Allow engineers to review selected maintenance
   decisions.
8. Drift monitoring: Monitor changes in operating conditions.
9. Performance evaluation: Compare costs, failures, interventions,
   and asset utilization.
🔬 Methodology
The research is organized into six stages.
<details>
<summary>
<strong>{=html}01 · Asset Degradation Simulation`</strong>`{=html}
</summary>
- Simulate 3,000 asset lifetimes.
- Generate synthetic degradation trajectories using a Gamma
  process.
- Model different asset operating conditions.
- Introduce degradation patterns and regime shifts.
</details>
<details>
<summary>
<strong>{=html}02 · Sensor Data Generation`</strong>`{=html}
</summary>
Generate five sensor channels representing different asset conditions:

  Sensor                Purpose
  Vibration             Detect mechanical abnormalities
Temperature           Monitor thermal conditions
Oil Debris            Identify wear and contamination
Harmonic Distortion   Observe electrical irregularities
Operating Load        Track operational stress
</details>
<details>
<summary>
<strong>{=html}03 · Failure Risk Prediction`</strong>`{=html}
</summary>
A Histogram-Based Gradient Boosting Classifier estimates the
probability of asset failure within the next 30 days.

The model learns patterns from simulated sensor observations and
degradation indicators.
</details>
<details>
<summary>
<strong>{=html}04 · Probability Calibration`</strong>`{=html}
</summary>
Isotonic Regression is applied to improve the reliability of
predicted failure probabilities.

Probability calibration helps align model confidence with observed
failure frequencies.
</details>
<details>
<summary>
<strong>{=html}05 · Maintenance Decision Strategies`</strong>`{=html}
</summary>
Five maintenance policies are compared:
1. Run-to-Failure
2. Time-Based Maintenance
3. Autonomous Predictive Maintenance
4. Human-in-the-Loop Maintenance
5. Governed Predictive Maintenance (HITL + Drift Monitor)
</details>
<details>
<summary>
<strong>{=html}06 · Performance Evaluation`</strong>`{=html}
</summary>
The strategies are evaluated using:
- Total maintenance costs
- Unplanned failures
- Scheduled interventions
- Asset-life utilization
- Human reviewer workload
- Performance under operating regime shifts
Bootstrap confidence intervals are used as part of the experimental
evaluation.
</details>
⚖️ Maintenance Strategies
The research compares five approaches to asset maintenance.
  Strategy                            Description
  Run-to-Failure                  Maintenance occurs after asset
failure.

  Time-Based                      Maintenance follows predefined
schedules.

  Autonomous Predictive           AI predictions independently guide
maintenance decisions.

  Human-in-the-Loop               Engineers review and influence
AI-based decisions.
Governed Predictive             Human oversight is combined with
drift monitoring.
This comparison investigates the balance between autonomous AI
decision-making and human engineering expertise.
📊 Key Research Findings
The controlled simulation produced the following results:
<table>
<thead>
<tr>
<th>
Research Metric
</th>
<th align="right">
Simulation Result
</th>
</tr>
</thead>
<tbody>
<tr>
<td>
Simulated asset lifetimes
</td>
<td align="right">
<strong>{=html}3,000`</strong>`{=html}
</td>
</tr>
<tr>
<td>
Predictive maintenance cost reduction vs. time-based
</td>
<td align="right">
<strong>{=html}47.9%`</strong>`{=html}
</td>
</tr>
<tr>
<td>
Additional cost reduction with HITL
</td>
<td align="right">
<strong>{=html}5.6%`</strong>`{=html}
</td>
</tr>
<tr>
<td>
Additional cost reduction under regime shift
</td>
<td align="right">
<strong>{=html}7.4%`</strong>`{=html}
</td>
</tr>
<tr>
<td>
HITL asset-life utilization
</td>
<td align="right">
<strong>{=html}91%`</strong>`{=html}
</td>
</tr>
<tr>
<td>
Autonomous asset-life utilization
</td>
<td align="right">
<strong>{=html}77%`</strong>`{=html}
</td>
</tr>
<tr>
<td>
Average engineer reviews
</td>
<td align="right">
<strong>{=html}~3.9 per asset-year`</strong>`{=html}
</td>
</tr>
</tbody>
</table>
Asset-Life Utilization
Human-in-the-Loop       91%  ██████████████████
Autonomous Maintenance  77%  ███████████████
Predictive Maintenance Cost Reduction
Predictive Maintenance vs. Time-Based Maintenance
47.9%  ████████████████████████
Key Observations
- Predictive maintenance reduced costs compared with time-based
  maintenance in the tested simulation.
- Human-in-the-loop maintenance produced additional cost savings.
- Human-assisted decisions achieved higher asset-life utilization than
  autonomous predictive maintenance.
- The effectiveness of human oversight depended on reviewer accuracy
  and response time.
- Drift monitoring did not produce measurable additional cost savings
  in the tested scenarios.
Interpretation: The reported values are outcomes of the controlled
simulation, not guarantees of performance in a real industrial
deployment.

🧪 Sensitivity Analysis
The research investigates how reviewer accuracy and response time
influence the effectiveness of human oversight.
  Parameter                           Key Finding
  Reviewer Judgment Error             Benefits disappear above
approximately 0.7 on the modeled
log scale.

  Review Response Time                Benefits disappear when response
time reaches approximately 9 days.

  Reviewer Accuracy                   More accurate human assessments
improve HITL effectiveness.
Response Speed                      Faster human assessments improve
maintenance outcomes.
Research Interpretation
Human oversight is not automatically beneficial.

Its effectiveness depends on the quality of engineering judgment and how
quickly reviewers respond to AI-generated maintenance recommendations.
🧠 Technologies & Concepts
Technology Stack
::: {align="center"}
`<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>`{=html}
`<img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>`{=html}
`<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>`{=html}
`<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>`{=html}
:::  Category                  Technologies and Concepts
  Programming               Python
Machine Learning          Scikit-learn
Prediction Model          Histogram-Based Gradient Boosting
Probability Calibration   Isotonic Regression
Simulation                Gamma Process
Evaluation                Bootstrap Confidence Intervals
AI Governance             Human-in-the-Loop Systems
Monitoring                Concept Drift Detection
Analytics                 Predictive Analytics
Core Concepts
- Predictive maintenance: Uses data and model predictions to
  inform maintenance before an asset fails.
- Human-in-the-Loop (HITL): Incorporates human expertise into an
  AI-supported decision process.
- Probability calibration: Makes predicted probabilities more
  representative of observed event frequencies.
- Concept drift: A change in the relationship between model inputs
  and outcomes over time.
- Bootstrap confidence intervals: Uses repeated resampling to
  estimate uncertainty around experimental metrics.
💡 Research Contribution
This study highlights that predictive maintenance is not merely a
machine learning problem but also an organizational decision-making
problem.

It investigates how combining:
- Autonomous AI predictions
- Human engineering expertise
- Reviewer accuracy
- Operational response time
- Governance and monitoring mechanisms
can influence maintenance efficiency and asset utilization.
🌍 Central Research Takeaway
Effective AI governance requires more than accurate predictions. It
requires timely human judgment, appropriate escalation, and reliable
decision-making processes.

The study emphasizes the importance of designing AI systems where human
expertise complements rather than simply replaces autonomous machine
learning decisions.
⚠️ Research Limitations
The findings are based on controlled synthetic simulations rather than
real-world industrial deployments.

The simulation provides a controlled environment for comparing
maintenance strategies, but its results may not fully represent the
complexity of actual clean-energy infrastructure.

Further validation using real-world asset data is necessary before
practical deployment.
🚀 Future Research Directions
- Validate the framework using real-world industrial sensor data.
- Explore more advanced predictive maintenance algorithms.
- Investigate adaptive human escalation mechanisms.
- Improve concept drift detection and response.
- Evaluate the framework across different clean-energy assets.
- Study the long-term impact of human-AI collaboration.
👩‍💻 Authors
::: {align="center"}
### Shruti Sinha & Soumya Shri

**Computer Science and Engineering**

Dronacharya College of Engineering\
Gurugram, Haryana, India
:::📄 Research Publication
Research Title

Predictive Asset Maintenance: A Governance-Aware Simulation Study of
Multi-Tiered Human Escalation for Clean-Energy Infrastructure.

Conference: ICIDS 2026

Research Areas
- Predictive Maintenance
- Artificial Intelligence
- Machine Learning
- AI Governance
- Human-in-the-Loop Systems
- Clean-Energy Infrastructure
🌱 Future Research
The next stage of this work can investigate real-world validation,
adaptive human escalation, improved drift response, and deployment
across different clean-energy assets.
::: {align="center"}
`<img src="https://capsule-render.vercel.app/api?type=waving&color=0:059669,50:0EA5E9,100:6366F1&height=140&section=footer&text=Responsible%20AI%20for%20Reliable%20Infrastructure&fontSize=19&fontColor=ffffff&animation=fadeIn" width="100%" alt="Responsible AI footer"/>`{=html}

**🌍 Building More Reliable Infrastructure Through Responsible AI**

*This repository accompanies the research study and documents its
methodology, simulation framework, experimental evaluation, and
findings.*

![Visitors](https://komarev.com/ghpvc/?username=Shrutisinha&label=Project+Visitors&color=0e75b6&style=flat)
:::
