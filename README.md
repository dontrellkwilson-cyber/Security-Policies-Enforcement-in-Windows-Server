# Security Policies Enforcement in Windows Server

<p align="center">
  <strong>Group Policy Management, Password & Account Lockout Policies, File System Auditing, and Microsoft Defender Antivirus Controls</strong>
</p>

---

## Objective

The objective of this lab was to implement and verify core **security policy enforcement mechanisms** on **Windows Server 2022** using **Group Policy Management (GPO)**.

The workflow included configuring domain-wide password and account lockout policies, enabling file system object access auditing and inspecting Event ID 4663 logs in Event Viewer, and applying Microsoft Defender Antivirus scanning policies.

## Skills Demonstrated

- Group Policy Management (`Default Domain Policy` editing and `gpupdate`)
- Password and account lockout policy hardening
- Advanced Audit Policy Configuration (`Audit File System`)
- NTFS object-level auditing and Event Viewer analysis (Event ID `4663`)
- Microsoft Defender Antivirus Group Policy administration
- Windows Server 2022 security policy documentation

## Lab Environment

| Component | Details |
|---|---|
| Domain Controller / Workstation | `ZYWIN01` (Windows Server 2022) |
| Active Directory Domain | `mycompany.com` |
| Group Policy Object | `Default Domain Policy` |
| Audited Directory | `C:\Data` |

## Tools Used

| Tool | Purpose |
|---|---|
| **Server Manager** | Accessed Group Policy Management and Event Viewer |
| **Group Policy Management Editor** | Configured password, lockout, audit, and Microsoft Defender Antivirus policies |
| **Windows PowerShell** | Forced policy refreshes on-demand using `gpupdate` |
| **File Explorer** | Created `C:\Data` and configured NTFS auditing entries |
| **Event Viewer** | Verified `Security` log entries (Event ID `4663`) for object access on `C:\Data` |

## Scenario

In this lab, I configured domain-level security policies on `ZYWIN01` (`mycompany.com`) to strengthen authentication controls, track file system access for monitoring and forensics, and enforce centralized antivirus scanning requirements.

My responsibilities were to:

1. Configure a domain password and account lockout policy via `Default Domain Policy`.
2. Enable file system object access auditing, apply auditing to `C:\Data`, and verify logs in Event Viewer.
3. Configure Microsoft Defender Antivirus policies for downloaded files, removable drives, and scheduled scans.

---

## Hands-On Walkthrough

### Part 1: Implement a Password and Account Lockout Policy

On `ZYWIN01`, I opened **Server Manager** → **Tools** → **Group Policy Management**, right-clicked **Default Domain Policy** under `mycompany.com`, and selected **Edit**.

I navigated to `Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy` and configured the following requirements:

| Policy Setting | Configured Value |
|---|---|
| **Minimum password length** | `8` characters |
| **Maximum password age** | `60` days |
| **Enforce password history** | `3` passwords remembered |

Next, under **Account Lockout Policy**, I configured:

| Policy Setting | Configured Value |
|---|---|
| **Account lockout threshold** | `5` invalid logon attempts |
| **Account lockout duration** | `30` minutes |

After applying the settings, I ran `gpupdate` in PowerShell to enforce the Group Policy updates immediately rather than waiting for the default 90-minute refresh cycle:

```powershell
gpupdate
```

> **[INSERT PIC HERE (Left): Group Policy Management Editor (`zywin01`) — Password Policy settings (`8` chars, `60` days, `3` history)]**
> **[INSERT PIC HERE (Right): Group Policy Management Editor (`zywin01`) — Account Lockout Policy settings (`5` attempts, `30` min duration)]**
<p align="center">
  <img src="INSERT_PIC_HERE" width="350" alt="First screenshot" />
  <img src="INSERT_PIC_HERE" width="350" alt="Second screenshot" />
</p>

> **[INSERT PIC HERE: PowerShell (`zywin01`) — `gpupdate` completing successfully]**
<p align="center">
  <img src="INSERT_PIC_HERE" width="550" alt="image" />
</p>

---

### Part 2: Implement a File System Audit Policy

In **Group Policy Management Editor**, I navigated to:

