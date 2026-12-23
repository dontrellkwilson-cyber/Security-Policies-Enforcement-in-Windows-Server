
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

| Component                       | Details                         |
| ------------------------------- | ------------------------------- |
| Domain Controller / Workstation | `ZYWIN01` (Windows Server 2022) |
| Active Directory Domain         | `mycompany.com`                 |
| Group Policy Object             | `Default Domain Policy`         |
| Audited Directory               | `C:\Data`                       |

## Tools Used

| Tool                               | Purpose                                                                          |
| ---------------------------------- | -------------------------------------------------------------------------------- |
| **Server Manager**                 | Accessed Group Policy Management and Event Viewer                                |
| **Group Policy Management Editor** | Configured password, lockout, audit, and Microsoft Defender Antivirus policies   |
| **Windows PowerShell**             | Requested immediate policy refreshes using `gpupdate`                            |
| **File Explorer**                  | Created `C:\Data` and configured NTFS auditing entries                           |
| **Event Viewer**                   | Verified `Security` log entries (Event ID `4663`) for object access on `C:\Data` |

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

| Policy Setting               | Configured Value         |
| ---------------------------- | ------------------------ |
| **Minimum password length**  | `8` characters           |
| **Maximum password age**     | `60` days                |
| **Enforce password history** | `3` passwords remembered |

<p align="center">
  <img src="https://github.com/user-attachments/assets/ac6fd3c1-e3ec-4415-9e84-f4fc9f3697a3" width="550" alt="Windows Server password policy configuration, screenshot 1"/>
  <img src="https://github.com/user-attachments/assets/6817722f-9cb2-4a2c-b5ba-8e0d735467b9" width="550" alt="Windows Server password policy configuration, screenshot 2"/>
  <img src="https://github.com/user-attachments/assets/5a3f37f9-8e19-4925-9846-04d06b106782" width="550" alt="Windows Server password policy configuration, screenshot 3"/>
  <img src="https://github.com/user-attachments/assets/d14ff7c0-94dd-4b11-aad7-c09681c03a1c" width="550" alt="Windows Server password policy configuration, screenshot 4"/>
</p>

Next, under **Account Lockout Policy**, I configured:

| Policy Setting                | Configured Value           |
| ----------------------------- | -------------------------- |
| **Account lockout threshold** | `5` invalid logon attempts |
| **Account lockout duration**  | `30` minutes               |

<p align="center">
  <img src="https://github.com/user-attachments/assets/c6833ca8-fbcc-412a-bea8-2f874e2230ed" width="550" alt="Windows Server account lockout policy configuration, screenshot 1"/>
  <img src="https://github.com/user-attachments/assets/de6a9a2b-14a6-4104-a538-4e11710840eb" width="550" alt="Windows Server account lockout policy configuration, screenshot 2"/>
  <img src="https://github.com/user-attachments/assets/5b3ee98a-56df-48de-b332-91c837008718" width="550" alt="Windows Server account lockout policy configuration, screenshot 3"/>
</p>

After applying the settings, I ran `gpupdate` in PowerShell to request an immediate Group Policy refresh instead of waiting for the next scheduled background refresh:

