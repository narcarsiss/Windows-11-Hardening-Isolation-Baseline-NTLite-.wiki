**_# CURRENTLY IN DEVELOPMENT DISREGARD UNTIL FINALISED_**


# 🏛️ Moosehead Studio: Enterprise Infrastructure Wiki

Welcome to the central repository for the Moosehead Studio automated provisioning framework and endpoint isolation baselines. This wiki serves as the authoritative technical specification and deployment guide for managing hardened, low-latency, and bloatware-free Windows 11 endpoints across approximately 20,000 corporate client nodes.

---

## 📑 Core Architecture NavMap

### 📁 Phase 1: Automated Provisioning
*   [📄 Unattend Engine (`autounattend.xml`) Reference Guide **TODO**](https://github.com)
    *   *Disk provisioning topology, unattended regional OOBE bypasses, localized Australian locale parameters, and native account staging layers.*

### 🔒 Phase 2: Host Isolation & Hardening
*   [🖥️ Post-Install Orchestration Engine (`Hardening.ps1`)](https://github.com)
    *   *Deep-dive analysis of the system-level shifts applied post-initialization.*
*   [🔗 Platform Security & Virtualization-Based Isolation](https://github.com)
    *   *Hypervisor-Enforced Code Integrity (HVCI), Memory Integrity mechanics, and DMA port mitigation.*
*   [⚡ Power Architecture & Hardware Interface Profiles](https://github.com)
    *   *Ultimate Performance Scheme injections, kernel driver fast-boot leak deactivations, and dynamic lockout automation.*
*   [📡 Network Fabric & Protocol Hardening](https://github.com)
    *   *TCP Auto-Tuning optimization, Receive Side Scaling (RSS) balancing, LLMNR eradication, and SMB 3.1+ encryption enforcement.*

### 🛡️ Phase 3: Security & Anti-Forensic Controls
*   [📁 Non-Essential Logging Minimization & Volatile Log Routing](https://github.com)
    *   *Command-line auditing restrictions, Event Log file cap choking (1024KB), and volatile boot-purge scripting.*
*   [💼 Secure Workplace Boundary Controls](https://github.com)
    *   *Absolute RDP clipboard/drive redirection blockade, Fast User Switching removal, and asset-blind lock screen behaviors.*
*   [🔍 Custom Event Viewer Security Matrices](https://github.com)
    *   *XML visual query strings tracking ASR rules, Controlled Folder Access events, and failed authentication status codes.*

---

## 🚀 Rapid Deployment QuickStart

For rapid node onboarding, deployment payloads are standardized around native `$OEM$` installation staging layers to eliminate XML parsing crashes caused by inline scripts.

```text
[ Bootable USB Media ]
  ├── sources/  ──(Staged during PE)──> %windir%\Setup\Scripts\Hardening.ps1
  │    └── \$OEM\|
  │              └── \$$\|
  │                      └──Setup\|
  │                               └──Scripts\|
  │                                          └── Hardening.ps1
  └── autounattend.xml  ──(Parses during OOBE)─> Invokes Hardening.ps1 at First Logon
```

*   Detailed installation, NTLite base ISO compilation steps, and servicing patch integration guides can be referenced in the [🚀 Master Deployment Instructions](https://github.com) page.

---

## 🛑 Operational Exclusions & Non-Destructive Principles

This framework relies strictly on official Microsoft Group Policies, Registry hives, and native developer APIs. Unlike aggressive community open-source "debloaters," this pipeline **intentionally preserves** OS file system integrity, core servicing stacks (`TrustedInstaller`), and windows update pathways to guarantee error-free cumulative patch application.

*   **Supported Targets:** Physical desktop and laptop endpoints running Windows 11 Pro or Enterprise.
*   **Unsupported Environments:** Microsoft Azure cloud-init templates, containerized Docker hosts, and Windows Server (2019/2022/2025) variants.

For the rationale behind specific bypassed configurations, see [🛑 Intentionally Omitted & Preserved Settings](https://github.com).
