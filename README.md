# AI Zero Trust CMMC Architect

> **Private AI reference architecture for protecting CUI in CMMC Level 2 environments**

AI Zero Trust CMMC Architect is a security-focused reference implementation for deploying a private, ChatGPT-style AI assistant for organizations that handle **Controlled Unclassified Information (CUI)** and need their architecture aligned to **NIST SP 800-171 Rev. 2 / CMMC Level 2 requirements**.

The architecture uses:

* **Open WebUI** — self-hosted AI user interface
* **Microsoft Entra ID** — identity, authentication, MFA, and authorization
* **Cloudflare Zero Trust / Cloudflare Tunnel** — Zero Trust application access
* **On-premises hardened VM** — customer-controlled AI application environment
* **Docker** — application isolation
* **Azure Government** — government cloud environment
* **Azure OpenAI** — managed AI inference
* **EDR / SIEM / vulnerability management** — security monitoring and operational controls
* **NIST SP 800-171 Rev. 2 / CMMC Level 2** — security control and evidence framework

---

## Important Compliance Notice

This project is a **reference architecture and implementation framework**.

It does **not** itself constitute:

* CMMC certification
* CMMC authorization
* FedRAMP authorization
* NIST certification
* A guarantee that a customer's environment satisfies CMMC requirements

CMMC compliance is determined by the customer's complete assessment scope, implementation, policies, procedures, evidence, and assessment results.

The purpose of this project is to provide a technically enforceable architecture that can be mapped to the applicable CMMC Level 2 / NIST SP 800-171 Rev. 2 requirements.

Organizations should validate the resulting implementation with their CMMC compliance team and, where applicable, their C3PAO or other authorized assessor.

---

# 1. Project Goals

The project is designed around five primary goals:

1. **Protect CUI**
2. **Provide a private AI experience**
3. **Implement Zero Trust access**
4. **Minimize Internet exposure**
5. **Produce auditable security evidence**

The employee experience should be simple:

```text
Employee
   │
   ▼
Authenticate with Entra ID
   │
   ▼
Zero Trust access
   │
   ▼
Open WebUI
   │
   ▼
Ask AI questions / upload approved documents
   │
   ▼
Azure Government Azure OpenAI
   │
   ▼
Response returned to Open WebUI
```

The user should never need direct access to:

* Azure Portal
* Azure OpenAI API credentials
* Azure subscriptions
* Resource groups
* Model deployment credentials
* Open WebUI administration

---

# 2. Reference Architecture

```text
                           CUI AI ENVIRONMENT

┌──────────────────────────────────────────────────────────────┐
│                    CUSTOMER ENVIRONMENT                       │
│                                                              │
│  ┌─────────────────────┐                                     │
│  │ Employee Workstation│                                     │
│  │                     │                                     │
│  │ Managed Device      │                                     │
│  │ EDR                  │                                     │
│  │ Entra ID             │                                     │
│  │ MFA / Conditional    │                                     │
│  │ Access               │                                     │
│  └──────────┬──────────┘                                     │
│             │                                                │
│             │ HTTPS                                           │
│             ▼                                                │
│  ┌──────────────────────────────┐                            │
│  │ Cloudflare Zero Trust        │                            │
│  │                              │                            │
│  │ Entra ID integration         │                            │
│  │ Authentication               │                            │
│  │ Access policies              │                            │
│  │ Device policies              │                            │
│  │ IP restrictions              │                            │
│  └──────────────┬───────────────┘                            │
│                 │                                            │
│                 │ Cloudflare Tunnel                          │
│                 │ outbound connection                         │
│                 ▼                                            │
│  ┌──────────────────────────────────────────────┐            │
│  │              CUI NETWORK                     │            │
│  │                                              │            │
│  │  ┌────────────────────────────────────────┐  │            │
│  │  │ Hardened On-Prem VM                    │  │            │
│  │  │                                        │  │            │
│  │  │  Linux                                │  │            │
│  │  │    │                                  │  │            │
│  │  │    ▼                                  │  │            │
│  │  │  Docker                              │  │            │
│  │  │    │                                  │  │            │
│  │  │    ▼                                  │  │            │
│  │  │  Open WebUI                           │  │            │
│  │  │    │                                  │  │            │
│  │  │    ├── Chat history                   │  │            │
│  │  │    ├── CUI documents                  │  │            │
│  │  │    ├── RBAC                           │  │            │
│  │  │    └── Application logs               │  │            │
│  │  └──────────────────┬─────────────────────┘  │            │
│  │                     │                        │            │
│  └─────────────────────┼────────────────────────┘            │
│                        │                                     │
└────────────────────────┼─────────────────────────────────────┘
                         │
                         │ TLS / controlled egress
                         ▼
              ┌──────────────────────────┐
              │    AZURE GOVERNMENT      │
              │                          │
              │  Azure OpenAI            │
              │  Model Deployment        │
              │                          │
              └────────────┬─────────────┘
                           │
                           ▼
                    AI Model Inference
```

