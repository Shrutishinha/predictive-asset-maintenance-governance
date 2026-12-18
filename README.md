
# Predictive Asset Maintenance: A Governance-Aware AI Simulation

An AI-driven predictive maintenance framework that explores how autonomous machine learning systems and human engineers can collaborate to improve maintenance decisions in clean-energy infrastructure.

## 📌 Research Overview

This research investigates whether introducing a human-in-the-loop (HITL) governance layer into AI-based predictive maintenance can improve operational efficiency, reduce maintenance costs, and increase asset utilization.

The study uses a controlled simulation of 3,000 asset lifetimes, incorporating degradation patterns, sensor observations, operating conditions, and regime shifts.

**Research Focus:** Predictive Maintenance | Machine Learning | AI Governance | Human-in-the-Loop Systems | Clean Energy Infrastructure

## 🎯 Objectives

- Develop a machine learning-based predictive maintenance model.
- Estimate the probability of asset failure within the next 30 days.
- Compare autonomous and human-assisted maintenance strategies.
- Evaluate the impact of human decision-making on maintenance costs.
- Analyze how operating regime shifts affect model performance.
- Investigate the effectiveness of drift monitoring and governance mechanisms.

## ⚙️ Methodology

The proposed framework consists of the following stages:

1. **Asset Degradation Simulation:** Generate synthetic asset degradation trajectories using a Gamma process.
2. **Sensor Data Generation:** Simulate five sensor channels, including vibration, temperature, oil debris, harmonic distortion, and operating load.
3. **Failure Risk Prediction:** Use a Histogram-Based Gradient Boosting Classifier to predict failure risk.
4. **Probability Calibration:** Apply isotonic regression to improve the reliability of predicted probabilities.
5. **Decision-Making:** Compare five maintenance policies:
   - Run-to-Failure
   - Time-Based Maintenance
   - Autonomous Predictive Maintenance
   - Human-in-the-Loop Maintenance
   - Governed Predictive Maintenance (HITL + Drift Monitor)
6. **Performance Evaluation:** Compare maintenance costs, unplanned failures, scheduled interventions, asset-life utilization, and reviewer workload.

## 🧠 Technologies & Concepts

- Python
- Machine Learning
- Scikit-learn
- Histogram-Based Gradient Boosting
- Isotonic Regression
- Gamma Process Simulation
- Bootstrap Confidence Intervals
- Predictive Analytics
- Human-in-the-Loop AI
- Concept Drift Monitoring

## 📊 Key Findings

The simulation produced the following results:

| Metric | Result |
|---|---:|
| Simulated asset lifetimes | 3,000 |
| Predictive maintenance cost reduction vs. time-based | 47.9% |
| Additional cost reduction with HITL | 5.6% |
| Additional cost reduction under regime shift | 7.4% |
| Asset life utilized | 91% (HITL) |
| Autonomous asset life utilization | 77% |
| Average engineer reviews | ~3.9 per asset-year |

The findings indicate that human intervention can improve maintenance decisions when engineers provide accurate and timely assessments.

The drift monitor did not produce measurable additional cost savings in the tested scenarios.

## 🔍 Sensitivity Analysis

The research also evaluates how reviewer accuracy and response time influence the effectiveness of human oversight.

- Human review benefits disappear when reviewer judgment error exceeds approximately 0.7 on the modeled log scale.
- The benefit disappears when review response time reaches approximately 9 days.
- Faster and more accurate human assessments improve the effectiveness of the governance layer.

## 💡 Research Contribution

This study highlights that predictive maintenance is not only a machine learning problem but also an organizational decision-making problem.

It demonstrates the importance of balancing autonomous AI decisions with human expertise, reviewer capabilities, operational response times, and governance mechanisms.

**Note:** The findings are based on controlled synthetic simulations and require validation using real-world asset data before practical deployment.

## 👩‍💻 Authors

**Shruti Sinha** and **Soumya Shri**

Computer Science and Engineering  
Dronacharya College of Engineering, Gurugram, Haryana, India

## 📄 Research Publication

**Title:** Predictive Asset Maintenance: A Governance-Aware Simulation Study of Multi-Tiered Human Escalation for Clean-Energy Infrastructure.

**Conference:** ICIDS 2026

---

*This repository accompanies the research study and is intended to document its methodology, simulation framework, experimental evaluation, and findings.*
