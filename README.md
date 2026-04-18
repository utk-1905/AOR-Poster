#  Queueing Theory in Internet Packet Transmission & Routers

---

##  Overview

A concise Applied Operational Research (AOR) project demonstrating how **queueing theory models (M/M/1 & M/M/1/K)** optimize packet transmission in network routers.

Focus:

* Packet flow modeling
* Congestion analysis
* Performance optimization using analytical methods

---

##  Objectives

* Model packet transmission using **M/M/1 & M/M/1/K queues**
* Analyze system performance under varying traffic loads
* Provide **threshold-based router intervention strategies**

---

##  Dataset / System Parameters

(No dataset — analytical model)

* **λ (Arrival Rate):** Poisson distributed
* **μ (Service Rate):** Exponential distribution
* **ρ = λ/μ:** Traffic intensity
* **K:** Buffer capacity (finite queue model)

Example:
λ = 80 pkt/s, μ = 100 pkt/s → ρ = 0.8

---

##  Methodology

1. Define system inputs (λ, μ, K, ρ)
2. Select queue model (M/M/1 or M/M/1/K)
3. Apply assumptions (Poisson arrivals, exponential service, FCFS)
4. Perform mathematical modeling (birth-death process)
5. Compute performance metrics
6. Analyze system behavior & optimize

---

##  Results

Key performance metrics:

* **Queue Length (Lq)** = ρ² / (1 − ρ)
* **System Length (L)** = ρ / (1 − ρ)
* **Waiting Time (Wq)** = ρ / (μ − λ)
* **Utilization (ρ)** = λ / μ

 Insight:

> System delay increases exponentially as ρ → 1

---

## Insights & Interventions

### Router Strategies:

* **High Load (ρ > 0.9):** Packet drop (RED, ECN)
* **Medium Load (0.7–0.9):** WFQ, priority scheduling, traffic shaping
* **Low Load (ρ < 0.7):** FIFO, monitoring

---

## Tech Stack

* Python (Matplotlib, NumPy)
* Queueing Theory Models (M/M/1, M/M/1/K)
* Data Visualization (Analytical Graphs)

---

## Project Structure

```
├── diagrams/
│   ├── methodology_pipeline.png
│   ├── queue_system_router.png
│   ├── delay_vs_traffic_intensity.png
│   ├── queue_length_vs_traffic_intensity.png
│   └── congestion_control_strategies.png
├── notebooks/
│   └── visualization_code.ipynb
├── poster/
│   └── AOR_Queueing_Theory_Poster.pdf
└── README.md
```

---

## Team

**Course:** B.Tech [AI & ML] — Semester 6

* Utkarsh Sharma (202307020109)
* Vedant Thakkar (202307020125)
* Saumyya Dalal (202307020104)
* Shaurya Agarwal (202307020110)
* Tirthraj Parmar (202307020157)
* Kirtan Shah (202307020055)
* Manthan Solanki (202307020153)

---

## Conclusion

* Queueing theory provides a **scalable analytical framework**
* M/M/1 → ideal baseline, M/M/1/K → realistic model
* Metrics (Lq, Wq, ρ) guide **network design & capacity planning**
* Enables **proactive congestion control**, not reactive fixes

---
