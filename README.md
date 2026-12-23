# SFTPAssistant
### The Secure, GUI-Configured SFTP & Amazon S3 Automation Utility for Windows & SSIS Pipelines.
---
[![License: Subscription](https://img.shields.io/badge/License-7--Day%20Free%20Trial-blueviolet)](https://sftpassistant.lemonsqueezy.com/checkout/buy/ae739e98-ef36-416f-be97-f3830d883d60)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-blue)](https://github.com/sftpassistant/SFTPAssistant)
[![Framework: .NET 4.7.2](https://img.shields.io/badge/.NET-4.7.2-green)](https://github.com/sftpassistant/SFTPAssistant)

## Overview
SQL Server Integration Services (SSIS) has a notorious, long-standing gap: **no native, secure SFTP or Amazon S3 task.** Database Administrators and ETL Developers are routinely forced to rely on complex C#/VB.NET Script Tasks, or clunky 'Execute Process Tasks' wrapping third-party command-line interfaces that randomly hang in production, swallow error codes, and expose plain-text credentials in package configurations.

**SFTPAssistant** bridges this gap completely. It allows you to visually build, test, and save secure transfer tasks in a clean Windows UI, then execute them headlessly inside your automated data pipelines using a single, secure identifier.

---

## 🚀 Why IT Professionals Choose SFTPAssistant

* **Powered by WinSCP:** SFTPAssistant leverages the industry-standard, battle-tested WinSCP core engine internally. You get enterprise-grade encryption, performance, and security protocol compliance out of the box, without having to write or maintain complex WinSCP script wrappers yourself.
* **Multi-Protocol Support:** Seamlessly automate both **SFTP** and **Amazon S3** file transfers using a single, unified tool.
* **Encrypted Credential Security:** Stop pasting plain-text passwords or secret keys into SSIS package variables or batch files. SFTPAssistant saves credentials securely and handles authentication (including SFTP .PPK key files) behind the scenes.
* **Zero SSIS GAC Registration Required:** Runs cleanly as a standard executable via 'Execute Process Tasks'. No need to register complex server-level assemblies or buy bloated enterprise software suites.
* **Headless Command-Line Execution:** Trigger tasks instantly using a single argument - the **Process Unique Key**. No messy syntax to pass at runtime.
* **Production-Grade Error Handling:** Designed explicitly for automated environments like SQL Agent, SSIS, and Windows Task Scheduler. If a transfer fails, it fails transparently with dedicated log tracking.

---

## 🛠 How It Integrates Into SSIS (Execute Process Task)

Integrating **SFTPAssistant** into your ETL workflow takes less than two minutes:

1. **Configure Visually:** Open the SFTPAssistant GUI, define your connection details (SFTP server, S3 bucket, local directories), test the connection, and assign a **Process Unique Key** (e.g., 'Daily_Sales_Upload').
2. **Drop the Task:** Drag an **Execute Process Task** onto your SSIS Control Flow.
3. **Set the Executable:** Point the `Executable` property to your installation path:  
   `C:\Program Files\SFTPAssistant\SFTPAssistant.exe`
4. **Pass the Key:** In the `Arguments` property, simply pass your quoted key:  
   "Daily_Sales_Upload"

That's it. Your SSIS package is now executing secure, bulletproof file transfers without a single line of custom script code.

---

## 💳 Licensing & 7-Day Free Trial

SFTPAssistant is distributed as commercial software with a fully-functional **7-Day Free Trial** so you can build and validate your Proof of Concept (PoC) in your development environment completely risk-free.

### How to Get Started:
1. 👉 **[Click Here to Start Your 7-Day Free Trial via LemonSqueezy](https://sftpassistant.lemonsqueezy.com/checkout/buy/ae739e98-ef36-416f-be97-f3830d883d60)** to receive your download link and trial license key.
2. Install the application using the provided MSI installer.


1. Download `SFTPAssistant-Setup.exe`
2. Double-click the installer
3. Complete the installation (installs under `Program Files`)

After installation, SFTPAssistant will be available via:
- Start Menu shortcut
- Installation folder:
  ```
  C:\Program Files\SFTPAssistant
  ```

---

## License Activation (Required)

Before using SFTPAssistant, you must **activate and validate your license**.

### One-time validation step

Open **Command Prompt**, change directory to c:\Program Files\SFTPAssistant and run:

```
SFTPAssistant.exe --validate YOUR-LICENSE-KEY
```

✅ If successful:
- A license file is created under `ProgramData`
- Your license is bound to the current machine
- No further activation is required

### Files created

```
C:\ProgramData\SFTPAssistant\SFTPAssistant\license.json
C:\ProgramData\SFTPAssistant\SFTPAssistant\Logs\SFTPAssistant.Licensing.log
```

---

## Normal Usage

Once licensed, you can run SFTPAssistant normally:
- From Start Menu
- From scheduled tasks
- From automation pipelines

No license dialogs are shown during unattended runs.

---

## Logging

### Licensing logs

```
C:\ProgramData\SFTPAssistant\SFTPAssistant\Logs\SFTPAssistant.Licensing.log
```

Used for:
- License activation diagnostics
- Validation failures
- Recovery guidance

---

## Recovery Scenarios

### Same machine reinstall

Restore the existing `license.json` file to:

```
C:\ProgramData\SFTPAssistant\SFTPAssistant
```

Then re-run `--validate`.

### New machine or machine change

1. Deactivate/reset the license in Lemon Squeezy
2. Re-run:

```
SFTPAssistant.exe --validate YOUR-LICENSE-KEY
```

---

## Where to find your license key

- Purchase confirmation email
- Lemon Squeezy **My Orders** page:
  https://app.lemonsqueezy.com/my-orders

---

## Troubleshooting

If validation fails, check:

```
C:\ProgramData\SFTPAssistant\SFTPAssistant\Logs\SFTPAssistant.Licensing.log
```


## Detailed User Guide

For detailed setup, configuration, scheduling, and troubleshooting instructions:

https://github.com/sftpassistant/SFTPAssistant/blob/main/docs/SFTPAssistant_User_Guide.pdf

---

## Support

Email: **sftpassistant@gmail.com**  
Please include the licensing log when contacting support.

---

## Version

- Current version: **1.0.0**
- Licensing is per-machine

---

## Notes

- Designed for headless execution
- No GUI license prompts
- All licensing actions are logged

---

## System Requirements

- Windows 10 / Windows Server 2019 or later  
- .NET Desktop Runtime  
- Internet access (required only for license activation/validation)


