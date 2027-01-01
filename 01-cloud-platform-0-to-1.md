# 01. 0-to-1 Cloud Platform: What to Build First vs. What to Defer

> **Target Audience:** Solutions Architects, Infrastructure Leads, and Platform Engineering teams building a greenfield enterprise cloud foundation—particularly in regulated sectors (Financial Services, Public Sector, Large Enterprise).  
> **Scope:** Vendor-neutral patterns mapped across AWS, Microsoft Azure, and hybrid enterprise environments.

---

## Executive Summary

When enterprises build their first cloud platform from scratch, most delays and budget overruns do not come from technical impossibility. They come from **sequencing errors**.

Teams routinely spend six months building Day-2 optimizations—like multi-region active-active failover, service meshes, or bespoke Internal Developer Platforms (IDPs)—while neglecting Day-1 irreversible foundations like non-overlapping IP addressing, account isolation, and audit log immutability.

The core principle of 0-to-1 cloud architecture is simple:

**Lock down decisions that are expensive to reverse. Defer decisions that scale incrementally.**

---

## The Architectural Litmus Test: Irreversible vs. Reversible

Before approving any Day-1 platform component, run it through a two-question gate:

1. **Blast Radius of Change:** If we get this wrong today, will fixing it in 18 months require migrating production workloads, re-IPing networks, or failing a regulatory audit?
   - **Yes → Build on Day 1.** (e.g., Account/Subscription hierarchy, CIDR blocks, Identity federation, Audit trails).
2. **Demand Validation:** Does our current workload count, team maturity, or SLA actually require this capability in the next 6 months?
   - **No → Defer to Day 2** and document the trigger condition in an Architecture Decision Record (ADR).

---

## Evolution Blueprint: Phase 1 (Day 1) vs. Phase 2 (Scale)

GitHub natively renders the phased progression below—notice how Phase 1 establishes strict governance and network boundaries without introducing operational drag.

```mermaid
flowchart LR
    subgraph P1["Phase 1: Minimum Viable Landing Zone (Weeks 1-6)"]
        direction TB
        ID["Identity & Access<br/>SSO/IdP + Break-Glass + RBAC"]
        ORG["Hierarchy & Guardrails<br/>OUs / Management Groups<br/>SCPs / Azure Policies"]
        NET["Core Network Skeleton<br/>Non-Overlapping IPAM<br/>Hub-and-Spoke + Central Egress"]
        OBS["Audit & FinOps Baseline<br/>Immutable Logs + Tagging<br/>Budget Threshold Alerts"]
        IAC["Baseline IaC<br/>Git-backed Terraform / Bicep"]
    end

    subgraph GATE["Scale Trigger Gate"]
        direction TB
        G1{"Workloads > 15?<br/>Strict Multi-Region SLA?<br/>Platform Team > 5?"}
    end

    subgraph P2["Phase 2: Scale & Optimization (Months 6-18+)"]
        direction TB
        DR["Multi-Region Active-Active<br/>& Automated Chaos/DR Drills"]
        K8S["Enterprise Kubernetes<br/>& Service Mesh (Istio/Cilium)"]
        IDP["Self-Service IDP Portal<br/>& Automated Vending Machines"]
        SEC["Zero-Trust Micro-Segmentation<br/>& Custom SIEM SOAR Playbooks"]
    end

    P1 --> GATE
    GATE -->|"Triggers Met"| P2
```

---

## Part 1: What to Build First (Day-1 Non-Negotiables)

These four pillars form the **Minimum Viable Landing Zone (MVLZ)**. Skipping them creates compounding technical debt that is painful to unwind in production.

### 1. Account / Subscription Isolation & Hierarchy
Never deploy production, UAT, and sandbox workloads into a single cloud account or subscription. Isolation is your strongest security, billing, and blast-radius boundary.
- **Structure:** Separate Core Shared Services (`Identity`, `Log Archive`, `Networking/Connectivity`) from Workload environments (`Prod`, `Non-Prod`, `Sandbox`) using **AWS Organizations (OUs)** or **Azure Management Groups**.
- **Identity:** Federate with your corporate IdP (Entra ID / Okta / ADFS) from Day 1. Disable long-lived static credentials and lock down root/global admin accounts with hardware MFA as break-glass only.

