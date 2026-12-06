<!-- source: https://www.opswat.com/docs/mddrive/process/scan---results -->

# Scan Reports

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

After each scan, **MetaDefender Drive Bare Metal** shows a report that lists:

- **Files with no issues**
- **Potentially Infected files**
- **Files with Potential Zero-Day Vulnerabilities**
- **Files with Sensitive Data**
- **Files with Suspicious Country of Origin**
- **Skipped Files**

Earlier reports are on the **Reports** page.

Scan report summary

**In-Session reports** can be viewed from a Bare Metal session too.

An In-Session report viewed from Bare Metal

### [Potentially Infected](/docs/mddrive/process/scan---results#potentially-infected)

Files with a potential malware infection:

Potentially Infected files

### [Potentially Vulnerable Files](/docs/mddrive/process/scan---results#potentially-vulnerable-files)

Files with potential vulnerabilities that may enable a Zero-Day attack:

Potentially Vulnerable Files

Vulnerability details of a file

### [Sensitive Data](/docs/mddrive/process/scan---results#sensitive-data)

Files with sensitive data, such as passwords and private keys:

Files with Sensitive Data

Sensitive data details of a file

### [Country of Origin](/docs/mddrive/process/scan---results#country-of-origin)

Files with a non-compliant country of origin. [Set the non-compliant countries](https://www.opswat.com/docs/mddrive/configuration/preferences---country-of-origin) in **Settings** → **Preferences**.

Files with a non-compliant Country of Origin

Country of Origin details of a file

### [Integrity Failures](/docs/mddrive/process/scan---results#integrity-failures)

Found when a workflow has a baseline. On **Rerun** (Workflow page) or **Run this scan again** (Reports page), every file in the workflow's path is compared with the baseline; **Integrity Failure** lists the differences. See [Using Workflows](https://docs.opswat.com/mddrive/process/processing-workflows).

New and modified files detected after comparing the scan results to the baseline

Detected a file that was modified with sensitive data after comparing it to the baseline report

### [Boot Sector Infections](/docs/mddrive/process/scan---results#boot-sector-infections)

System partitions infected by boot sector malware.

Warning

Don't boot the system. Format the disk, or recover the OS and data from a full-image backup or a restore point.

Boot sector infection detected

### [Firmware (BIOS/UEFI) Vulnerabilities](/docs/mddrive/process/scan---results#firmware-biosuefi-vulnerabilities)

Firmware vulnerabilities that expose the device to RootKit attacks.

Info

If a newer firmware exists, the Drive shows when the firmware was last upgraded and the CVEs that may affect the current version.

Details of a firmware vulnerability

Firmware Updates

OPSWAT updates its firmware database with each release. Found a mismatch or outdated data? Contact OPSWAT with the system details.

### [System Properties](/docs/mddrive/process/scan---results#system-properties)

**View Properties** (top of the results page) shows the scanned system's Serial Number, CPU, Memory, Hostname, Operating System, IP address and MAC address.

System Properties window

### [Saving Report Files](/docs/mddrive/process/scan---results#saving-report-files)

Each report is saved in ***/reports*** on the Drive's NTFS partition. Formats, in **Settings** →**Preferences** → **Reports**: JSON (default), TXT, PDF, CSV.

Report saving formats

TXT report: a file that reused the verdict of an identical file scanned earlier in the same scan shows **Result Source: Identical content scanned earlier in this run**. See [Perform Bare Metal (Boot) Scans](https://www.opswat.com/docs/mddrive/process/processing-your-device-with-metadefender-drive-bare-metal).

TXT report: Result Source of a reused verdict

TXT and PDF reports show a **Note:** line under an engine restarted or stopped during the scan. See [Preferences → Scan Settings](https://www.opswat.com/docs/mddrive/configuration/preferences---scan-settings).

**Skipped Files** and managing **Scan Results**:

- [Skipped Files in Results](/docs/mddrive/process/skipped--files)
- [Results Management](/docs/mddrive/process/results--management)
