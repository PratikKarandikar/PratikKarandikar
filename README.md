# Pratik Karandikar — DevSecOps & Cloud Infrastructure Portfolio

[![Live Portfolio](https://img.shields.io/badge/Live_Portfolio-pratikkarandikar.github.io-10b981?style=for-the-badge&logo=githubpages&logoColor=white)](https://pratikkarandikar.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Pratik_Karandikar-0ea5e9?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pratikkarandikar)
[![Certifications](https://img.shields.io/badge/Credentials-CCNA_%7C_AWS_SAA_(In_Progress)_%7C_CKA_(Lab_Track)-f59e0b?style=for-the-badge)](#certifications--lab-roadmap)

> **NDA & Security Notice:** All architecture blueprints, CI/CD templates, and SRE postmortems in this repository are strictly sanitized. Employer infrastructure identifiers, IP addresses, credentials, and proprietary business logic have been stripped and replaced with generic, reusable patterns.

---

## Executive Impact Summary

Sole DevOps/DevSecOps owner transitioning multi-tenant SaaS infrastructure across **AWS** and **on-premises Kubernetes** from manual operations to policy-gated automation aligned with **NIST SSDF (SP 800-218)** and **SLSA v1.2**.

| Domain | Engineering Intervention | Quantifiable Outcome |
| :--- | :--- | :--- |
| **CI/CD Velocity** | BuildKit registry layer caching, lockfile-pinned multi-stage Dockerfiles & weekly auto-refreshing base-image mirror across 16 pipelines | **95% faster backend builds** (`18m → 49s`); **65% faster frontend builds** (`17.5m → 6.2m`) |
| **Hybrid Cloud FinOps** | Dual AWS Site-to-Site IPsec VPNs (4 tunnels, `/32` static routes) + private SCRAM-only Kafka 4.x listener replacing NAT Gateway egress | **~90% lower path cost** vs. Transit Gateway across **~5 TB/month** telemetry stream |
| **Cloud Rationalization** | 46-resource AWS ownership audit, 7-day zero-traffic verification & snapshot guardrails | **25–40% monthly spend identified as reducible**; **480 action-less alarms** & **81% registry bloat** purged |
| **DevSecOps Gates** | Blocking SAST, secret, container, Dockerfile & manifest gates + ephemeral PostgreSQL schema-drift checks | **0 standing exceptions** across ~20 DEV/UAT/PROD pipelines; automated CycloneDX SBOM generation |
| **Kubernetes & Mesh** | Shared Istio Gateway consolidation (15 hosts) & no-surge rollouts (`maxSurge: 0`) on CPU-constrained nodes (`94–98%` requests) | **Zero HTTP/2 coalescing 404s**; unblocked deployments with zero emergency hardware spend |

---

## Hybrid AWS-to-On-Premises Telemetry Architecture

```mermaid

flowchart TB
    %% 1. Shift-Left CI/CD & Schema-Drift Control Plane
    subgraph CICD["1. Shift-Left DevSecOps & Schema-Drift Control Plane"]
        direction LR
        DEV["Developer Commit"] --> JEN["Jenkins / GitLab Gate<br/>(Jenkinsfile.devsecops-gate)"]
        JEN --> SAST["SAST, Secret & Ephemeral<br/>PG17 Schema-Drift Gate"]
        SAST --> BUILD["Multi-Stage Build<br/>(Dockerfile.multi-stage-python)"]
        BUILD --> IMG["Trivy CVE, SHA Tag &<br/>Rootless Policy Check"]
        IMG -->|Pass Gate| REG["Private Container Registry"]
        IMG -.->|Fail Build| DEV
        TF["Terraform & Ansible<br/>(IaC & OS Hardening)"]
    end

    %% 2. Hardened Cloud Runtime & SRE Guardrails (AWS EKS)
    subgraph AWS["2. AWS Cloud (EKS Telemetry VPC & Self-Healing Ingress)"]
        direction TB
        subgraph K8S["Hardened Kubernetes Runtime"]
            direction LR
            ISTIO["Consolidated Shared Istio Gateway<br/>(Host-Scoped • HTTP/2 Coalescing Fix)"] --> POD["Isolated App Pods<br/>(Least-Privilege RBAC)"]
            NP["Zero-Trust NetworkPolicy<br/>(network-policy-hardening.yaml)"] -.-> POD
            SMOKE["75s Post-Deploy Smoke Test<br/>(Auto kubectl rollout undo)"] -.-> POD
        end
        VGW["Virtual Private Gateway<br/>(Static /32 Routes • HA)"]
        CW["CloudWatch & Splunk<br/>(Per-Tunnel Metrics & Rationalized Alerts)"]
        POD --> VGW
        POD -.-> CW
    end

    %% 3. FinOps Hybrid Connectivity
    subgraph VPN["3. FinOps Hybrid Backbone (~90% Egress Savings • 4 IPsec Tunnels)"]
        direction LR
        T1["Tunnel 1 (AES-256 • Equal Metric)"]
        T2["Tunnel 2 (AES-256 • Equal Metric)"]
    end

    %% 4. On-Premises / Private Cloud Data Plane
    subgraph ONPREM["4. Colocation / Private Cloud Data Plane"]
        direction LR
        FW["Next-Gen Firewall<br/>(Unified Zone • Symmetric Return)"]
        KAFKA["Apache Kafka 4.x (KRaft)<br/>TLS 1.3 + SASL/SCRAM-SHA-512"]
        KUI["Kafka UI<br/>(Microsoft Entra ID OIDC SSO)"]
        FW --> KAFKA
        KUI --> KAFKA
    end

    %% Cross-Plane Connections
    REG ==> POD
    TF -.->|Provision & Harden| AWS
    TF -.->|Provision & Harden| ONPREM
    VGW === T1 === FW
    VGW === T2 === FW

    %% GitHub Dark/Light Theme Friendly Styling
    classDef plane fill:#0d1117,stroke:#30363d,stroke-width:1.5px,color:#e6edf3
    classDef security fill:#161b22,stroke:#2ea043,stroke-width:1.5px,color:#e6edf3
    classDef network fill:#161b22,stroke:#58a6ff,stroke-width:1.5px,color:#e6edf3
    classDef sre fill:#161b22,stroke:#d29922,stroke-width:1.5px,color:#e6edf3

    class CICD,AWS,VPN,ONPREM,K8S plane
    class JEN,SAST,BUILD,IMG,NP,FW,KAFKA security
    class VGW,T1,T2,ISTIO network

    class SMOKE,
    CW sre

```

---

## Repository Structure

```text
├── README.md                            # Architecture overview, FinOps metrics & RCA index
├── index.html                           # Interactive Agentic Build Desk portfolio (GitHub Pages)
├── Jenkinsfile.devsecops-gate           # Sanitized zero-exception CI/CD pipeline with auto-rollback
├── Dockerfile.multi-stage-python        # Lockfile-pinned, non-root Python ASGI container template
└── network-policy-hardening.yaml        # Default-deny + namespace/pod-scoped Kubernetes NetworkPolicies
```

---

## Featured SRE Incident Postmortems (RCAs)

1. **Asymmetric IPsec VPN Return-Path Drop:** Diagnosed intermittent 10-minute packet timeouts across 4 active VPN tunnels using per-tunnel CloudWatch metrics (`TunnelDataOut` vs. `TunnelDataIn`) and `tcpdump`. Resolved unequal firewall static route administrative distances (`10` vs. `15`) and standardized symmetric return routing.
2. **Chrome-Only HTTP 404s Behind Istio (HTTP/2 Coalescing):** Traced browser-specific 404s to multiple per-app Istio Gateways sharing one IP and wildcard TLS certificate. Consolidated 15 non-prod hosts onto a single shared Gateway and enforced a `kube-linter` policy prohibiting app-level Gateway manifests.
3. **Schema-Drift 422 Outage & SHA-Mismatch Rollback Trap:** Restored production availability via `kubectl rollout undo --to-revision=N` after a migration mismatch, then built an ephemeral PostgreSQL 17 schema-drift CI gate, registry tag validation, and a 75-second post-deploy smoke test with automatic revision rollback.

---

## Certifications & Lab Roadmap

- **Cisco Certified Network Associate (CCNA):** Active — Enterprise Routing, Switching, IPsec VPNs & Perimeter Firewalls
- **AWS Certified Solutions Architect – Associate (SAA-C03):** Scheduled Dec 2026 — Multi-VPC, IAM, HA & FinOps Architecture
- **Certified Kubernetes Administrator (CKA):** Active 12-Drill Lab Track — `etcd` snapshot/restore, `kubeadm` cluster upgrades, TLS certificate rotation & `NetworkPolicy` enforcement
