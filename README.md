# Blockchain-Based Control Layer Security for Multi-Domain SDN

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Academic Project](https://img.shields.io/badge/Status-PhD_Research-blue)]()

## 📌Overview
This repository contains the simulation environment, smart contracts, and evaluation scripts for a novel blockchain-based security framework designed for Software-Defined Networks (SDN). 

This work is a core component of ongoing PhD research focusing on **Blockchain-Based Security Solutions for Software-Defined Networks**, with a primary emphasis on securing the logically centralized **SDN Control Layer** against internal and external adversarial threats (e.g., controller hijacking, flow-rule tampering).

## Key Contributions & Features
Traditional SDN defense mechanisms rely on static cryptographic authorizations or flat consensus models, which introduce severe performance bottlenecks and fail to monitor real-time operational integrity. This framework introduces:

* **Hierarchical Optimized PBFT (HOPBFT):** A two-layer consensus mechanism combining intra-domain leader selection (Raft) with inter-domain Byzantine agreement (PBFT) to maintain strictly linear ($O(N)$) communication overhead.
* **Dual-Phase Controller Authentication:** A trust-aware mechanism that bypasses global consensus for verified, rejoining nodes, reducing authentication latency by up to 75%.
* **Dynamic Trust Management:** A decentralized smart contract system that continuously evaluates controller behavior, applying mathematical rewards and penalties ($\Delta$ Score) based on real-time flow validation.
* **Automated Hijack Mitigation:** A deviation-based anomaly detection model that identifies malicious flow injections, achieving 96.78% detection accuracy and automatically quarantining compromised controllers in under 1.2 seconds.

## Architecture & Technologies
The framework operates on a simulated multi-domain SDN environment integrated with a distributed ledger:
* **Network Emulation:** Mininet
* **SDN Controllers:** [Insert Controller Type, e.g., Ryu / ONOS / OpenDaylight]
* **Blockchain Infrastructure:** Hyperledger Fabric
* **Consensus Protocols:** Raft (Local) + PBFT (Global)

## Empirical Performance Highlights
Extensive benchmarking demonstrates that this framework provides robust security without throttling network agility:
* **Throughput Resilience:** Rapid self-healing restores network throughput to 980 Mbps post-attack.
* **Resource Efficiency:** Consumes only 56.5% of controller CPU capacity even under severe stress tests of 1,000 Transactions Per Second (TPS).
* **Communication Optimization:** Reduces control plane message exchanges by 78% compared to baseline blockchain-SDN models.

## Repository Structure
* `/mininet-topology/` - Scripts for generating the multi-domain SDN topology.
* `/smart-contracts/` - Hyperledger Fabric chaincode for the Dynamic Trust Model and Authentication Ledger.
* `/controller-logic/` - Customized controller modules for behavioral profiling and hijack detection.
* `/evaluation/` - Data parsing scripts used to generate latency, CPU utilization, and throughput metrics.

## Academic Context
This repository represents partial fulfillment of a PhD thesis in Computer Science. The methodologies and algorithms contained herein have been submitted for peer review in top-tier academic journals. 

*Note: The datasets utilized for empirical evaluation are generated dynamically during simulation and are embedded directly within the published findings. Raw simulation logs are available upon reasonable request for academic verification.*
