# Pratik Karandikar — DevSecOps & Cloud Infrastructure Portfolio

[![Live Portfolio](https://img.shields.io/badge/Live_Portfolio-pratikkarandikar.github.io-2ea043?style=for-the-badge&logo=githubpages&logoColor=white)](https://pratikkarandikar.github.io) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pratik-karandikar) [![Certifications](https://img.shields.io/badge/Credly-Verified_Badges-FF6B00?style=for-the-badge&logo=credly&logoColor=white)](https://www.credly.com/users/pratik-karandikar)

> **NDA & Security Notice:** All architecture blueprints, CI/CD templates, and SRE postmortems in this repository are strictly sanitized. Employer infrastructure identifiers, IP addresses, credentials, and proprietary business logic have been stripped and replaced with generic, reusable patterns.

## Executive Impact Summary

Sole DevOps/DevSecOps owner transitioning multi-tenant SaaS infrastructure across **AWS** and **on-premises Kubernetes** from manual operations to policy-gated automation aligned with **NIST SSDF (SP 800-218)** and **SLSA v1.2**.

| Domain | Engineering Intervention | Quantifiable Outcome |
| :--- | :--- | :--- |
| **CI/CD Velocity** | BuildKit registry layer caching, lockfile-pinned multi-stage Dockerfiles & weekly auto-refreshing base-image mirror across 16 pipelines | **95% faster backend builds** (`18m → 49s`); **65% faster frontend builds** (`17.5m → 6.2m`) |
| **Hybrid Cloud FinOps** | Dual AWS Site-to-Site IPsec VPNs (4 equal-metric tunnels, `/32` static routes) + private SCRAM-only Kafka 4.x listener replacing NAT Gateway egress | **~90% lower path cost** vs. Transit Gateway across **~5 TB/month** telemetry stream |
| **Cloud Rationalization** | 46-resource AWS ownership audit, 7-day zero-traffic verification & snapshot guardrails | **25–40% monthly spend identified as reducible**; **480 action-less alarms** & **81% registry bloat** purged |
| **DevSecOps & Drift Gates** | Blocking SAST, secret, Trivy CVE, rootless container & ephemeral PG17 schema-drift gates + 75s post-deploy auto-rollback | **0 standing exceptions** across ~20 DEV/UAT/PROD pipelines; automated CycloneDX SBOM generation |
| **Kubernetes & Mesh** | Consolidated Shared Istio Gateway (15 hosts), Zero-Trust NetworkPolicies & no-surge rollouts (`maxSurge: 0`) on CPU-constrained nodes | **Zero HTTP/2 coalescing 404s**; unblocked deployments with zero emergency hardware spend |

---

## End-to-End DevSecOps & Hybrid Cloud Architecture

```mermaid
flowchart LR
    %% 1. CI/CD & DevSecOps
    subgraph CICD["1. DevSecOps Gate"]
        DEV["Commit"] --> GATE["Jenkins / GitLab<br/>(SAST • PG17 Drift)"]
        GATE --> IMG["Multi-Stage Build<br/>(Trivy • Rootless)"]
        IMG -->|Pass| REG["Private Registry"]
        IMG -.->|Fail| DEV
    end

    %% 2. Cloud Runtime (EKS)
    subgraph AWS["2. AWS EKS Runtime"]
        ISTIO["Shared Istio GW<br/>(HTTP/2 Fix)"] --> POD["Hardened Pods<br/>(Zero-Trust NP)"]
        SMOKE["75s Smoke Test<br/>(Auto-Rollback)"] -.-> POD
        POD --> VGW["AWS VGW<br/>(/32 Static HA)"]
        POD -.-> CW["CloudWatch &<br/>Splunk Alerts"]
    end

    %% 3. FinOps VPN
    subgraph VPN["3. FinOps Backbone (~90% Savings)"]
        T1["IPsec Tunnels 1–4<br/>(AES-256 • Equal Metric)"]
    end

    %% 4. On-Premises Data Plane
    subgraph ONPREM["4. Private Cloud Data Plane"]
        FW["NGFW<br/>(Unified Zone)"] --> KAFKA["Kafka 4.x (KRaft)<br/>TLS 1.3 + SCRAM"]
        KUI["Kafka UI<br/>(Entra OIDC)"] --> KAFKA
    end

    %% Cross-Plane Links
    REG ==> POD
    VGW === T1 === FW

    %% GitHub Theme Styling
    classDef plane fill:#0d1117,stroke:#30363d,stroke-width:1.5px,color:#e6edf3
    classDef sec fill:#161b22,stroke:#2ea043,stroke-width:1.5px,color:#e6edf3
    classDef net fill:#161b22,stroke:#58a6ff,stroke-width:1.5px,color:#e6edf3
    classDef sre fill:#161b22,stroke:#d29922,stroke-width:1.5px,color:#e6edf3

    class CICD,AWS,VPN,ONPREM plane
    class GATE,IMG,POD,FW,KAFKA sec
    class ISTIO,VGW,T1 net
    class SMOKE,CW sre
```

> **Architecture-to-Code Map:** **Stage 1 (`DevSecOps Gate`)** is enforced by [`Jenkinsfile.devsecops-gate`](./Jenkinsfile.devsecops-gate) and [`Dockerfile.multi-stage-python`](./Dockerfile.multi-stage-python); **Stage 2 (`Hardened Pods`)** is governed by [`network-policy-hardening.yaml`](./network-policy-hardening.yaml).

---

## Repository Structure

```text
├── README.md                            # End-to-end architecture, FinOps metrics & SRE RCA index
├── index.html                           # Interactive Agentic Build Desk portfolio (GitHub Pages)
├── Jenkinsfile.devsecops-gate           # Sanitized zero-exception CI/CD pipeline with PG17 drift gate & 75s auto-rollback
├── Dockerfile.multi-stage-python        # Lockfile-pinned, non-root Python ASGI container template
└── network-policy-hardening.yaml        # Default-deny + namespace/pod-scoped Kubernetes NetworkPolicies
```

---

## Featured SRE Incident Postmortems (RCAs)

1. **Asymmetric IPsec VPN Return-Path Drop (`Stage 3 → 4`):** Diagnosed intermittent 10-minute packet timeouts across 4 active VPN tunnels using per-tunnel CloudWatch metrics (`TunnelDataOut` vs. `TunnelDataIn`) and `tcpdump`. Resolved unequal firewall static route administrative distances (`10` vs. `15`) and standardized symmetric return routing inside a unified NGFW zone.
2. **Chrome-Only HTTP 404s Behind Istio (`Stage 2 — Shared Istio GW`):** Traced browser-specific `404`s (HTTP/2 connection coalescing) to multiple per-app Istio Gateways sharing one IP and wildcard TLS certificate. Consolidated 15 non-prod hosts onto a single shared Gateway and enforced a `kube-linter` policy prohibiting app-level Gateway manifests.
3. **Schema-Drift 422 Outage & SHA-Mismatch Rollback Trap (`Stage 1 & 2 — PG17 Drift & 75s Smoke Test`):** Restored production availability via `kubectl rollout undo --to-revision=N` after a migration mismatch, then built an ephemeral PostgreSQL 17 schema-drift CI gate, registry SHA tag validation, and a 75-second post-deploy smoke test with automatic revision rollback.

---

## Certifications & Lab Roadmap

- **Cisco Certified Network Associate (CCNA):** Active — Enterprise Routing, Switching, IPsec VPNs & Perimeter Firewalls
- **AWS Certified Solutions Architect – Associate (SAA-C03):** Scheduled Dec 2026 — Multi-VPC, IAM, HA & FinOps Architecture
- **Certified Kubernetes Administrator (CKA):** Active 12-Drill Lab Track — `etcd` snapshot/restore, `kubeadm` cluster upgrades, TLS certificate rotation & NetworkPolicy enforcement