Cloudflare Tunnel is designed to establish connectivity from a server/VM to Cloudflare without requiring an inbound connection to the origin; Cloudflare documents `cloudflared` as the connector used to publish private applications.

---

# 3. Security Architecture Principles

## 3.1 Zero Trust

The architecture follows:

> **Never trust. Always verify.**

Access is based on:

* User identity
* Authentication
* MFA
* Group membership
* Device posture where available
* Network/location policy where appropriate
* Application authorization
* Least privilege

The Open WebUI VM is not intended to be directly exposed to the public Internet.

---

# 4. Identity Architecture

```text
                    Microsoft Entra ID
                           │
             ┌─────────────┴─────────────┐
             │                           │
        AI-CUI-Users                AI-CUI-Admins
             │                           │
             ▼                           ▼
       User access                 Administrative access
             │                           │
             └─────────────┬─────────────┘
                           ▼
                  Cloudflare Access
                           │
                           ▼
                     Open WebUI
```

Recommended identity controls:

* Entra ID authentication
* MFA
* Conditional Access
* Dedicated AI user group
* Dedicated AI administrator group
* Separate privileged accounts
* No shared accounts
* Automated joiner/mover/leaver process
* Disabled accounts cannot access the AI environment
* Least privilege
* Administrative access restricted

---

# 5. Open WebUI Security Baseline

Open WebUI is treated as a **CUI-processing application component** when CUI is submitted to or stored within the application.

The deployment should be hardened rather than used with default settings.

Recommended baseline:

```text
Open WebUI
├── Entra/OIDC authentication
├── MFA enforced by identity provider
├── RBAC
├── Group-based authorization
├── Restricted administrators
├── Approved models only
├── Disable unnecessary tools
├── Disable unnecessary external connectors
├── Disable unnecessary web search
├── Restrict outbound connectivity
├── Disable unnecessary API exposure
├── TLS
├── Strong application secrets
├── PostgreSQL for production
├── Audit logging
├── Defined retention
├── Controlled file uploads
├── Controlled chat history
└── Regular security updates
```

The exact configuration should be version-pinned and validated during deployment.

---

# 6. CUI Data Flow

Every CUI data path must be documented.

Example:

```text
CUI Document
     │
     ▼
Employee Browser
     │
     ▼
Cloudflare Access / Tunnel
     │
     ▼
Open WebUI
     │
     ├──────────────► CUI Chat History
     │
     ├──────────────► CUI File Storage
     │
     └──────────────► Azure OpenAI Request
                              │
                              ▼
                       Azure Government
                              │
                              ▼
                       AI Response
                              │
                              ▼
                         Open WebUI
```

The project must identify:

* Where CUI is stored
* Where CUI is processed
* Where CUI is transmitted
* Where CUI is cached
* Where CUI is logged
* Where CUI is backed up
* Who can access CUI
* How CUI is deleted
* How CUI is recovered
* Which external service providers participate in the data flow

NIST SP 800-171 applies to components that process, store, or transmit CUI, as well as components providing security protection for those components.

---

# 7. CMMC / NIST SP 800-171 Alignment

The project is organized around the 14 NIST SP 800-171 Rev. 2 control families used by the current CMMC Level 2 requirements.

| Family                                      | Architecture Implementation                                        |
| ------------------------------------------- | ------------------------------------------------------------------ |
| **3.1 Access Control**                      | Entra ID, Cloudflare Access, RBAC, firewall rules, least privilege |
| **3.2 Awareness & Training**                | CUI/AI security training and acceptable-use procedures             |
| **3.3 Audit & Accountability**              | Entra logs, Cloudflare logs, VM logs, Open WebUI logs, SIEM        |
| **3.4 Configuration Management**            | Hardened VM, Docker baseline, Open WebUI baseline, change control  |
| **3.5 Identification & Authentication**     | Entra ID, MFA, OIDC, privileged account separation                 |
| **3.6 Incident Response**                   | AI/CUI incident procedures, alerting, containment, recovery        |
| **3.7 Maintenance**                         | Controlled system maintenance and privileged maintenance access    |
| **3.8 Media Protection**                    | Encrypted CUI storage, backups, removable media controls           |
| **3.9 Personnel Security**                  | Authorized personnel, role changes, termination/offboarding        |
| **3.10 Physical Protection**                | Secured server/network environment and physical access controls    |
| **3.11 Risk Assessment**                    | AI-specific threat/risk assessment and periodic reassessment       |
| **3.12 Security Assessment**                | SSP, control matrix, internal assessment, POA&M where applicable   |
| **3.13 System & Communications Protection** | Zero Trust, TLS, firewall, segmentation, controlled egress         |
| **3.14 System & Information Integrity**     | EDR, vulnerability management, patching, malware protection        |

