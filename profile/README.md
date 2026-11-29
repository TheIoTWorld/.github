<!--
**theiotworldio/theiotworldio** is a ✨ _special_ ✨ repository because its `README.md` appears on the @theiotworldio GitHub profile.
Platform: https://www.theiotworld.io
-->

<div align="center">

# 🌐 The IoT World
### Enterprise Physical AI & Cyber-Physical Systems Platform

[![Platform Online](https://img.shields.io/badge/Platform-Online%20%C2%B7%2099.9%25%20SLA-06b6d4?style=for-the-badge&logo=statuspage&logoColor=white)](https://www.theiotworld.io)
[![Telemetry Scale](https://img.shields.io/badge/Daily%20Telemetry-5M%2B%20Device%20Logs-8b5cf6?style=for-the-badge&logo=apachekafka&logoColor=white)](https://www.theiotworld.io)
[![Cost Optimization](https://img.shields.io/badge/GPU%20FinOps-25--35%25%20Savings-10b981?style=for-the-badge&logo=nvidia&logoColor=white)](https://www.theiotworld.io)
[![OpenAGI Stack](https://img.shields.io/badge/Ecosystem-OpenAGI%20Stack-f97316?style=for-the-badge&logo=openai&logoColor=white)](https://go.openagistack.com/)

<br />

**[Explore Live Platform](https://www.theiotworld.io)** • **[Architecture Blueprint](https://www.theiotworld.io/architecture)** • **[Solutions & Case Studies](https://www.theiotworld.io/solutions)** • **[Developer Hub](https://www.theiotworld.io/developers)** • **[Agent MCP Manifest](https://www.theiotworld.io/mcp.json)**

---

### *Infinite Innovation: Physical AI · Robotics · Digital Twins · Embodied Intelligence*

</div>

---

## ⚡ Executive Overview

**The IoT World** ([theiotworld.io](https://www.theiotworld.io)) is an enterprise platform engineering system designed to bridge raw physical operational data from precision hardware, robotics, edge sensors, and clinical equipment with frontier reasoning models and closed-loop actuation.

Founded and architected by **Dr. Amit Puri** ([OpenAGI Stack](https://go.openagistack.com/)), the platform processes over **5 million device logs daily**, running real-time streaming pipelines, enterprise spatial and calibration RAG, parameter-efficient LLM fine-tuning (LoRA/QLoRA), and secure edge/cloud inference serving with hard multi-tenant isolation and automated compliance redaction.

---

## 📊 Platform Key Performance Indicators

| Metric | Measured Impact | Production Architecture / Enabler |
| :--- | :--- | :--- |
| **Daily Ingestion Volume** | **> 5,000,000 logs/day** | Apache Kafka tenant-partitioned topics & Apache Flink streaming |
| **Real-Time Event Inflow** | **30,000 – 60,000 events/day** | Event-driven KEDA horizontal autoscaling on Kubernetes |
| **Platform Availability** | **99.9% Uptime SLA** | Multi-AZ Kubernetes with topology spread & pod disruption budgets |
| **Ingest-to-Actuation Latency** | **< 20ms (p95)** | gRPC, MQTT gateways, and high-rate batch streaming |
| **GPU FinOps Cost Reduction** | **25% – 35% (avg. 31.4%)** | Continuous batching (PagedAttention), KEDA scale-to-zero, & NVIDIA MIG |
| **Domain Accuracy Uplift** | **+15% to +25%** | LoRA / QLoRA 4-bit NF4 parameter-efficient fine-tuning pipelines |
| **Retrieval Latency (p95)** | **< 200ms** | Hybrid dense (pgvector/ChromaDB) + BM25 with cross-encoder reranking |

---

## 🏛️ Core Platform Engineering Pillars

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                    THE IOT WORLD                                       │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 01. Cyber-Physical Ingestion  ───► 5M+ Daily Logs · Kafka · Flink · Sub-20ms Actuation │
│ 02. Spatial & Calibration RAG ───► Hybrid Retrieval · pgvector · Schematics & Runbooks │
│ 03. Physical AI Fine-Tuning   ───► LoRA / QLoRA · -65% GPU VRAM · +22% Accuracy        │
│ 04. Secure Inference Serving  ───► Ray Serve · vLLM · Istio mTLS · OPA Safety Policy   │
│ 05. GPU FinOps & Edge Compute ───► KEDA Autoscaling · Slicing (MIG) · Continuous Batch │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### 1. Multi-Tenant Physical AI Telemetry Platform
- **Throughput & Scale**: Scaled high-availability streaming pipeline ingesting 5M+ physical sensor and telemetry logs daily.
- **Strict Isolation**: Kafka topic-per-tenant partitioning with dedicated consumer groups ensuring zero cross-tenant contamination across machine fleets.
- **Stateful Processing**: Apache Flink stateful stream processing for sensorimotor enrichment, deduplication, and anomaly triggers.
- **Technologies**: `Apache Kafka` · `Apache Flink` · `Kubernetes` · `gRPC` · `MQTT` · `AWS Kinesis`

### 2. Spatial, Hardware & Calibration RAG
- **Domain Specialization**: Enterprise document intelligence and RAG engineered for hardware calibration, physical diagnostics, equipment schematics, and clinical workflows.
- **Hybrid Retrieval**: Dense vector search (SentenceTransformers + pgvector/ChromaDB) fused with BM25 lexical search via Reciprocal Rank Fusion (RRF).
- **High-Precision Reranking**: Domain-tuned cross-encoder rerankers improving answer precision by ~30% on multi-variable hardware queries.
- **Technologies**: `LangChain` · `pgvector` · `ChromaDB` · `FastAPI` · `Cross-Encoder` · `Hybrid RRF`

### 3. Physical AI & Sensorimotor Fine-Tuning Pipelines
- **Parameter Efficiency**: Production-grade LoRA (rank-16, <0.1% parameter overhead) and QLoRA 4-bit NF4 quantization reducing GPU memory requirements by 60–70%.
- **Distributed Training**: Fully Sharded Data Parallel (FSDP) sharding across 8–32 GPUs for foundation model adaptation on sensor streams.
- **Performance Uplift**: +15% to +25% improvement in physical anomaly classification, fault detection, and state estimation.
- **Technologies**: `PyTorch` · `HuggingFace PEFT` · `LoRA` · `QLoRA` · `Weights & Biases` · `MLflow` · `FSDP`

### 4. Secure Edge & Cloud Inference Architecture
- **Multi-Tenant Serving**: High-throughput inference powered by Ray Serve and vLLM on Kubernetes with hard namespace isolation.
- **Zero-Trust Network**: Istio service mesh with mTLS encryption and SPIFFE cryptographic identity across all microservices.
- **Safety Interlocks & Privacy**: Open Policy Agent (OPA) admission controllers enforcing closed-loop safety controls alongside automated Named Entity Recognition (NER) PHI/PII redaction.
- **Technologies**: `vLLM` · `Ray Serve` · `Kubernetes` · `Istio` · `OPA` · `HashiCorp Vault` · `HIPAA Compliant`

### 5. GPU FinOps & Edge Compute Optimization
- **Infrastructure Savings**: 25%–35% infrastructure cost reduction achieved through intelligent resource scheduling and GPU utilization optimization.
- **Elastic Scaling**: KEDA event-driven autoscaling down to zero on queue idle periods.
- **Throughput Maximization**: PagedAttention dynamic continuous batching and NVIDIA Multi-Instance GPU (MIG) compute slicing.
- **Technologies**: `KEDA` · `vLLM Dynamic Batching` · `NVIDIA MIG` · `Terraform` · `Prometheus & Grafana`

---

## 🔬 Model Hardware Standard (MHS) & Physical Systems

The platform formalizes the **Model Hardware Standard (MHS)** to standardize how cyber-physical devices interface with cloud reasoning backends without compromising regulatory validation or physical safety.

<div align="center">
  <img src="assets/biomed-telemetry.png" alt="Cyber-Physical Telemetry & Edge Gateway" width="85%" />
  <p><em>Figure 1: Cyber-Physical Telemetry & Edge Gateway — Real-Time Uplink to Multi-Tenant Physical AI Platform</em></p>
</div>

- **BA-HA 5000 Analyzer Digital Twin**: Real-time encrypted mTLS telemetry link streaming photometric absorbances, optical sensing, and level 1–3 quality control diagnostic flags.
- **Optical Gateway & Physical AI Interface**: Non-invasive edge integration bridging legacy industrial and clinical hardware to AI cloud services.
- **Automated QC Diagnostics Workstation**: Real-time closed-loop decision matrix comparing live photometric readings against calibration benchmarks.

<div align="center">
  <img src="assets/ai_physical_equipment_qc_checks.jpg" alt="Continuous Calibration & Diagnostic Workstation" width="85%" />
  <p><em>Figure 2: Continuous Calibration & Diagnostic Workstation — Automated Quality Control & Hardware Drift Engine</em></p>
</div>

---

## 🛠️ Developer Hub & Machine-Readable Specifications

The IoT World exposes machine-readable specifications designed for autonomous AI agents, API integrations, and developer tooling:

- **OpenAPI 3.1 JSON Specification**: [`https://www.theiotworld.io/openapi.json`](https://www.theiotworld.io/openapi.json)
- **OpenAPI 3.1 YAML Specification**: [`https://www.theiotworld.io/openapi.yaml`](https://www.theiotworld.io/openapi.yaml)
- **Model Context Protocol (MCP) Manifest**: [`https://www.theiotworld.io/mcp.json`](https://www.theiotworld.io/mcp.json)
- **Agent Instructions Guide**: [`https://www.theiotworld.io/agent-instructions.md`](https://www.theiotworld.io/agent-instructions.md)
- **LLM Context Index**: [`https://www.theiotworld.io/llms.txt`](https://www.theiotworld.io/llms.txt) • [`llms-full.txt`](https://www.theiotworld.io/llms-full.txt)

### Sample API Operations

#### 1. Ingest Telemetry (`POST /api/v1/telemetry/ingest`)
```bash
curl -X POST https://api.theiotworld.io/api/v1/telemetry/ingest \
  -H "Authorization: Bearer <AUTH_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "tenant_id": "tenant-001",
    "device_id": "baha-5000-01",
    "timestamp": "2026-08-28T08:00:00Z",
    "metrics": {
      "optical_density": 0.452,
      "reagent_level_pct": 87.5,
      "chamber_pressure_kpa": 101.3
    }
  }'
```

#### 2. Spatial & Calibration RAG Query (`POST /api/v1/rag/query`)
```bash
curl -X POST https://api.theiotworld.io/api/v1/rag/query \
  -H "Authorization: Bearer <AUTH_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "tenant_id": "tenant-001",
    "query": "Calibration tolerances for BA-HA 5000 photometer lamp drift",
    "top_k": 5
  }'
```

---

## 👨‍💼 Leadership & Ecosystem

<div align="center">

**Founder & Chief Architect**: **Dr. Amit Puri**  
Founder, [OpenAGI Stack](https://go.openagistack.com/) • [Personal Site](https://amitpuri.com) • [LinkedIn](http://go.amitpuri.com/linkedin)

[![Dev.to Badge](https://img.shields.io/badge/dev.to-0A0A0A?style=flat-square&logo=devdotto&logoColor=white)](https://go.amitpuri.com/dev.to)
[![Medium Badge](https://img.shields.io/badge/Medium-12100E?style=flat-square&logo=medium&logoColor=white)](https://go.amitpuri.com/medium)
[![Kaggle Badge](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=Kaggle&logoColor=white)](https://go.amitpuri.com/kaggle)
[![Hugging Face Badge](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://go.amitpuri.com/hf)
[![LinkedIn Badge](https://img.shields.io/badge/-LinkedIn-0e76a8?style=flat-square&logo=Linkedin&logoColor=white)](https://go.amitpuri.com/linkedin)
[![Credly](https://img.shields.io/static/v1?style=flat-square&message=Credly&color=FF6B00&logo=Credly&logoColor=FFFFFF&label=)](https://go.amitpuri.com/badges)

</div>

---

<div align="center">

[![Book advisory session today](https://amitpuri.github.io/artifacts/images/header-brand-wide.gif)](https://bit.ly/topmate-ap)

<br />

</div>
---

## 🛠️ Modern Engineering: How We Do It

*A deep dive into the engineering practices and technical standards that power our AI development lifecycle—engineered for transparency, velocity, and optimized Total Cost of Ownership (TCO).*

<br/>

### 1. 🤖 AI-Blended Development & Forward Deployed Engineering
*Human-AI pair programming at scale and client-embedded delivery.*

<div align="center">

[![AI-Blended & Forward Deployed Engineering](assets/banner-1.png)](https://go.openagi.codes)

</div>

- **Spec-to-Code Technical Coaching**: Reimagining software creation from manual typing to active technical coaching. AI agents generate blueprints and pull requests while human architects guide high-level intent and verify boundaries.
- **Forward Deployed Immersion (FDE)**: Eliminating the enterprise "lost in translation" gap by embedding directly within business operations to uncover informal workflows and prototype solutions in rapid, real-time loops.
- **Velocity Without Regression**: Doubling implementation velocity while maintaining zero regressions on core business logic through spec-driven analysis.

---

### 2. 🏗️ Platform Engineering & Shift-Left Quality
*Golden paths to production and moving verification upstream.*

<div align="center">

[![Platform Engineering & Shift-Left](assets/banner-2.png)](https://go.openagi.codes)

</div>

- **Self-Service Golden Paths**: Pre-vetted, secure, automated routes to production that eliminate developer toil and cognitive load—provisioning compliant infrastructure and CI/CD pipelines in minutes.
- **Guardrails Over Gates**: Replacing slow manual approval checkpoints with deterministic, automated guardrails that prevent non-compliant architectures from ever building.
- **Shift-Left Quality at Source**: Catching defects in the local IDE with automated static analysis, security scanning, and architectural linting before a PR is opened.

---

### 3. 🛡️ Shift-Right Resilience, Observability & API-First Mesh
*Real-world validation, high-definition telemetry, and contract-driven agent coordination.*

<div align="center">

[![Shift-Right, ODD & API-First Mesh](assets/banner-3.png)](https://go.openagi.codes)

</div>

- **Shift-Right & Semantic Validation**: Canary rollouts, chaos engineering, and continuous telemetry in production to detect real-world model drift, semantic misalignment, and edge-case failures.
- **Observability-Driven Development (ODD)**: Developing for debugging. High-definition logging, metrics, and distributed tracing that explain *why* multi-agent interactions behave the way they do, minimizing MTTR.
- **API-First Agent Mesh**: Contracts before code. Formal OpenAPI and schema specifications decoupling services and allowing specialized AI agents to interact with predictable interoperability.

---

<sub>© 2026 The IoT World · Enterprise Physical AI Platform Engineering. All rights reserved.</sub>

</div>