```text
Computer Configuration
└── Policies
    └── Windows Settings
        └── Security Settings
            └── Advanced Audit Policy Configuration
                └── Audit Policies
                    └── Object Access
```

I opened **Audit File System**, checked **Configure the following audit events**, selected both **Success** and **Failure**, and ran `gpupdate` in PowerShell.

Next, in File Explorer, I created **`C:\Data`**, opened **Properties → Security → Advanced → Auditing**, and added an auditing entry:

| Field | Entry |
|---|---|
| Principal | `Authenticated Users` |
| Type | `All` |
| Permissions | `Full control` |

> **[INSERT PIC HERE (Left): Group Policy Management Editor (`zywin01`) — `Audit File System` enabled for Success and Failure]**
> **[INSERT PIC HERE (Right): Auditing Entry for `Data` (`zywin01`) — `Authenticated Users`, Type: `All`, `Full control`]**
<p align="center">
  <img src="INSERT_PIC_HERE" width="350" alt="First screenshot" />
  <img src="INSERT_PIC_HERE" width="350" alt="Second screenshot" />
</p>

To confirm `C:\Data` was being audited, I opened **Server Manager → Tools → Event Viewer**, navigated to **Windows Logs → Security**, and inspected the top event entry. Event ID **`4663`** confirmed object access attempts were being logged.

> **[INSERT PIC HERE: Event Viewer (`zywin01`) — `Windows Logs → Security` showing Event ID `4663` details for `C:\Data`]**
<p align="center">
  <img src="INSERT_PIC_HERE" width="550" alt="image" />
</p>

---

### Part 3: Implement an Antivirus Policy

In **Group Policy Management Editor**, I navigated to:

```text
Computer Configuration
└── Policies
    └── Administrative Templates
        └── Windows Components
            └── Microsoft Defender Antivirus
```

Under **Real-time Protection**, I configured:

| Policy Setting | Configured Value |
|---|---|
| **Turn off real-time protection** *(lab requirement)* | `Enabled` |
| **Scan all downloaded files and attachments** | `Enabled` |

Under **Scan**, I configured:

| Policy Setting | Configured Value |
|---|---|
| **Check for the latest virus and spyware security intelligence before running a scheduled scan** | `Enabled` |
| **Scan removable drives** | `Enabled` |
| **Specify the interval to run quick scans per day** | `Enabled` (`3`) |
| **Specify the scan type to use for a scheduled scan** | `Enabled` (`Full system scan`) |
| **Specify the day of the week to run a scheduled scan** | `Enabled` (`Saturday`) |

> **[INSERT PIC HERE (Left): Group Policy Management Editor (`zywin01`) — `Real-time Protection` policy settings]**
> **[INSERT PIC HERE (Right): Group Policy Management Editor (`zywin01`) — `Scan` policy settings (`3` quick scan interval, `Full system scan`, `Saturday`)]**
<p align="center">
  <img src="INSERT_PIC_HERE" width="350" alt="First screenshot" />
  <img src="INSERT_PIC_HERE" width="350" alt="Second screenshot" />
</p>

## Key Takeaways

- Editing the `Default Domain Policy` applies account and password policies globally across the domain, and `gpupdate` enforces changes immediately instead of waiting for the default 90-minute refresh cycle.
- Object access auditing requires both the GPO setting (`Audit File System`) and an explicit NTFS auditing rule on the target folder (`C:\Data`) before Windows logs Event ID `4663` entries in Event Viewer.
- *Lab vs. production note:* Although this lab instructed enabling **Turn off real-time protection** to suppress malware prompts, enabling that GPO in a production environment disables Microsoft Defender real-time protection entirely and is generally avoided.

## Conclusion

This lab demonstrated how Windows Server Group Policy enforces technical security controls across authentication, auditing, and endpoint protection. Combining password/lockout rules, Event ID `4663` file system monitoring, and scheduled Microsoft Defender scans reinforces confidentiality, integrity, and accountability across an Active Directory domain.

---

> **Note:** This repository documents work completed in an authorized educational lab environment. All domain names, systems, and policies shown are configured strictly for cybersecurity training.