NIST identifies these security requirements as applying to systems that process, store, or transmit CUI.

---

# 8. High-Priority CMMC Requirements

The implementation should give particular attention to:

## Access Control

Examples:

* 3.1.1 — Authorized access
* 3.1.2 — Transaction/function control
* 3.1.3 — CUI flow enforcement
* 3.1.5 — Least privilege
* 3.1.7 — Privileged functions
* 3.1.12 — Remote access
* 3.1.20 — External connections

Implementation:

```text
Entra ID
   ↓
MFA
   ↓
AI-CUI-Users
   ↓
Cloudflare Access
   ↓
Open WebUI
   ↓
Approved AI models
```

---

# 9. Identification & Authentication

Target controls include:

* 3.5.1 — Identify system users
* 3.5.2 — Authenticate users
* 3.5.3 — Multifactor authentication
* 3.5.4 — Replay-resistant authentication
* 3.5.5 — Identifier management
* 3.5.6 — Authenticator management
* 3.5.7 — Password management

Primary implementation:

**Microsoft Entra ID + MFA + OIDC**

Evidence should include:

* Authentication configuration
* MFA configuration
* Conditional Access
* User/group membership
* Privileged account configuration
* Authentication test results

---

# 10. Audit & Accountability

Centralize security-relevant events.

```text
Entra ID
    │
Cloudflare
    │
Open WebUI
    │
Linux
    │
Docker
    │
Azure Government
    │
    ▼
   SIEM
```

Evidence should demonstrate:

* Event generation
* User attribution
* Time synchronization
* Log protection
* Log retention
* Centralized collection
* Review procedures
* Alerting
* Incident correlation

The CMMC assessment methodology uses examination, interview, and testing of assessment objects, so the implementation must be demonstrable rather than merely documented.

---

# 11. Configuration Management

The project should maintain an approved baseline for:

### Hardware

* Server/VM specifications
* Network interfaces
* Storage
* Security devices

### Operating System

* Approved OS
* Hardening baseline
* Installed packages
* Services
* Firewall
* EDR

### Docker

* Approved images
* Image versions
* Container permissions
* Volumes
* Networks
* Secrets
* Resource limits

### Open WebUI

* Version
* Authentication
* RBAC
* Models
* Tools
* Connectors
* Logging
* Storage
* Retention

### Cloudflare

* Tunnel
* Access applications
* Policies
* Identity integration
* DNS
* Network rules

### Azure Government

* Resource groups
* Azure OpenAI deployment
* RBAC
* Networking
* Logging
* Monitoring

---

# 12. Evidence-First Design

The platform is designed around:

> **Control → Implementation → Evidence → Test**

Example:

```text
CMMC Requirement
      │
      ▼
Architecture Control
      │
      ▼
Technical Configuration
      │
      ▼
Evidence Artifact
      │
      ▼
Assessment Test
```

Example:

### 3.5.3 — MFA

**Implementation**

Microsoft Entra ID MFA / Conditional Access.

**Evidence**

* Conditional Access policy
* MFA configuration
* User assignment
* Authentication logs

**Test**

Attempt authentication without MFA.

Expected result:

```text
ACCESS DENIED
```

Attempt authentication with valid credentials + MFA.

Expected result:

```text
ACCESS GRANTED
```

---

# 13. CMMC Evidence Repository

```text
compliance/
├── cmmc/
│   ├── scope/
│   ├── system-security-plan/
│   ├── control-matrix/
│   ├── assessment/
│   ├── evidence/
│   ├── risk-assessment/
│   ├── poam/
│   └── annual-affirmation/
│
├── nist-800-171/
│   ├── access-control/
│   ├── awareness-training/
│   ├── audit-accountability/
│   ├── configuration-management/
│   ├── identification-authentication/
│   ├── maintenance/
│   ├── media-protection/
│   ├── physical-protection/
│   ├── personnel-security/
│   ├── risk-assessment/
│   ├── security-assessment/
│   ├── communications-protection/
│   └── system-integrity/
│
└── evidence-index.yaml
```

