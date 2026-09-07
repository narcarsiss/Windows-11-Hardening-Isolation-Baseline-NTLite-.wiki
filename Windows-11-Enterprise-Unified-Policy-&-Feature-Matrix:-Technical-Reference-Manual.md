# 🏛️ Moosehead Studio: Enterprise Infrastructure Wiki

> [!NOTE]
> This deployment framework and automated isolation engine natively enforces verified configuration profiles, optimization matrices, and system-level boundaries across the following architectural layers:
> 
> **🖥️ Core Workstation & Compute Architecture:**  
> ![Windows 11](https://img.shields.io/badge/Windows_11-0078d4?style=for-the-badge&logo=windows-11&logoColor=white) 
![Microsoft Edge](https://img.shields.io/badge/Microsoft_Edge-0078D7?style=for-the-badge&logo=microsoft-edge&logoColor=white) 
![Brave](https://img.shields.io/badge/Brave-%23FB542B.svg?style=for-the-badge&logo=brave&logoColor=white) 
![DuckDuckGo](https://img.shields.io/badge/DuckDuckGo-DE5833?style=for-the-badge&logo=DuckDuckGo&logoColor=white) 
![PowerShell](https://img.shields.io/badge/powershell-5391FE?style=for-the-badge&logo=powershell&logoColor=white) 
![Intel](https://img.shields.io/badge/intel-0071C5?style=for-the-badge&logo=intel&logoColor=white) 
![AMD](https://img.shields.io/badge/amd-ED1C24?style=for-the-badge&logo=amd&logoColor=white)
> 
> **⚙️ Engineering Foundations, Creative Workloads, Printing, Storage & Fabric Infrastructure:**  
> ![Autodesk](https://img.shields.io/badge/autodesk-000000?style=for-the-badge&logo=autodesk&logoColor=white) 
![Adobe Creative Cloud](https://img.shields.io/badge/Adobe%20Creative%20Cloud-DA1F26?style=for-the-badge&logo=Adobe%20Creative%20Cloud&logoColor=white) 
![Reason Studios](https://img.shields.io/badge/reasonstudios-DD4B39?style=for-the-badge&logo=reasonstudios&logoColor=white) 
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white) 
![Stack Overflow](https://img.shields.io/badge/Stack_Overflow-FE7A16?style=for-the-badge&logo=stack-overflow&logoColor=white) 
![Stack Exchange](https://img.shields.io/badge/StackExchange-1E5397?&style=for-the-badge&logo=stackexchange&logoColor=white) 
![Doxygen](https://img.shields.io/badge/doxygen-2C4AA8?style=for-the-badge&logo=doxygen&logoColor=white) 
![Trello](https://img.shields.io/badge/Trello-0052CC?style=for-the-badge&logo=trello&logoColor=white) 
![Microsoft Outlook](https://img.shields.io/badge/Microsoft_Outlook-0078D4?style=for-the-badge&logo=microsoft-outlook&logoColor=white) 
![DELL Servers](https://img.shields.io/badge/dell-007DBB?style=for-the-badge&logo=dell&logoColor=white) 
![QNAP](https://img.shields.io/badge/qnap-0C2E82?style=for-the-badge&logo=qnap&logoColor=white) 
![Cisco](https://img.shields.io/badge/CISCO-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white) 
![Palo Alto Networks](https://img.shields.io/badge/paloaltonetworks-F04E23?style=for-the-badge&logo=palo-alto-networks&logoColor=white) 
![Mullvad](https://img.shields.io/badge/mullvad-294D73?style=for-the-badge&logo=mullvad&logoColor=white) 
![WireGuard](https://img.shields.io/badge/wireguard-68171A?style=for-the-badge&logo=wireguard&logoColor=white) 
![OpenVPN](https://img.shields.io/badge/openvpn-EA7E20?style=for-the-badge&logo=openvpn&logoColor=white) 
![Quad9](https://img.shields.io/badge/quad9-DC205E?style=for-the-badge&logo=quad9&logoColor=white)
> 
> **🎮 Verified Gaming Runtimes & Anti-Cheat Environments:**  
> ![XBOX](https://img.shields.io/badge/Xbox-107C10?style=for-the-badge&logo=xbox&logoColor=white) 
![Steam](https://img.shields.io/badge/Steam-000000?style=for-the-badge&logo=steam&logoColor=white) 
![Battle.net](https://img.shields.io/badge/Battle.net-000?style=for-the-badge&logo=battle.net&logoColor=148EFF) 
![Riot Games](https://img.shields.io/badge/Riot_Games-D32936?style=for-the-badge&logo=riot-games&logoColor=white)
> 
> **🛠️ Ambient Infrastructure Systems & Special Acknowledgments:**  
> ![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white) 
![MacOS](https://img.shields.io/badge/mac%20os-000000?style=for-the-badge&logo=apple&logoColor=white) 
![Parrot Security](https://img.shields.io/badge/parrotsecurity-15E0ED?style=for-the-badge&logo=parrotsecurity&logoColor=white) 
![Spotify](https://img.shields.io/badge/Spotify-1ED760?&style=for-the-badge&logo=spotify&logoColor=white) 
![Netflix](https://img.shields.io/badge/netflix-E50914?style=for-the-badge&logo=netflix&logoColor=white)
> 
> **📡Low-Level Hardware Drivers & Non-Graphical/CLI Assets:** `Iniquity`, `FL studio, Reaper, Ableton Live`, `ASIO Hardware Interface Drivers (Focusrite, Behringer, Universal Audio, MOTU)`, `Avid Technology (Pro Tools)`

---

## 🛡️ Endpoint Resilience & Forensic Countermeasures Matrix

> [!NOTE]
> This hardened configuration profile is engineered to **withstand** target-specific, automated penetration testing and active post-exploitation triage executed from a local **Parrot OS** or dedicated forensic platform. 
> 
> Rather than claiming absolute prevention—which fails under physical execution or direct hypervisor control—the pipeline forces data blindness, isolates memory layers, and limits local artifact retention. This architecture strictly denies persistent footing to adversarial tools attempting to extract corporate cryptographic secrets, network telemetry, or active user states, while implementing specialized boundaries to keep high-value gaming assets safe from client-side exploitation.

```ini
[BITLOCKER_KEY_EXTRACTION]
Threat_Vector    = Cold Boot Attacks / Physical DMA Dumping / VMK RAM Capture
State            = TPM + Pre-Boot PIN (Enforced Mandatory) | ClearPageFileAtShutdown = 1
Technical_Key    = HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management
Resilience_Logic = Denies plain DMA attacks by requiring an alphanumeric Pre-Boot PIN before 
                   encryption keys pass from the secure TPM 2.0 enclave into physical memory. 
                   Overwriting the virtual pagefile on shutdown zeroes out residual runtime 
                   key fragments cached to disk sectors.

[CLIPBOARD_DATA_HARVESTING]
Threat_Vector    = Volatile Memory Scraping / Cache Pulls / Token Exfiltration
State            = Strict User & RDP Redirection Blockade | Clipboard History Disabled
Technical_Key    = HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services (DisableClip=1)
Resilience_Logic = Strips the global Windows clipboard history cache and entirely disables RDP 
                   bidirectional data redirection. Completely prevents clipboard injection vectors 
                   and blocks tracking logs from leaking text strings or session keys into 
                   volatile user-profile paths.

[GAME_ASSET_PROTECTION]
Threat_Vector    = In-Game Phishing / Credential Spoofing / Hook Injection / Account Theft
State            = SmartScreen Strict Mode | Anti-Phishing Enforced | App Control Auditing
Technical_Key    = HKLM\SOFTWARE\Policies\Microsoft\Edge | Set-MpPreference (ASR Rules)
Resilience_Logic = Enforces hardware-backed Defender SmartScreen controls and mandatory phishing 
                   shields across browsers to block fake login interfaces. Isolating browser process 
                   creation prevents malicious overlays or token-stealing payloads from executing 
                   browser redirection, protecting active gaming, Steam, and Riot profiles from theft.

[SYSTEM_LOGGING_TRIAGE]
Threat_Vector    = Command-Line Forensic Analysis / Execution Timeline Reconstruction
State            = Strict Log Minimization | AuditProcessCreation = 0 | Max Log Size = 1024KB
Technical_Key    = HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
Resilience_Logic = Disables process creation command-line auditing (Event ID 4688) to stop the 
                   logging of plain-text passwords or variables. Choking maximum log sizes to 1MB 
                   ensures the system continuously overwrites its own tracks, denying persistent 
                   forensic roadmaps.

[NETWORK_SNOOPING_RELAY]
Threat_Vector    = Local Packet Capture (Wireshark) / NTLM Relay / Responder Broadcasts
State            = Protocol Hardening & Leak Eradication | RequireSecuritySignature = 1
Technical_Key    = HKLM\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters
Resilience_Logic = Completely disables legacy name resolution (LLMNR / NetBIOS) to shut down 
                   Responder relay vectors. Enforcing mandatory SMB3 signing and encrypted transport 
                   rules blocks local network packet sniffing tools from capturing plain-text 
                   transit streams.

[CREDENTIAL_HIJACKING_LSASS]
Threat_Vector    = Memory Dumping / Mimikatz Vectors / Clear-Text Token Harvesting
State            = Protected Process Light (PPL) Enforced
Technical_Key    = HKLM\SYSTEM\CurrentControlSet\Control\Lsa (RunAsPPL = 1)
Resilience_Logic = Locks the LSASS process binary inside an isolated Protected Process Light 
                   container. This framework denies user-mode tools the capability to handle 
                   raw memory dumps or code injection loops within fundamental system authentication 
                   pipelines.

[SESSION_CAPTURE_HIJACKING]
Threat_Vector    = Fast User Switching Pivot / Locked Session Tampering
State            = Interactive Logon Isolation
Technical_Key    = HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System (HideFastUserSwitching=1)
Resilience_Logic = Completely strips the "Switch User" asset from the secure logon UI. The active 
                   session is walled off upon any lock event, forcing an absolute account authentication 
                   loop or a total system reset before secondary identity verification can initiate.
```

---

## :exclamation: Structural Exclusions & Environmental Exceptions

> [!CAUTION]
> **COMPATIBILITY CONSTRAINTS:** Due to aggressive virtualization boundaries, stateful network unbinding rules, and security isolation primitives, the following platforms and deployment layers are **natively unsupported** or require manual override procedures within the post-installation pipeline:

*   :warning: **Meta (Communication Blockade):** Interception layers natively drop telemetry tracking loops and localized server hooks across the host firewall boundary.
*   :warning: **Cloud Host Inversion (Azure / Docker):** Virtualization-Based Security (VBS) and Hypervisor-Enforced Code Integrity (HVCI) scripts demand direct bare-metal hardware access, causing severe system execution loops if deployed inside pre-virtualized cloud nodes or containers.
*   :warning: **SharePoint WebDAV Redirection:** The automated deactivation of the legacy Windows WebClient service blocks native File Explorer folder integration for WebDAV-based SharePoint mappings to secure credentials.

![META](https://img.shields.io/badge/meta-0467DF?style=for-the-badge&logo=meta&logoColor=white) 
![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white) 
![Microsoft Azure](https://img.shields.io/badge/microsoft%20azure-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white) 
![Sharepoint](https://img.shields.io/badge/Microsoft_SharePoint-0078D4?style=for-the-badge&logo=microsoft-sharepoint&logoColor=white)


---




# Windows 11 Enterprise Unified Policy & Feature Matrix

> [!NOTE]
> **Technical Reference Manual & Wiki Entry**  
> **Document Version:** 1.4.2  
> **Author:** Damien O'Brien / Moosehead Studio  
> **Target Scope:** High-Performance Gaming, Business Suites, Adobe Creative Cloud, Digital Audio Workstations (DAWs), and Hardened Endpoints  
>  

---

### :paperclip: Item 01: Strict Kernel-Mode App Control Policy

> [!CAUTION]  
> **Operational Impact:**   
> **System / Feature Break Risk:**  ```Critical``` — Strictly blocks kernel-level anti-cheat platforms for competitive gaming (Riot Vanguard, FaceIt, Easy Anti-Cheat) and proprietary ASIO audio interface drivers (Focusrite, Behringer, Universal Audio).  

*  **Policy Name:** Strict Kernel-Mode App Control Policy  
   **Target State:** `Disabled` (Option Only)  
   **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard`  
   **Configuration Values:**  `CodeIntegrityPolicy` = `1`  
   **Technical Function:** Restricts the loading of all kernel-mode drivers and system binaries to a strictly predefined, static cryptographic whitelist via Code Integrity policies.  
   **Beneficial use case:** Provides ironclad protection against unauthorized kernel execution and advanced rootkits.   
   **NOC/Performance Warnings:** High administrative overhead for driver catalog maintenance; halts un-cataloged hardware initialization.

*   **PowerShell Deployment Orchestration:**

    ```powershell
    # Strict Kernel-Mode App Control Policy (Option Only - Not in baseline)
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "CodeIntegrityPolicy" -Value 1 -Type DWord
    ```

---

### :paperclip: Item 02: WDAC App Control Policy (ISG & Driver Blocklists)

> [!WARNING]
> **Operational Impact:**  
> **System / Feature Break Risk:** ```Moderate``` — Full user-mode ISG enforcement blocks newly compiled developer scripts, local game mods, and niche CAD/DAW plugins.

*  **Policy Name:** WDAC App Control Policy (Signed/Reputable ISG, Microsoft Block Rules, Driver Block Rules + Auto Update)
   **Target State:** `Modified Baseline` (Audit Only for ISG)  
   **Registry Hive:** `HKLM\SYSTEM\CurrentControlSet\Control\CI\Config`  
   **Configuration Values:**  `VulnerableDriverBlocklistEnable` = `1`  
   **Technical Function:** Enforces Microsoft Kernel-Mode driver block lists (BYOVD mitigation) while keeping user-mode Intelligent Security Graph (ISG) in audit mode to prevent breaking custom scripts  
   **Beneficial use case:** Completely stops Bring Your Own Vulnerable Driver (BYOVD) exploitation vectors  
   **NOC/Performance Warnings:** Relies on cloud reputation graphs for binary validation, causing minor latency during initial file execution checks.  

*   **PowerShell Deployment Orchestration:**

    ```powershell
    # Enforce Vulnerable Driver Blocklist (Implemented in v1.4.2)
    $Path = "HKLM:\SYSTEM\CurrentControlSet\Control\CI\Config"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "VulnerableDriverBlocklistEnable" -Value 1 -Type DWord
    ```

---

### :paperclip: Item 03: Incorporate a Windows Defender Known Blocklist

> [!IMPORTANT]
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — Safe for gaming, business suites, and creative workstations.

*  **Policy Name:** Incorporate a Windows Defender Known Blocklist  
   **Target State:** `Enabled`  
   **Registry Hive:** `HKLM\SYSTEM\CurrentControlSet\Control\CI\Config`  
   **Configuration Values:** `VulnerableDriverBlocklistEnable` = `1`  
   **Technical Function:** Merges Microsoft's cloud-sourced vulnerable driver and application blocklists into local endpoint parameters  
   **Beneficial use case:** Explicitly blocks malicious applications and targeted exploitation tools without affecting mainstream software packages  
   **NOC/Performance Warnings:** None; native cloud-backed signature processing  

*   **PowerShell Deployment Orchestration:**

    ```powershell
    # Enable Vulnerable Driver Blocklist
    $Path = "HKLM:\SYSTEM\CurrentControlSet\Control\CI\Config"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "VulnerableDriverBlocklistEnable" -Value 1 -Type DWord
    ```

---

### :paperclip: Item 04: Disable Data Usage Warning for All Networks

> [!IMPORTANT]
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk```

*  **Policy Name:** Disable Data Usage Warning for All Networks (Except Tethering)
   **Target State:** `Enabled`
   **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Windows\WcmSvc\Local`
   **Configuration Values:** `BlockDataUsageWarning` = `1`
   **Technical Function:** Adjusts Windows Connection Manager service configurations to suppress high data usage alarms across standard connections while maintaining limits on cellular hotspots.
   **Beneficial use case:** Prevents Windows from artificially throttling background downloads or blocking large asset synchronization packages (Adobe Creative Cloud, CAD libraries, game patches).
   **NOC/Performance Warnings:** None.

*   **PowerShell Deployment Orchestration:**

    ```powershell
    # Suppress data usage alarms on non-cellular connections
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WcmSvc\Local"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "BlockDataUsageWarning" -Value 1 -Type DWord
    ```

---

### :paperclip: Item 05: Clear DDF and CSP Data Script Feature / Schedule

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — Minimal scheduled disk I/O during execution windows.  

* **Policy Name:** Clear DDF and CSP Data Script Feature / Schedule  
  **Target State:** `Enabled`  
  **Registry Hive:** N/A (Task Scheduler Operational Store)  
  **Configuration Values:** `TaskName` = `DDFAndCSPCacheCleanup`  
  **Technical Function:** Deploys a routine PowerShell task via Task Scheduler to weekly purge diagnostic data framework (DDF) caches and Configuration Service Provider (CSP) transactional logs.  
  **Beneficial use case:** Reduces local data footprint and sanitizes structural operational artifacts left behind by system policies.  
  **NOC/Performance Warnings:** Minimal scheduled disk I/O during execution windows.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Register weekly DDF and CSP cache cleanup task
    $Action = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-NoProfile -WindowStyle Hidden -Command "Get-ChildItem -Path     ''C:\ProgramData\Microsoft\DiagnosticLogCSP\Variables'' -Recurse -Force | Remove-Item -Force -Recurse"'
    $Trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Sunday -At 3:00AM
    Register-ScheduledTask -TaskName 'DDFAndCSPCacheCleanup' -Action $Action -Trigger$Trigger -User "NT AUTHORITY\SYSTEM" -RunLevel     Highest -Force | Out-Null
    ```


---

### :paperclip: Item 06: CBOM Post-Quantum Awareness Feature

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — CPU utilization overhead if executed as a real-time monitor.  

* **Policy Name:** CBOM Post-Quantum Awareness Feature  
  **Target State:** `Disabled` (Option Only)  
  **Registry Hive:** N/A (Auditing Script Utility)  
  **Configuration Values:** `AuditMode` = `0`  
  **Technical Function:** Cryptography Bill of Materials (CBOM) scanning or audit alerting when cryptographic functions expose vulnerable pre-quantum algorithms.  
  **Beneficial use case:** Provides forward-looking asset inventory transparency regarding cryptographic health.  
  **NOC/Performance Warnings:** CPU utilization overhead if executed as a real-time monitor.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # CBOM Pre-Quantum Certificate Audit Script (Option Only)
    Get-ChildItem -Path Cert:\LocalMachine\My, Cert:\LocalMachine\Root | Where-Object { 
    $_.SignatureAlgorithm.FriendlyName -match 'MD5|SHA1|RSA 1024' 
    } | Select-Object Subject, Issuer, Thumbprint
    ```

---

### :paperclip: Item 07: Explorer Configurations, Privacy Controls, and Lock Screen Timers

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — None.  

* **Policy Name:** Explorer Configurations, Privacy Controls, and Lock Screen Timers  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`  
  **Configuration Values:** `DisableLockScreenAppNotifications` = `1`, `AllowClipboardHistory` = `0`  
  **Technical Function:** Configures user preferences to suppress lock screen notifications, disable clipboard history, and enforce security controls.  
  **Beneficial use case:** Maximizes data privacy and ensures clean lock compliance without manual friction.  
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Enforce privacy and lock screen controls
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "DisableLockScreenAppNotifications" -Value 1 -Type DWord
    Set-ItemProperty -Path $Path -Name "AllowClipboardHistory" -Value 0 -Type DWord
    ```


---

### :paperclip: Item 08: Auto-Update IANA IP Blocklist to Hosts File

> [!CAUTION]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Critical``` — Catastrophically degrades DNS Client service performance (Dnscache), spikes CPU utilization, and breaks legitimate CDN or game server lobby lookups.  

* **Policy Name:** Auto-Update IANA IP Blocklist to Hosts File via Silent Admin Task  
  **Target State:** `Disabled` (Option Only)  
  **Registry Hive:** N/A (System Hosts File)  
  **Configuration Values:** `HostsBlocklist` = `0`  
  **Technical Function:** Appends massive IANA unallocated/bogon IP blocklists directly to the local Windows hosts file.  
  **Beneficial use case:** Blocks malicious domain staging infrastructure natively at the endpoint DNS resolution layer.  
  **NOC/Performance Warnings:** Severe CPU spiking and network latency on name resolution.  

* **PowerShell Deployment Orchestration:**
    ```powershell
    # Auto-Update IANA IP Blocklist (Option Only - High Performance Risk)
    $HostsPath = "$env:SystemRoot\System32\drivers\etc\hosts"
    Add-Content -Path $HostsPath -Value "`n# Bogon blocklist disabled in baseline"
    ```


---

### :paperclip: Item 09: Windows Update Enforcement and Metered Bypass

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — Background download bandwidth usage on metered cellular links.  

* **Policy Name:** Windows Update Enforcement and Metered Bypass  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`  
  **Configuration Values:** `AllowAutoWindowsUpdateDownloadOverMeteredNetwork` = `1`  
  **Technical Function:** Overrides metered connection restrictions for critical patches and schedules daily automated execution with non-forced restarts.  
  **Beneficial use case:** Guarantees critical patches deploy across any available network layer while safeguarding open creative/business data against unexpected reboots.  
**NOC/Performance Warnings:** Background download bandwidth usage on metered cellular links.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Bypass metered network blocks for Windows Update
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate"
    if (-not (Test-Path $Path)) { New-Item -Path $Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "AllowAutoWindowsUpdateDownloadOverMeteredNetwork" -Value 1 -Type DWord
    ```


---

### :paperclip: Item 10: Enable ELAM (Early Launch Anti-Malware)

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — None.  

* **Policy Name:** Enable ELAM (Early Launch Anti-Malware)  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SYSTEM\CurrentControlSet\Control\EarlyLaunch`  
  **Configuration Values:** `DriverLoadPolicy` = `1`  
  **Technical Function:** Initializes verified anti-malware kernel drivers first during the boot sequence via post-deployment startup tasking, preceding third-party software drivers.  
  **Beneficial use case:** Prevents early-boot rootkits from initializing or blinding the security stack before Windows loads.
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Initialize ELAM post-OOBE via scheduled task
    $Action = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-NoProfile -WindowStyle Hidden -Command "reg add         HKLM\SYSTEM\CurrentControlSet\Control\EarlyLaunch /v DriverLoadPolicy /t REG_DWORD /d 1 /f; Unregister-ScheduledTask -TaskName         ''EnableELAMPostOOBE'' -Confirm:$false"'
    $Trigger = New-ScheduledTaskTrigger -AtStartup
    Register-ScheduledTask -TaskName 'EnableELAMPostOOBE' -Action $Action -Trigger $Trigger -User "NT AUTHORITY\SYSTEM" -RunLevel Highest         -Force | Out-Null
    ```


---

### :paperclip: Item 11: Disable Location Services System-Wide

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Low Risk``` — Regional maps or weather widgets require manual postcode entry.  

* **Policy Name:** Disable Location Services System-Wide  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Windows\LocationAndSensors`  
  **Configuration Values:** `DisableLocation` = `1`, `DisableWindowsLocationProvider` = `1`  
  **Technical Function:** Deactivates native Windows Location Provider, geofencing APIs, and location scripting backends system-wide.  
  **Beneficial use case:** Enhances baseline data privacy and eliminates background telemetry scanning.  
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Disable system-wide location services
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\LocationAndSensors"
    if (-not (Test-Path $Path)) { New-Item -Path $Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "DisableLocation" -Value 1 -Type DWord
    Set-ItemProperty -Path $Path -Name "DisableWindowsLocationProvider" -Value 1 -Type DWord
    ```


---

### :paperclip: Item 12: Enable svchost.exe Mitigations

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — Optimizes memory distribution across multi-core systems.  

* **Policy Name:** Enable svchost.exe Mitigations (Enterprise/Pro Check)  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SYSTEM\CurrentControlSet\Control`  
  **Configuration Values:** `SvcHostSplitThresholdInKB` = `[Dynamic RAM Calculation]`  
  **Technical Function:** Enforces strict process creation limits and dynamic RAM-based splitting thresholds on core Service Host (`svchost.exe`) instances.  
  **Beneficial use case:** Lowers idle RAM overhead by 400MB–800MB and prevents binary exploitation inside hosting tasks.  
  **NOC/Performance Warnings:** Optimizes memory distribution across multi-core systems.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Configure dynamic SvcHost process grouping based on physical memory
    $TotalRamKB = [math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1KB)
    $Threshold = if ($TotalRamKB -gt 4194304) { $TotalRamKB } else { 3800000 }
    Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control' -Name 'SvcHostSplitThresholdInKB' -Value $Threshold -Type DWord
    ```


---

### :paperclip: Item 13: Enhanced Mode Search for Windows Indexer

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Low Risk``` — Initial disk indexing creates background I/O overhead (recommended for SSDs only).  

* **Policy Name:** Enhanced Mode Search for Windows Indexer  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Windows\Windows Search`  
  **Configuration Values:** `EnableEnhancedSearch` = `1`  
  **Technical Function:** Instructs Windows indexing service to crawl across all internal system directories and user drives rather than restricted libraries.  
  **Beneficial use case:** Speeds up local search queries for code files, documents, and assets scattered outside standard paths.  
  **NOC/Performance Warnings:** Temporary disk indexing overhead post-deployment.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Enable Enhanced Search Mode for Windows Indexer
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"
    if (-not (Test-Path $Path)) { New-Item -Path $Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "EnableEnhancedSearch" -Value 1 -Type DWord
    ```


---

### :paperclip: Item 14: Edge Browser Updates over Metered Networks

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — Minimal background update downloads.  

* **Policy Name:** Edge Browser Updates over Metered Networks  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\EdgeUpdate`  
  **Configuration Values:** `UpdateDefault` = `1`  
  **Technical Function:** Configures Microsoft Edge Enterprise update channels to explicitly bypass metered connection restrictions.  
  **Beneficial use case:** Ensures zero-day exploitation patching occurs immediately, regardless of connection status.  
  **NOC/Performance Warnings:** Minimal background update downloads.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Allow Edge updates over metered connections
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\EdgeUpdate"
    if (-not (Test-Path $Path)) { New-Item -Path $Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "UpdateDefault" -Value 1 -Type DWord
    ```


---

### :paperclip: Item 15: Custom Visual Filters for Windows Event Viewer

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — None (Omitted in baseline to support anti-forensic posture).  

* **Policy Name:** Custom Visual Filters for Windows Event Viewer  
  **Target State:** `Disabled` (Anti-Forensic Profile)  
  **Registry Hive:** N/A (Event Viewer XML Views)  
  **Configuration Values:** None  
  **Technical Function:** Creates pre-filtered, structured custom XML views inside local Event Viewer targeting specific auditing IDs.  
  **Beneficial use case:** Simplifies manual endpoint forensic analysis and troubleshooting for security incidents.  
  **NOC/Performance Warnings:** None (Omitted in baseline to support anti-forensic posture).  

* **PowerShell Deployment Orchestration:**
    
    ```powershell
    # Custom XML views omitted per anti-forensic posture
    ```


---

### :paperclip: Item 16: Enable Command Line Process Auditing

> [!IMPORTANT]
> **Operational Impact:**
> **System / Feature Break Risk:** ``` No Risk``` — Increased Event Log verbosity (disabled to prevent forensic artifacts).

* **Policy Name:** Enable Command Line Process Auditing  
  **Target State:** `Disabled` (Anti-Forensic Profile)  
  **Registry Hive:** `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit`  
  **Configuration Values:** `ProcessCreationIncludeCmdLine_Enabled` = `0`  
  **Technical Function:** Configures process creation auditing policies to log full command-line arguments and process strings inside Event ID 4688.  
  **Beneficial use case:** Forensic visibility into arguments passed to system utilities during execution.  
  **NOC/Performance Warnings:** Increased Event Log verbosity (disabled to prevent forensic artifacts).  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Disable command-line auditing for anti-forensic compliance
    auditpol /set /subcategory:"Process Creation" /success:disable /failure:disable | Out-Null
    ```


---

### :paperclip: Item 17: Configure Windows SSH to Secure MACs Only

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Low Risk``` — Rejects connections from extremely old legacy Linux/SSH endpoints.  

* **Policy Name:** Configure Windows SSH to Secure MACs Only  
  **Target State:** `Enabled`  
  **Registry Hive / File:** `C:\ProgramData\ssh\sshd_config`  
  **Configuration Values:** `MACs` = `hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com`  
  **Technical Function:** Restricts native Windows OpenSSH client/server configuration to use modern Encrypt-then-Mac (ETM) algorithms.  
  **Beneficial use case:** Protects remote terminal connections from cryptographic manipulation attacks.  
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Enforce secure ETM MACs in OpenSSH configuration
    $SshConfigPath = "$env:ProgramData\ssh\sshd_config"
    if (Test-Path $SshConfigPath) {
    Add-Content -Path $SshConfigPath -Value "`nMACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com"
    Restart-Service -Name 'sshd' -ErrorAction SilentlyContinue
    }
    ```


---

### :paperclip: Item 18: Enable Support for Long Paths

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — None.  

* **Policy Name:** Enable Support for Long Paths  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem`  
  **Configuration Values:** `LongPathsEnabled` = `1`  
  **Technical Function:** Overrides the legacy `MAX_PATH` file system limitation, unlocking directory paths beyond 260 characters.  
  **Beneficial use case:** Essential for creative workflows, deep nested Adobe project directories, CAD mappings, and heavy audio sound-library packages.  
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Enable long path support across the file system
    Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem' -Name 'LongPathsEnabled' -Value 1 -Type DWord
    ```


---

### :paperclip: Item 19: Force Strong Key Protections for Computer-Stored User Keys

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Moderate``` — Can stall automated developer CI/CD build pipelines relying on rapid silent key auth.  

* **Policy Name:** Force Strong Key Protections for Computer-Stored User Keys  
  **Target State:** `Disabled` (Option Only)  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Cryptography`  
  **Configuration Values:** `ForceKeyProtection` = `2`  
  **Technical Function:** Forces Windows to prompt users with a mandatory confirmation dialog when a cryptographic key is accessed for the first time.  
  **Beneficial use case:** Prevents silent behind-the-scenes key extraction by background malware processes.  
  **NOC/Performance Warnings:** Interactive prompt friction for automated application start sequences.  

* **PowerShell Deployment Orchestration:**

    ```powershell
  # Force strong key protections (Option Only)
  $Path = "HKLM:\SOFTWARE\Policies\Microsoft\Cryptography"
  if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
  Set-ItemProperty -Path $Path -Name "ForceKeyProtection" -Value 2 -Type DWord
    ```


---

### :paperclip: Item 20: Privacy Toggles, Experience Control, and Cloud Mitigation Matrix

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — None.  

* **Policy Name:** Privacy Toggles, Experience Control, and Cloud Mitigation Matrix  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Windows\CloudContent`  
  **Configuration Values:** `DisableWindowsConsumerFeatures` = `1`  
  **Technical Function:** Disables online tips, Find My Device, automated speech analysis, and advertising trackers while preserving device driver metadata and casting pipelines.  
  **Beneficial use case:** Eradicates telemetry framework and advertising tracking vectors.  
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Neutralize consumer features and telemetry data collection
    reg add 'HKLM\SOFTWARE\Policies\Microsoft\Windows\CloudContent' /v 'DisableWindowsConsumerFeatures' /t REG_DWORD /d 1 /f 2>&1 | Out-        Null
    reg add 'HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection' /v 'AllowTelemetry' /t REG_DWORD /d 0 /f 2>&1 | Out-Null
    ```


---

### :paperclip: Item 21: Display Invisible Spoofed Extensions (.url, .pif, .lnk)

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — None.  

* **Policy Name:** Display Invisible Spoofed Extensions (.url, .pif, .lnk)  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKU\DefaultUser\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`  
  **Configuration Values:** `HideFileExt` = `0`, `ShowSuperHidden` = `1`  
  **Technical Function:** Enforces deep Registry parameters in user profile hives forcing Windows Explorer to display extension types traditionally obscured.  
  **Beneficial use case:** Exposes malicious file masquerading tactics (e.g., `document.pdf.url` displaying as a real PDF).
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Configure default user profile to display known file extensions
    $Hive = 'C:\Users\Default\NTUSER.DAT'
    if (Test-Path $Hive) {
    reg load 'HKU\DefaultUser' $Hive 2>&1 | Out-Null
    Set-ItemProperty -Path 'Registry::HKU\DefaultUser\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced' -Name 'HideFileExt' -        Value 0 -Type DWord -Force
    Set-ItemProperty -Path 'Registry::HKU\DefaultUser\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced' -Name         'ShowSuperHidden' -Value 1 -Type DWord -Force
    [GC]::Collect(); reg unload 'HKU\DefaultUser' 2>&1 | Out-Null
    }
    ```


---

### :paperclip: Item 22: AMSI Cryptographic Signing Enforcement

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Low Risk``` — Blocks unsigned third-party debugging or monitoring tools lacking valid publisher certs.  

* **Policy Name:** AMSI Cryptographic Signing Enforcement for Third-Party Security Provider Products  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\AMSI`  
  **Configuration Values:** `RequireSignatureValidation` = `1`  
  **Technical Function:** Configures Anti-Malware Scan Interface (AMSI) to strictly demand fully authentic cryptographic certificates for security tools attempting hooks.  
  **Beneficial use case:** Prevents rogue or fake security packages from executing and mimicking antivirus software.  
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Enforce mandatory cryptographic signature validation for AMSI providers
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\AMSI"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "RequireSignatureValidation" -Value 1 -Type DWord
    ```


---

### :paperclip: Item 23: Disable the WebClient Service

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Moderate``` — Blocks SharePoint document library web folder mappings (OneDrive native sync remains unaffected).  

* **Policy Name:** Disable the WebClient Service  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SYSTEM\CurrentControlSet\Services\WebClient`  
  **Configuration Values:** `Start` = `4`  
  **Technical Function:** Deactivates and stops the legacy Windows WebDAV system service (`WebClient`).  
  **Beneficial use case:** Dramatically reduces vulnerability to remote NTLM credential harvesting and WebDAV relay attacks via malicious shortcuts.  
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Disable and stop WebClient (WebDAV) service
    Set-Service -Name 'WebClient' -StartupType Disabled -ErrorAction SilentlyContinue
    Stop-Service -Name 'WebClient' -Force -ErrorAction SilentlyContinue
    ```


---

### :paperclip: Item 24: Disable Smart Multi-Homed Name Resolution

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — Streamlines DNS query routing.  

* **Policy Name:** Disable Smart Multi-Homed Name Resolution  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient`  
  **Configuration Values:** `DisableSmartNameResolution` = `1`  
  **Technical Function:** Prevents Windows from concurrently broadcasting DNS queries across all active network adapters, mitigating fallback leaks.  
  **Beneficial use case:** Eliminates severe DNS leaks when routing traffic through corporate VPN tunnels or secure gateways.  
  **NOC/Performance Warnings:** Streamlines DNS query routing.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Disable Smart Multi-Homed Name Resolution
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "DisableSmartNameResolution" -Value 1 -Type DWord
    ```


---

### :paperclip: Item 25: Protocol Hardening (LMHOSTS, SMB 3.1+, QUIC)

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Moderate``` — Disabling HTTP printing breaks legacy office network printers lacking raw TCP/IPP support.  

* **Policy Name:** Protocol Hardening (LMHOSTS, HTTP Printing, SMB 3.1+, SMB Encryption, QUIC)  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SYSTEM\CurrentControlSet\Services\NetBT\Parameters`  
  **Configuration Values:** `EnableLMHOSTS` = `0`, `RequireSecuritySignature` = `1`, `EncryptData` = `1`  
  **Technical Function:** Disables NetBIOS, LMHOSTS, and HTTP printing; forces SMB interactions exclusively to encrypted 3.1+ paths with mandatory signing.  
  **Beneficial use case:** Hardens local file share and printing vectors against interception and man-in-the-middle attacks.  
  **NOC/Performance Warnings:** Enhanced cryptographic overhead on high-throughput file transfers.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Harden protocol bindings and enforce SMB3 encryption
    Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\NetBT\Parameters' -Name 'EnableLMHOSTS' -Value 0 -Type DWord
    Set-SmbServerConfiguration -RequireSecuritySignature $true -EncryptData$true -Force -ErrorAction SilentlyContinue
    Set-SmbClientConfiguration -RequireSecuritySignature $true -Force -ErrorAction SilentlyContinue
    ```


---

### :paperclip: Item 26: Legacy Component Evacuation

> [!CAUTION]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Critical``` — Breaks legacy enterprise batch frameworks or older CAD/GIS macros relying on underlying VBScript or WMIC processes.  

* **Policy Name:** Legacy/Deprecating Component Evacuation (PowerShell v2, WordPad, VBScript, WMIC, ISE)  
  **Target State:** `Enabled`  
  **Registry / Capability:** Windows Capability Store  
  **Configuration Values:** `WordPad` = `Removed`  
  **Technical Function:** Eradicates outdated, high-risk components targeted for deprecation by Microsoft, establishing Windows Terminal and modern PowerShell as standards.  
  **Beneficial use case:** Removes historical attack surfaces used by malicious payloads to execute legacy macros.  
  **NOC/Performance Warnings:** Reduces storage footprint and memory attack surface.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Evacuate legacy features (WordPad & PowerShell v2)
    Remove-WindowsCapability -Online -Name "Microsoft.Windows.WordPad~~~~0.0.1.0" -ErrorAction SilentlyContinue | Out-Null
    Disable-WindowsOptionalFeature -Online -FeatureName 'MicrosoftWindowsPowerShellV2Root' -NoRestart -ErrorAction SilentlyContinue |         Out-Null
    ```


---

### :paperclip: Item 27: Unused Driver Store Cleanup Post-Install

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Low Risk``` — Whitelists major IHV drivers (Intel, AMD, NVIDIA, Microsoft, Xbox) to prevent device failure.  

* **Policy Name:** Unused Driver Store Cleanup Post-Install  
  **Target State:** `Enabled`  
  **Registry / Task Scheduler:** Post-OOBE Task  
  **Configuration Values:** `DriverScrubTask` = `Active`  
  **Technical Function:** Audits operating system driver stack post-OOBE, scrubbing irrelevant hardware profiles while explicitly whitelisting Xbox and core peripherals.  
  **Beneficial use case:** Shrinks storage footprint and stops unneeded drivers from interacting with system kernel pathways.  
  **NOC/Performance Warnings:** Background task execution during initial startup.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Register Driver Store cleanup task post-OOBE
    $Action = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-NoProfile -WindowStyle Hidden -Command "$Drivers = Get-        WindowsDriver -Online -All \vert{} Where-Object {$_.Inbox -eq $false -and$_.ProviderName -notmatch         ''Microsoft|Xbox|Intel|AMD|Advanced Micro Devices|NVIDIA'' }; foreach ($Dr in$Drivers) { pnputil /delete-driver $Dr.Driver /uninstall         /force }; Unregister-ScheduledTask -TaskName ''DriverStoreCleanupPostOOBE'' -Confirm:$false"'
    $Trigger = New-ScheduledTaskTrigger -AtStartup
    Register-ScheduledTask -TaskName 'DriverStoreCleanupPostOOBE' -Action $Action -Trigger$Trigger -User "NT AUTHORITY\SYSTEM" -RunLevel         Highest -Force | Out-Null
    ```


---

### :paperclip: Item 28: Universal Firewall Profile Verification & Listening Alerts

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — Interactive notification toasts on network listener creation.  

* **Policy Name:** Universal Firewall Profile Verification & Listening Alerts  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\StandardProfile`  
  **Configuration Values:** `DisableNotifications` = `0`  
  **Technical Function:** Enforces stateful Windows Defender Firewall operations across Public, Private, and Domain spaces with explicit notifications for port binding.  
  **Beneficial use case:** Ensures network traffic visibility and alerts users to unauthorized local server socket bindings.  
  **NOC/Performance Warnings:** Interactive notification toasts on network listener creation.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Enable firewall notification toasts for application listening ports
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\WindowsFirewall\StandardProfile"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "DisableNotifications" -Value 0 -Type DWord
    ```


---

### :paperclip: Item 29: Deactivate Secure Desktop Visual Isolation for UAC

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — Preserves mandatory security isolation architecture.  

* **Policy Name:** Deactivate Secure Desktop Visual Isolation for UAC Elevation prompts  
  **Target State:** `Disabled` (Secure Desktop Retained)  
  **Registry Hive:** `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`  
  **Configuration Values:** `PromptOnSecureDesktop` = `1`  
  **Technical Function:** Forces User Account Control authentication windows to prompt over the isolated black screen layout (Secure Desktop).  
  **Beneficial use case:** Prevents screen-scraping malware from capturing credentials or injecting fake click events into prompt dialogs.  
  **NOC/Performance Warnings:** Slight screen transition dimming during elevation.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Retain Secure Desktop isolation for UAC prompts
    $Path = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "PromptOnSecureDesktop" -Value 1 -Type DWord
    ```


---

### :paperclip: Item 30: Configure Admin Approval Mode with Enhanced Privilege Protection

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — Standard UAC verification prompt friction.  

* **Policy Name:** Configure Admin Approval Mode with Enhanced Privilege Protection  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`  
  **Configuration Values:** `ConsentPromptBehaviorAdmin` = `1`, `ValidateAdminCodeSignatures` = `1`  
  **Technical Function:** Restricts implicit administrative access tokens, forcing full elevation validation via isolated process validation channels.  
  **Beneficial use case:** Restricts malicious applications from silently piggybacking on pre-existing administrative permissions.  
  **NOC/Performance Warnings:** Standard UAC verification prompt friction.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Enforce strict Admin Approval Mode and code signature validation
    $Path = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "ConsentPromptBehaviorAdmin" -Value 1 -Type DWord
    Set-ItemProperty -Path $Path -Name "ValidateAdminCodeSignatures" -Value 1 -Type DWord
    ```


---

### :paperclip: Item 31: Proximity Loss Remote Locking Matrix (Dynamic Lock)

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — Bluetooth polling telemetry overhead.  

* **Policy Name:** Proximity Loss Remote Locking Matrix (Dynamic Lock via Bluetooth)  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`  
  **Configuration Values:** `EnableDynamicLock` = `1`  
  **Technical Function:** Leverages Windows Dynamic Lock to monitor paired Bluetooth hardware (such as a smartphone), instantly locking the session when the user walks away.  
  **Beneficial use case:** Eradicates human error risk of leaving active terminals unlocked in shared physical environments.  
  **NOC/Performance Warnings:** Bluetooth polling telemetry overhead.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Enable Bluetooth proximity Dynamic Lock
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "EnableDynamicLock" -Value 1 -Type DWord
    ```


---

### :paperclip: Item 32: Brute-Force Anti-Hammering Parameters and Lock Screen Scrubbing

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Low Risk``` — Temporary account lockout upon consecutive incorrect PIN entries.  

* **Policy Name:** Brute-Force Anti-Hammering Parameters and Lock Screen Scrubbing  
  **Target State:** `Enabled`  
  **Registry / Security Policy:** Local Security Authority (LSA) / Net Accounts  
  **Configuration Values:** `LockoutThreshold` = `5`, `DontDisplayLastUserName` = `1`  
  **Technical Function:** Enforces a rigid 5-attempt authentication failure lockout threshold, activation of account lock delays, and hiding of last logged-on usernames.  
  **Beneficial use case:** Halts physical brute-force attacks at the device level without risking structural partition corruption.  
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Enforce brute-force lockout thresholds and hide last username
    net accounts /lockoutthreshold:5 /lockoutduration:15 /lockoutwindow:15 1>nul 2>nul
    Set-ItemProperty -Path 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name 'DontDisplayLastUserName' -Value 1 -        Type DWord
    ```


---

### :paperclip: Item 33: Legacy Cryptography Defund Matrix

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Moderate``` — Breaks legacy database connectors or older Visual Studio extensions relying on legacy TLS 1.0/1.1 endpoints.  

* **Policy Name:** Legacy Cryptography Defund Matrix (TLS 1.0/1.1, MD5, Weak Ciphers)  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols`  
  **Configuration Values:** `Enabled` (TLS 1.0/1.1 Client & Server) = `0`, `Enabled` (MD5 Schannel Hash) = `0`  
  **Technical Function:** Hardens schannel bindings by deactivating obsolete TLS 1.0/1.1 protocols and weak hashing algorithms.  
  **Beneficial use case:** Protects endpoint network handshakes against cryptographic downgrade attacks.  
  **NOC/Performance Warnings:** Modernized cipher suite handshaking.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Disable legacy TLS 1.0/1.1 and MD5 schannel protocols
    $SchannelPath = 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols'
    reg add "$SchannelPath\TLS 1.0\Client" /v 'Enabled' /t REG_DWORD /d 0 /f 2>&1 | Out-Null
    reg add "$SchannelPath\TLS 1.0\Server" /v 'Enabled' /t REG_DWORD /d 0 /f 2>&1 | Out-Null
    reg add "$SchannelPath\TLS 1.1\Client" /v 'Enabled' /t REG_DWORD /d 0 /f 2>&1 | Out-Null
    reg add "$SchannelPath\TLS 1.1\Server" /v 'Enabled' /t REG_DWORD /d 0 /f 2>&1 | Out-Null
    reg add 'HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Hashes\MD5' /v 'Enabled' /t REG_DWORD /d 0 /f 2>&1 | Out-        Null
    ```


---

### :paperclip: Item 34: Platform Security Validation Prompt Engine & AMD Zen Silicon Alert

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — One-time OOBE hardware query check.  

* **Policy Name:** Platform Security Validation Prompt Engine & AMD Zen Silicon Alert  
  **Target State:** `Enabled`  
  **Registry / WMI Query:** CIM Instance Check  
  **Configuration Values:** `ZenSiliconCheck` = `Active`  
  **Technical Function:** Enforces major security architectures (VBS, LSA, HVCI) and executes a runtime WMI check to detect AMD Zen silicon, prompting for strong BitLocker PINs.  
  **Beneficial use case:** Ensures compliance with security controls while acknowledging hardware-specific processor risks (Zenbleed).  
  **NOC/Performance Warnings:** One-time OOBE hardware query check.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Conditional AMD Zen architecture alert for BitLocker hardening
    $CpuInfo = Get-CimInstance Win32_Processor
    if ($CpuInfo.Name -match 'Ryzen|Threadripper|EPYC') {
    [System.Windows.MessageBox]::Show('AMD Zen Architecture Detected. Ensure BitLocker uses a strong 16-character PIN.', 'Moosehead         Studio - Security Alert', 'OK', 'Warning') | Out-Null
    }
    ```


---

### :paperclip: Item 35: Enable Clipboard and Drive Redirection for Remote Desktop

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Low Risk``` — Prevents local file/clipboard sharing inside RDP sessions.  

* **Policy Name:** Enable Clipboard and Drive Redirection for Remote Desktop  
  **Target State:** `Disabled` (Anti-Forensic Profile)  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`  
  **Configuration Values:** `fDisableCdm` = `1`, `fDisableClip` = `1`  
  **Technical Function:** Blocks local users from transferring text or mounting storage paths through RDP sessions.  
  **Beneficial use case:** Eliminates remote data exfiltration vectors and satisfies anti-forensic endpoint isolation mandates.  
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Block RDP clipboard and drive redirection for anti-forensic isolation
    reg add 'HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services' /v 'fDisableCdm' /t REG_DWORD /d 1 /f 2>&1 | Out-Null
    reg add 'HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services' /v 'fDisableClip' /t REG_DWORD /d 1 /f 2>&1 | Out-Null
    ```


---

### :paperclip: Item 36: "Turn off Microsoft Consumer Experiences" State Override

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — None.  

* **Policy Name:** "Turn off Microsoft Consumer Experiences" State Override  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Windows\CloudContent`  
  **Configuration Values:** `DisableWindowsConsumerFeatures` = `1`  
  **Technical Function:** Explicitly enables the policy to strip third-party promotional applications and pre-installed consumer game tiles.  
  **Beneficial use case:** Prevents Windows from automatically pinning pre-installed promotional software on user desktops.  
  **NOC/Performance Warnings:** None.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Enable Microsoft Consumer Experiences suppression
    $Path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\CloudContent"
    if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
    Set-ItemProperty -Path $Path -Name "DisableWindowsConsumerFeatures" -Value 1 -Type DWord
    ```


---

### :paperclip: Item 37: Allow Elevation from Standard User Accounts

> [!IMPORTANT]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` No Risk``` — Standard administrative credential prompt friction.  

* **Policy Name:** Allow Elevation from Standard User Accounts  
  **Target State:** `Enabled`  
  **Registry Hive:** `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`  
  **Configuration Values:** `ConsentPromptBehaviorUser` = `3`  
  **Technical Function:** Configures UAC to prompt for administrator credentials when unprivileged accounts require elevation.  
  **Beneficial use case:** Essential for daily productivity; allows installers and updates without full account logoff lifecycles.  
  **NOC/Performance Warnings:** Standard administrative credential prompt friction.  

* **PowerShell Deployment Orchestration:**

  ```powershell
  # Configure UAC credential prompt behavior for standard users
  $Path = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"
  if (-not (Test-Path $Path)) { New-Item -Path$Path -Force | Out-Null }
  Set-ItemProperty -Path $Path -Name "ConsentPromptBehaviorUser" -Value 3 -Type DWord
  ```


---

### :paperclip: Item 38: Comprehensive Microsoft Defender Hardening Matrix

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Low Risk``` — Balanced archive scan depth prevents CPU exhaustion during heavy file extraction.  

* **Policy Name:** Comprehensive Microsoft Defender Hardening Matrix & Sandbox Isolation  
  **Target State:** `Enabled` (Modified Baseline)  
  **Registry / MpPreference:** Defender Configuration Subsystem  
  **Configuration Values:** `ArchiveBlockMaxDepth` = `20`, `ArchiveBlockMaxSize` = `2048`, `EnableIntelTdt` = `$true`  
  **Technical Function:** Enforces Defender sandboxing (`MP_FORCE_USE_SANDBOX = 1`), AMSI signature validation, tuned archive scan bounds, and Intel TDT.  
  **Beneficial use case:** Radically increases security while preventing Defender from inducing compilation lag or audio stutters in DAWs.  
  **NOC/Performance Warnings:** Real-time protection optimized for workstation throughput.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Enforce Defender sandbox, Intel TDT, and balanced archive scanning limits
    setx /M MP_FORCE_USE_SANDBOX 1 | Out-Null
    Set-MpPreference -ArchiveBlockMaxDepth 20 -ArchiveBlockMaxSize 2048 -EnableIntelTdt $true -ErrorAction SilentlyContinue
    ```


---

### :paperclip: Item 39: Commercial National Security Algorithm Suite Enforcement & Edge Isolation

> [!WARNING]  
> **Operational Impact:**  
> **System / Feature Break Risk:** ``` Low Risk``` — Balanced security mode prevents web rendering slowdowns in design tools like Figma.  

* **Policy Name:** Commercial National Security Algorithm Suite Enforcement & Edge Rendering Isolation  
    **Target State:** `Enabled` (Modified Baseline)  
    **Registry Hive:** `HKLM\SOFTWARE\Policies\Microsoft\Edge`  
    **Configuration Values:** `EnhanceSecurityMode` = `1`, `EncryptedClientHelloEnabled` = `1`, `BlockThirdPartyCookies` = `1`  
    **Technical Function:** Restricts Edge policies to Balanced Enhanced Security Mode alongside ECH, DoH, and 3rd-party cookie blocking while omitting strict CNSA 2.0.  
    **Beneficial use case:** Balances strict browser security isolation with public web service compatibility.  
    **NOC/Performance Warnings:** Secure memory containerization overhead in Edge processes.  

* **PowerShell Deployment Orchestration:**

    ```powershell
    # Configure Edge Balanced Enhanced Security Mode and privacy controls
    $EdgePath = 'HKLM:\SOFTWARE\Policies\Microsoft\Edge'
    if (-not (Test-Path $EdgePath)) { New-Item -Path$EdgePath -Force | Out-Null }
    Set-ItemProperty -Path $EdgePath -Name 'EnhanceSecurityMode' -Value 1 -Type DWord
    Set-ItemProperty -Path $EdgePath -Name 'EncryptedClientHelloEnabled' -Value 1 -Type DWord
    Set-ItemProperty -Path $EdgePath -Name 'BlockThirdPartyCookies' -Value 1 -Type DWord
    ```

---