### 2. Non-Overlapping IPAM & Hub-and-Spoke Network Skeleton
IP conflicts with on-premises data centers or future M&A subsidiaries are one of the most expensive Day-1 mistakes to fix.
- **IP Planning:** Carve out dedicated, non-overlapping RFC 1918 CIDR blocks per region and environment before provisioning a single VPC/VNet.
- **Topology:** Deploy a clean **Hub-and-Spoke** model (AWS Transit Gateway / Azure Virtual WAN or Hub VNet) with centralized egress filtering and private connectivity (Direct Connect / ExpressRoute / Site-to-Site VPN) terminating in the Hub.
- **Private-by-Default:** Enforce Private Endpoints / PrivateLink for PaaS data services (databases, object storage, key vaults) to keep traffic off the public internet.

### 3. Preventive Guardrails & Immutable Audit Logging
In regulated industries (e.g., HKMA / MAS / ISO 27001 / SOC 2 contexts), proving what happened is as critical as preventing what shouldn't happen.
- **Centralized Log Archive:** Stream control-plane audit logs (AWS CloudTrail / Azure Activity Logs) and network flow logs into a dedicated, write-once/append-only **Log Archive** account that workload admins cannot modify or delete.
- **Coarse Preventive Policies:** Apply a minimal set of high-value guardrails via SCPs or Azure Policies:
  - Restrict allowed deployment regions (data residency).
  - Deny public storage buckets/blobs by default.
  - Enforce encryption at rest (KMS / Key Vault) for storage and databases.

### 4. Mandatory Tagging Taxonomy & FinOps Guardrails
Cloud cost sprawl starts in Month 1, not Year 2.
- **Minimal Tagging Schema:** Keep it enforceable—limit mandatory tags to 4–5 keys (`CostCenter`, `Environment`, `Owner`, `Application`, `DataClassification`). Overly complex 15-tag policies guarantee circumvention.
- **Budget Alerts:** Configure automated spend anomaly alerts at 50%, 80%, and 100% of monthly forecasts per account/subscription before handing environments to application teams.

---

## Part 2: What to Explicitly Defer (Common Day-1 Traps)

Deferring a capability is not ignoring it—it is **protecting your delivery timeline and operational sanity** until real business triggers exist.

### 1. Active-Active Multi-Region & "Cloud-Agnostic" Multi-Cloud
- **The Trap:** Designing every workload to run simultaneously across two regions (or AWS + Azure) "just in case."
- **The Reality:** True active-active multiplies data replication complexity, cross-region egress fees, and operational failure modes by 2x–3x. Most enterprise applications only have a business-justified RTO/RPO that **Single-Region Multi-AZ + Cross-Region Backup/Pilot Light** satisfies at a fraction of the cost.
- **When to Trigger:** Only when a documented regulatory mandate or business impact analysis (BIA) proves downtime cost exceeds active-active TCO.

### 2. Enterprise Kubernetes & Service Mesh for Low Workload Density
- **The Trap:** Standing up multi-cluster Kubernetes with Istio, Prometheus/Thanos, and custom operators to host 3–5 monolithic or low-traffic internal apps.
- **The Reality:** You end up spending 70% of your engineering cycles patching control planes and upgrading CNI plugins instead of delivering business value.
- **Day-1 Alternative:** Start with managed container platforms (AWS ECS/Fargate, Azure Container Apps) or standard PaaS until workload count and microservices maturity justify K8s operational overhead.

### 3. Bespoke Internal Developer Platforms (IDPs)
- **The Trap:** Building a custom web portal (e.g., heavily customized Backstage) before you have standardized infrastructure modules.
- **Day-1 Alternative:** Use well-documented **Terraform / OpenTofu / Bicep modules** managed via Git Pull Requests and CI/CD pipelines. Automate the underlying IaC patterns first; wrap them in a portal only when onboarding volume bottlenecks the platform team.

### 4. Hyper-Granular Micro-Segmentation & Custom SIEM Rules
- **The Trap:** Writing thousands of custom East-West firewall rules and bespoke SIEM correlation scripts on Day 1.
- **Day-1 Alternative:** Rely on VPC/VNet + Security Group/NSG tiering and native cloud security posture management (AWS Security Hub / Microsoft Defender for Cloud). Tune custom detection rules once baseline traffic patterns are actually observable.

---

## Decision Matrix: Build vs. Defer

Use this table in Architecture Review Boards (ARBs) or client workshops to align technical and executive stakeholders:

| Capability | Day-1 Action | Deferral Trigger (Move to Phase 2) | Cost of Getting It Wrong Early |
| :--- | :--- | :--- | :--- |
| **Account / Subscription Hierarchy** | **Build** (Core + Prod/Non-Prod split) | N/A | **Critical** — Requires full workload migration to untangle. |
| **IPAM & Hub-and-Spoke Network** | **Build** (Non-overlapping CIDRs + Egress) | Add transit peering / SD-WAN when > 3 regions | **Critical** — Re-IPing live systems causes major downtime. |
| **Immutable Audit & Region Lock** | **Build** (Central Log Archive + SCP/Policy) | Add custom SOAR automation once alert volume scales | **High** — Immediate audit finding / compliance failure. |
| **Tagging & Budget Alerts** | **Build** (4–5 mandatory tags + anomaly alerts) | Add automated chargeback/showback at > $50k/mo spend | **Medium** — Unattributed cloud bill shock. |
| **Multi-Region Active-Active** | **Defer** (Use Multi-AZ + Cross-Region Backup) | Tier-0 BIA mandates RTO < 15 mins across regions | **High (if premature)** — 2.5x TCO & split-brain outages. |
| **Kubernetes + Service Mesh** | **Defer** (Use Managed Containers / PaaS) | > 15–20 containerized services & dedicated K8s ops team | **High (if premature)** — Platform team buried in upgrades. |
| **Custom IDP / Self-Service Portal** | **Defer** (Use GitOps + IaC PR templates) | > 10 product squads requesting infra weekly | **Medium (if premature)** — Shelfware portal nobody maintains. |

---

## Reusable Day-1 Readiness & Deferral Checklist

Copy this checklist directly into your project kickoff tracker or Confluence/Jira space:

### Identity & Governance
- [ ] Corporate IdP (SSO) integrated; zero shared IAM users for human access.
- [ ] Break-glass admin procedure documented, tested, and protected with hardware MFA.
- [ ] Organizational Units (AWS) / Management Groups (Azure) mirror environment & security boundaries.
- [ ] Preventive guardrails active: region restriction, deny public storage, enforce encryption at rest.

### Networking & Connectivity
- [ ] Enterprise IPAM sheet approved with zero overlap against on-premises and DR sites.
- [ ] Hub-and-Spoke topology deployed with centralized outbound internet egress inspection.
- [ ] Private connectivity (Direct Connect / ExpressRoute / VPN) tested with redundant tunnels.
- [ ] Private Endpoints configured for core PaaS/data services.

### Operations, Logging & FinOps
- [ ] Audit logs (CloudTrail / Activity Logs) routed to an isolated, immutable Log Archive account.
- [ ] Minimum 4–5 mandatory cost/ownership tags enforced via policy or IaC pipeline.
- [ ] Monthly budget thresholds and anomaly alerts configured and routed to FinOps + Engineering leads.
- [ ] Core Landing Zone provisioned as code (Terraform/Bicep) with remote state locking.

### Explicit Deferral Sign-Off (Preventing Scope Creep)
- [ ] Stakeholder sign-off obtained on **Single-Region Multi-AZ** as Phase 1 HA baseline.
- [ ] Deferral triggers documented in ADRs for Kubernetes, Active-Active DR, and Self-Service IDP.

---

## Sample 1-Page ADR: Documenting a Deferral Decision

When stakeholders push for Day-2 complexity on Day 1, don't just say "no"—record a concise ADR so leadership sees the risk-adjusted rationale:

```markdown
### ADR-001: Defer Multi-Region Active-Active to Phase 2

- **Status:** Accepted
- **Context:** Business stakeholders requested "zero downtime" for the initial cloud launch (3 customer-facing web apps and 2 internal APIs).
- **Decision:** Deploy Phase 1 in a single primary region across 3 Availability Zones (Multi-AZ) with automated cross-region asynchronous backups (Target: RTO < 4 hours, RPO < 15 minutes). Defer Active-Active Multi-Region to Phase 2.
- **Consequences:**
  - (+) Reduces Phase 1 infrastructure spend by ~55% and cuts delivery timeline by 8–10 weeks.
  - (+) Eliminates distributed database conflict-resolution overhead for a newly formed cloud team.
  - (-) Regional outage requires manual/semi-automated failover runbook execution (quarterly DR drill mandated).
- **Revisit Trigger:** Trigger re-evaluation if annual revenue impact of a 4-hour outage exceeds $500k or regulatory tiering upgrades the workload to Tier-0.
```

---

## Next in the Playbook

- **Episode 02:** *Hybrid & Multi-Cloud Landing Zones for Regulated Industries* *(Coming Soon)*

---

*Author: Xiaoxi Wang | [0-to-1 Cloud & AI Infra Playbook](./README.md)*
