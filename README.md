# FaaS eBPF Latency Prediction & Chaos Benchmarking

An automated Kubernetes experimental framework for collecting kernel-level eBPF telemetry, running controlled chaos engineering experiments, and predicting $P_{95}$ tail latency in serverless (FaaS) environments using Machine Learning.

*Developed as a thesis project at Budapest University of Technology and Economics (BME VIK).*

## Overview

Serverless (FaaS) platforms offer high elasticity, but predicting tail latency under load and infrastructure anomalies remains challenging due to reverse proxies, autoscaling inertia, CPU throttling (CFS), and noisy-neighbor effects. 

This repository contains the complete experimental pipeline that compares a **Fission (NewDeploy)** serverless setup against a **native Kubernetes Deployment** control group (`native-fib`) under identical hardware and resource constraints (`requests: 100m`, `limits: 500m`).

## Architecture & Tech Stack

* **Cluster:** Single-node Kubernetes via **Kind** (Docker Desktop Linux VM)
* **Serverless & Control Group:** **Fission** (`NewDeploy`, 3–5 replicas via HPA) vs. **Native Kubernetes** (`ClusterIP`, fixed 3 replicas)
* **Workload:** Deterministic, CPU-bound Python workload (recursive 30th Fibonacci)
* **Telemetry (3-tier fusion):**
  * **Network (L7):** **Cilium CNI (eBPF)** + **Hubble** (`RESPONSE` events, nanosecond `latency_ns`)
  * **Pod-level:** Kubernetes `metrics-server` (CPU & memory utilization)
  * **Host-level:** Custom host monitor (`mac_monitor.sh`) tracking CPU, free RAM, and thermal state
* **Load & Chaos Injection:** `hey` HTTP load generator ($C \in \{1, 2, 3, 5, 10, 25, 50\}$), **Chaos Mesh** (network delay, jitter, packet loss, pod failure), and `stress-ng` (host CPU stress)
* **Machine Learning:** Python (`scikit-learn`, `xgboost`, `pandas`)

## Experimental Matrix

* **34 unique scenarios** across both platforms (14 baseline load levels + 20 chaos scenarios at $C = 5$)
* **8 independent repetitions** per scenario (**272 total runs**, 120s each)
* Orchestrated via a deterministic state-machine (`run_experiment.py`, `chaos_ctl.py`) with automated preflight checks and cooldown windows to prevent phantom resources and thermal throttling.

## Data Fusion & Modeling

1. **Windowing:** Asynchronous Hubble L7 events and discrete pod/host metrics are fused into **5-second non-overlapping time windows** (`build_dataset.py`).
2. **Target Variable:** Natural log of the 95th percentile HTTP response latency, $\ln(\texttt{lat\_p95})$.
3. **Feature Engineering:** Causal, within-run lagged (`lag1`, `lag2`) and 3-window rolling average (`roll3`) features. Closed-loop throughput metrics (`rps_obs`, `n_resp`) and chaos labels are strictly excluded to prevent target leakage.
4. **Validation:** Grouped cross-validation (`GroupKFold` by `run_id`) to ensure zero temporal leakage between train and test splits.
5. **Models Evaluated:** Naive Baseline, Ridge Regression, Random Forest, and XGBoost.

## Repository Structure

```text
----
```

## Quick Start

1. **Provision the cluster:**
   Create the Kind cluster with default CNI disabled, then install Cilium (with Hubble enabled), `metrics-server`, Fission, and Chaos Mesh using the manifests in `manifests/`.
2. **Run experiments:**
   ```bash
   python3 orchestrator/run_experiment.py
   ```
3. **Build the ML dataset:**
   ```bash
   python3 pipeline/build_dataset.py
   ```
4. **Train & evaluate models:**
   Run the scripts/notebooks in `ml/` to reproduce the `GroupKFold` results and ablation study.