```powershell
gpupdate
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/0fb5786e-80e5-4965-90ce-cf07c7961dee" width="550" alt="PowerShell showing the gpupdate command completing"/>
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

| Field       | Entry                 |
| ----------- | --------------------- |
| Principal   | `Authenticated Users` |
| Type        | `All`                 |
| Permissions | `Full control`        |

<p align="center">
  <img src="https://github.com/user-attachments/assets/50a1707b-ebb2-4cde-bb4b-87cc5708bf54" width="550" alt="File system auditing configuration, screenshot 1"/>
  <img src="https://github.com/user-attachments/assets/7ab4b436-b306-44e2-ac71-81d863f2bda3" width="550" alt="File system auditing configuration, screenshot 2"/>
  <img src="https://github.com/user-attachments/assets/29bbf366-378c-4b71-bee7-d1195eb977c0" width="550" alt="File system auditing configuration, screenshot 3"/>
  <img src="https://github.com/user-attachments/assets/99ef5eed-48ef-4be7-9c5d-47d996fd721f" width="550" alt="NTFS auditing configuration, screenshot 4"/>
  <img src="https://github.com/user-attachments/assets/5d7a7107-1901-4f81-bddd-9cce8cc80eaa" width="550" alt="NTFS auditing configuration, screenshot 5"/>
</p>

To confirm `C:\Data` was being audited, I opened **Server Manager → Tools → Event Viewer**, navigated to **Windows Logs → Security**, and inspected the event entries. Event ID **`4663`** confirmed an audited object access event involving `C:\Data` was recorded.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fe9a89d5-3377-4060-a5fa-808eed7f1f6e" width="550" alt="Event Viewer Security log showing Event ID 4663"/>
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

| Policy Setting                                        | Configured Value                          |
| ----------------------------------------------------- | ----------------------------------------- |
| **Turn off real-time protection** *(lab requirement)* | `Enabled` (disables real-time protection) |
| **Scan all downloaded files and attachments**         | `Enabled`                                 |

Under **Scan**, I configured:

| Policy Setting                                                                                   | Configured Value               |
| ------------------------------------------------------------------------------------------------ | ------------------------------ |
| **Check for the latest virus and spyware security intelligence before running a scheduled scan** | `Enabled`                      |
| **Scan removable drives**                                                                        | `Enabled`                      |
| **Specify the interval to run quick scans per day**                                              | `Enabled` (`3`)                |
| **Specify the scan type to use for a scheduled scan**                                            | `Enabled` (`Full system scan`) |
| **Specify the day of the week to run a scheduled scan**                                          | `Enabled` (`Saturday`)         |

<p align="center">
  <img src="https://github.com/user-attachments/assets/38bc6519-d769-43cd-bc81-b316442bfe5c" width="550" alt="Microsoft Defender Antivirus Group Policy configuration, screenshot 1"/>
  <img src="https://github.com/user-attachments/assets/8682e053-635c-48c9-af0f-a83e76bf3ce1" width="550" alt="Microsoft Defender Antivirus Group Policy configuration, screenshot 2"/>
  <img src="https://github.com/user-attachments/assets/b4c89ed2-7816-4fc5-bdb4-b7ac21e3728e" width="550" alt="Microsoft Defender Antivirus Group Policy configuration, screenshot 3"/>
  <img src="https://github.com/user-attachments/assets/e85b3bef-f57e-4036-8d10-299f71ae7527" width="550" alt="Microsoft Defender Antivirus Group Policy configuration, screenshot 4"/>
  <img src="https://github.com/user-attachments/assets/dfa76a6e-1232-49c7-801c-07a03d593058" width="550" alt="Microsoft Defender Antivirus Group Policy configuration, screenshot 5"/>
  <img src="https://github.com/user-attachments/assets/1421f1e2-3b0a-4166-800b-1550d924a69d" width="550" alt="Microsoft Defender Antivirus Group Policy configuration, screenshot 6"/>
  <img src="https://github.com/user-attachments/assets/9b994457-25af-4b75-a823-eea8ad221e07" width="550" alt="Microsoft Defender Antivirus Group Policy configuration, screenshot 7"/>
</p>

## Key Takeaways

- Editing the `Default Domain Policy` establishes domain-wide password and account lockout requirements. Running `gpupdate` requests an immediate Group Policy refresh.
- Object access auditing requires both the GPO setting (`Audit File System`) and an explicit NTFS auditing rule on the target folder (`C:\Data`) before Windows records corresponding Event ID `4663` entries in Event Viewer.
- **Lab vs. production:** This lab required enabling **Turn off real-time protection** to suppress malware prompts. Enabling this policy disables Microsoft Defender real-time protection. This setting should not be used in a production environment because it reduces endpoint protection.

## Conclusion

This lab demonstrated how Windows Server Group Policy enforces technical security controls across authentication, auditing, and endpoint protection. Combining password and account lockout rules, Event ID `4663` file system monitoring, and scheduled Microsoft Defender scans reinforces confidentiality, integrity, and accountability across an Active Directory domain.

