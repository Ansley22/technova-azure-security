# technova-azure-security
Zero Trust Azure security architecture for a simulated enterprise — IAM, network segmentation, secrets management, CSPM, and threat detection.


# TechNova Ltd. — Zero Trust Azure Security Architecture

> A self-directed portfolio project simulating an end-to-end security implementation for a mid-size enterprise migrating to Azure. Built to practice and demonstrate real-world Cloud Security Engineering skills: identity governance, network segmentation, secrets management, cloud security posture management, and threat detection.

**Note:** This is a personal learning project built on a free Azure subscription, not a paid engagement or employer deliverable. "TechNova Ltd." is a fictional company used to give the architecture realistic business context.

---


**Core principle applied throughout:** default deny, explicit allow, least privilege — verify every request rather than trusting anything by default.

---

## 📦 Tech Stack

- **Identity:** Microsoft Entra ID, RBAC, Security Defaults (MFA baseline)
- **Network:** Hub-spoke VNet topology, Azure Firewall, NSGs, Azure Bastion, Private Endpoints
- **Data Protection:** Azure Key Vault, Managed Identities
- **Governance:** Azure Policy, Microsoft Defender for Cloud (CSPM, Secure Score)
- **Monitoring & Detection:** Microsoft Sentinel, KQL

---

## Phase 1 — Identity Foundation

Established a least-privilege identity baseline using Microsoft Entra ID.

- Created simulated users (Admin, Developer, Finance analyst) mapped to dedicated security groups
- Enabled **Security Defaults** to enforce baseline MFA and block legacy authentication protocols across the tenant
- Applied **RBAC** at the resource group level: `Reader` for the Developers group, `Contributor` for the Admins group — avoiding blanket `Owner` access
- Deployed a **system-assigned Managed Identity** on a VM to eliminate the need for hardcoded application credentials


---

## Phase 2 — Network Segmentation

Designed a hub-spoke network topology to centralize security inspection and eliminate direct internet exposure of management ports.

- Built a **hub VNet** (firewall + bastion) peered with an **application spoke VNet**
- Configured **NSGs** with a default-deny inbound rule for RDP/SSH, allowing access only from the Bastion subnet
- Deployed **Azure Firewall** with a route table forcing all spoke egress traffic through it for inspection (default-deny outbound except explicitly allowed HTTPS)
- Used **Azure Bastion** to eliminate public RDP/SSH exposure entirely
- Isolated a Storage Account using a **Private Endpoint**, disabling public network access — validated with a before/after connectivity test (public access failed, private access succeeded)
- Resolved a real-world **Public IP quota limitation** on the free subscription by removing unnecessary public IP exposure — a practical example of designing within platform constraints


---

## Phase 3 — Secrets & Data Protection

Removed hardcoded credentials from the environment entirely.

- Deployed **Azure Key Vault** using the **RBAC permission model** (current best practice over legacy Access Policies)
- Enabled **soft-delete** and **purge protection** to safeguard against accidental or malicious deletion
- Granted the VM's Managed Identity **Key Vault Secrets User** access — least-privilege, read-only
- Validated secret retrieval **using the Managed Identity token, with zero stored credentials on the VM**
- Tested and confirmed soft-delete recovery of a deleted secret


---

## Phase 4 — Governance & Cloud Security Posture Management

Established centralized governance and measured security posture improvement.

- Built a custom **Azure Policy Initiative** (`TechNova-Baseline-Governance`) enforcing resource tagging, approved VM SKUs, and storage encryption
- Enabled **Microsoft Defender for Cloud** and used **Secure Score** as a measurable baseline
- Remediated top-priority recommendations, improving Secure Score from **[X]% → [Y]%** *(fill in your actual numbers)*


---

## Phase 5 — Detection & Monitoring

Proved the environment could detect threats, not just prevent them.

- Deployed **Microsoft Sentinel** on a Log Analytics workspace, connected to Entra ID sign-in logs and Defender for Cloud
- Wrote a custom **KQL detection rule** to flag repeated failed sign-in attempts per user within a rolling time window
- Triggered a real test alert and walked through the generated **incident investigation** (entity graph, timeline)
- Documented a simulated incident response: identified indicators to check next (source IP reputation, MFA status, other sign-in attempts) and the containment action that would follow (forced password reset, account disable)

---

## Key Outcomes

| Metric | Result |
|---|---|
| Secure Score improvement | [X]% → [Y]% |
| Public RDP/SSH exposure | Eliminated (Bastion-only access) |
| Hardcoded credentials in environment | Zero (Managed Identity + Key Vault) |
| Detection rules deployed | 1 (failed sign-in threshold) |
| Real-world constraint resolved | Azure subscription Public IP quota |

---

## What I'd Do Differently in Production

- Use **Entra ID P2** for Conditional Access and Privileged Identity Management (JIT admin access) — not available on the free tier used for this project
- Automate secret rotation via Event Grid + Azure Functions rather than manual expiration dates
- Extend Defender for Cloud to paid plans for deeper vulnerability assessment
- Manage all infrastructure as code (Bicep/Terraform) rather than portal configuration, for repeatability and change tracking

---

## About This Project

Built as a hands-on learning project while studying for Microsoft **SC-900** and **AZ-500**. Focused on demonstrating practical implementation of concepts, not just theoretical knowledge — every phase includes verification steps (before/after tests) rather than just "resource was created."