Evidence must not contain real customer CUI in the public repository.

---

# 14. Control / Evidence Matrix

The project will maintain a complete 110-requirement matrix.

Recommended columns:

| Field                  | Description                            |
| ---------------------- | -------------------------------------- |
| Control ID             | CMMC/NIST requirement                  |
| Requirement            | Requirement text                       |
| Architecture Component | Component implementing the requirement |
| Implementation         | How the control is implemented         |
| Evidence               | Evidence required                      |
| Test                   | How the control will be tested         |
| Owner                  | Responsible organization/person        |
| Status                 | Not Started / Partial / Implemented    |
| Evidence Location      | Controlled evidence repository         |
| SSP Reference          | SSP section                            |
| POA&M                  | Related remediation item               |
| Last Verified          | Verification date                      |

---

# 15. Assessment Readiness

The implementation should support the three primary assessment activities:

### EXAMINE

The assessor can review:

* SSP
* policies
* procedures
* configurations
* logs
* architecture
* inventories
* training records
* vulnerability reports
* access records
* risk assessments

### INTERVIEW

Personnel should be able to explain:

* How users authenticate
* How CUI enters the system
* Where CUI is stored
* How access is controlled
* How administrators are separated
* How incidents are handled
* How vulnerabilities are remediated
* How changes are controlled

### TEST

The assessor should be able to verify:

* Unauthorized users cannot access Open WebUI
* MFA is enforced
* Unauthorized network paths are blocked
* Open WebUI is not directly exposed
* Privileged functions are restricted
* Logs are generated
* Security alerts are generated
* Vulnerability controls operate
* CUI access is appropriately controlled

CMMC's Level 2 assessment guide explicitly uses **examine, interview, and test** as assessment methods.

---

# 16. Repository Structure

```text
ai-zero-trust-cmmc-architect/
│
├── README.md
│
├── architecture/
│   ├── diagrams/
│   ├── network/
│   ├── data-flow/
│   ├── trust-boundary/
│   └── threat-model/
│
├── cloudflare/
│   ├── tunnel/
│   ├── access/
│   ├── policies/
│   └── firewall/
│
├── entra-id/
│   ├── authentication/
│   ├── conditional-access/
│   ├── groups/
│   └── privileged-access/
│
├── openwebui/
│   ├── docker/
│   ├── configuration/
│   ├── hardening/
│   ├── storage/
│   └── backup/
│
├── azure-government/
│   ├── azure-openai/
│   ├── identity/
│   ├── networking/
│   ├── monitoring/
│   └── logging/
│
├── infrastructure/
│   ├── vm/
│   ├── operating-system/
│   ├── docker/
│   ├── firewall/
│   └── hardening/
│
├── security/
│   ├── edr/
│   ├── vulnerability-management/
│   ├── logging/
│   ├── monitoring/
│   └── incident-response/
│
├── compliance/
│   ├── cmmc/
│   │   ├── control-matrix/
│   │   ├── evidence-index/
│   │   ├── assessment/
│   │   └── scope/
│   │
│   ├── nist-800-171/
│   ├── ssp/
│   ├── risk-assessment/
│   └── poam/
│
├── scripts/
│   ├── validation/
│   ├── hardening/
│   ├── health-check/
│   └── evidence-collection/
│
├── docs/
│   ├── deployment.md
│   ├── administration.md
│   ├── operations.md
│   ├── backup-recovery.md
│   └── incident-response.md
│
└── tests/
    ├── authentication/
    ├── authorization/
    ├── network/
    ├── logging/
    ├── storage/
    └── security/
```

---

# 17. Deployment Lifecycle

```text
01. Scope
      ↓
02. Identify CUI
      ↓
03. Define system boundary
      ↓
04. Threat / risk assessment
      ↓
05. Build architecture
      ↓
06. Harden infrastructure
      ↓
07. Deploy Zero Trust
      ↓
08. Deploy Open WebUI
      ↓
09. Configure Azure Government
      ↓
10. Configure Azure OpenAI
      ↓
11. Implement monitoring
      ↓
12. Implement CMMC controls
      ↓
13. Collect evidence
      ↓
14. Internal assessment
      ↓
15. Remediate findings
      ↓
16. Readiness review
      ↓
17. Customer assessment
```

---

# 18. Security Design Rules

The reference implementation should follow these rules:

1. **No public exposure of Open WebUI origin**
2. **No Azure OpenAI credentials in the browser**
3. **No shared user accounts**
4. **MFA required**
5. **Least privilege by default**
6. **Administrative access separated from normal user access**
7. **CUI storage locations explicitly documented**
8. **Unnecessary Open WebUI capabilities disabled**
9. **Outbound connectivity restricted**
10. **Security logging centralized**
11. **Endpoint protection enabled**
12. **Vulnerability management implemented**
13. **Configuration baselines maintained**
14. **Backups encrypted and controlled**
15. **All external service providers assessed**
16. **All CUI data flows documented**
17. **Every security requirement mapped to evidence**
18. **Changes are tracked**
19. **Security controls are periodically tested**
20. **No claim of compliance is made solely because a vendor has a compliance authorization**

---

# 19. Cloudflare Compliance Position

This project treats Cloudflare as an **external security/network service provider** whose exact service, plan, processing location, contractual terms, and authorization status must be documented for each deployment.

The repository must not assume:

> "Cloudflare is FedRAMP, therefore the customer's CUI system is compliant."

As of the current FedRAMP Marketplace information, **Cloudflare for Government is FedRAMP Certified at Moderate**, while **Cloudflare for Government - High is listed as FedRAMP In Process, Class D (High)**. The architecture must therefore use the exact government offering and authorization status applicable to the customer and deployment.

---

# 20. Azure Government Compliance Position

Azure Government is treated as a supporting government cloud environment.

The project must still document:

* Azure Government tenant
* Region
* Resources
* Azure OpenAI deployment
* Identity
* RBAC
* Network configuration
* Logging
* Data flows
* External service relationships

A provider's authorization does not automatically make the customer's implementation compliant.

---

# 21. CMMC Status — Current 2026 Position

CMMC requirements and implementation status can change.

As of July 13, 2026, the Department of War announced that **CMMC Phase II was suspended** and that the program is undergoing review. The current DoD CMMC information states that Level 2 remains based on the **110 NIST SP 800-171 Rev. 2 requirements**, with self-assessment and annual affirmation requirements during the current Phase I status.

This project therefore maintains a **NIST SP 800-171 Rev. 2 / CMMC Level 2 baseline** while keeping the architecture modular enough to adapt if DoD changes the CMMC implementation requirements.

NIST SP 800-171 Rev. 2 itself has been superseded by Rev. 3, so the repository should clearly identify **Rev. 2 as the CMMC contractual baseline currently being implemented**, rather than incorrectly presenting Rev. 2 as the newest NIST publication.

---

# 22. Definition of Done

The platform is not considered deployment-ready merely because:

```text
Docker is running
+
Open WebUI works
+
Azure OpenAI responds
```

A production CUI deployment is considered **CMMC-readiness complete** only when:

```text
✓ System boundary defined
✓ CUI data flow documented
✓ Assets inventoried
✓ Users identified
✓ External providers assessed
✓ Identity controls implemented
✓ MFA implemented
✓ Zero Trust implemented
✓ Open WebUI hardened
✓ VM hardened
✓ Docker hardened
✓ Network controls implemented
✓ Azure Government configured
✓ Azure OpenAI configured
✓ Logging implemented
✓ SIEM/monitoring implemented
✓ EDR implemented
✓ Vulnerability management implemented
✓ Backup/recovery implemented
✓ Incident response implemented
✓ Configuration management implemented
✓ Risk assessment completed
✓ SSP completed
✓ 110-control matrix completed
✓ Evidence collected
✓ Technical tests completed
✓ Internal assessment completed
✓ Findings remediated or formally tracked
✓ Customer/CMMC assessor review completed
```

---

# 23. Project Philosophy

> **Build the control first.
> Build the application second.
> Collect the evidence continuously.**

The AI interface should be simple.

The security architecture should be boring.

The CUI boundary should be explicit.

The identity model should be centralized.

The network should follow Zero Trust principles.

The evidence should be generated as part of normal operations.

The final goal is not to claim:

> "This software is CMMC compliant."

The goal is to provide a **repeatable technical architecture that helps a customer implement, document, test, and demonstrate the security requirements applicable to its CUI environment.**

---

## Reference Standards

* NIST SP 800-171 Rev. 2 — Protecting Controlled Unclassified Information in Nonfederal Systems and Organizations
* NIST SP 800-171A — Assessing Security Requirements for Controlled Unclassified Information
* CMMC Level 2 Assessment Guide
* CMMC Level 2 Scoping Guidance
* DFARS 252.204-7012
* DFARS 252.204-7019
* DFARS 252.204-7020
* 32 CFR Part 170
* Applicable customer contract requirements
* Applicable CUI safeguarding requirements

NIST provides the SP 800-171 Rev. 2 publication and associated assessment material, while the DoD CMMC Assessment Guide maps CMMC assessment objectives and methods to the NIST requirements.
