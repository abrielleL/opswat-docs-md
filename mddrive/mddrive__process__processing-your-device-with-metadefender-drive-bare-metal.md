<!-- source: https://www.opswat.com/docs/mddrive/process/processing-your-device-with-metadefender-drive-bare-metal -->

# Perform Bare Metal (Boot) Scans

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

To boot the device from the Drive and get through license, engines and disks before scanning, see [Getting Started with MetaDefender Drive Bare Metal](/docs/mddrive/getting-started/getting-started-with-metadefender-drive).

## [Scan Types and Configurations](/docs/mddrive/process/processing-your-device-with-metadefender-drive-bare-metal#scan-types-and-configurations)

Three scan types — **Smart Scan**, **Full Scan**, **Custom Scan** — each configurable, with a choice of engines. A fourth option, **Forensic Collection**, collects digital evidence, scans it and packages it with the threat report in one archive (signed when a signing key is imported). See [Collect Forensic Windows Artifacts with MetaDefender Drive](https://www.opswat.com/docs/mddrive/process/collect-forensic-data-from-a-windows-computer).

### [**Smart Scan**](/docs/mddrive/process/processing-your-device-with-metadefender-drive-bare-metal#smart-scan)

One-click scan of critical system areas with chosen engines, technologies and directories. Set them, and the button's name and description, in [Settings → Smart Scan](/docs/mddrive/configuration/preferences---smartscan-settings).

**Smart Scan/ Quick Scan**

- Smart Scan replaces the former **Quick Scan**; the Dashboard button is named **Quick Scan** until you rename it.
- Directory (file path) selection is Windows only for now.
### [**Full Scan**](/docs/mddrive/process/processing-your-device-with-metadefender-drive-bare-metal#full-scan)

Scans every mounted, unlocked partition with all enabled engines.

**Engines and Technologies**

A full scan uses the engines and technologies enabled in **Settings** → **Preferences**. Statuses: [Engines and Technologies Statuses](/docs/mddrive/getting-started/engines-technologies-statuses)

### [**Custom Scan**](/docs/mddrive/process/processing-your-device-with-metadefender-drive-bare-metal#custom-scan)

Runs with the technologies, engines, options and paths you pick.

**Engines Availability**

Engines still updating or initializing are grayed out and can't be picked.

## [Perform a Scan](/docs/mddrive/process/processing-your-device-with-metadefender-drive-bare-metal#perform-a-scan)

Each file goes through multiple antivirus, vulnerability and utility engines.

- The progress bar shows an estimated percentage.
- **Time Remaining** is estimated from past rates and file sizes, and may change.
- When done, click **View Report**.

Scan Duration Estimates

From minutes to hours, depending on the hardware and data size. See the [performance metrics](https://docs.opswat.com/mddrive/process/performance-measurement).

- **More cores, more files at once**: no upper limit; small machines scan at the same pace as before.
- **More than 16 GB RAM**: an identical file within the same scan reuses the earlier verdict; each copy keeps its own report row. Off at 16 GB or less. An archive with a finding is always rescanned.
- **8 GB RAM or less**: select ***Recommendation***. Standard mode can cause engine failures and slow scans.
- **Engine out of memory**: the scan pauses, a notice names the engine being restarted, then the scan resumes. Files that engine had not finished lose its verdict. Set by **Restart Engines That Exhaust Memory During a Scan** in [Preferences → Scan Settings](/docs/mddrive/configuration/preferences---scan-settings) (on by default).

A scan in progress, with a notice that an engine using too much memory is being restarted

A scan in progress with 18 **Potentially Infected Files** detected

A scan in progress with 12 **Potentially Vulnerable Files** detected that might be a reason for a Zero Day Exploit

A scan in progress with 4 **Files with Sensitive Data** detected

A scan in progress with 19 **Country of Origin** suspected files detected

### [Low disk space on the MetaDefender Drive device](/docs/mddrive/process/processing-your-device-with-metadefender-drive-bare-metal#low-disk-space-on-the-metadefender-drive-device)

Low disk space stops the scan from starting: **Scan Error** opens with:

- each partition (OS, Data) as "<free> free of <total>";
- **Folders you can clean up**, largest first (hover a path to see what it holds).

The **Scan Error** dialog: the scan cannot start because the drive is low on disk space

If the OS partition fills up during a scan, it stops and **Scan was cancelled** shows the same breakdown.

The **Scan was cancelled** dialog: the OS partition filled up during the scan

Only system logs (**/var/log**) and crash dumps (**/var/crash**) are offered; **Clean-up** removes them all. Data partition folders are not listed.

| Message | What it means | What to do |
| --- | --- | --- |
| **Scan Error** | The scan cannot start because the drive is low on disk space. | Open **Settings** > **Preferences** > **Storage**, click **Clean-up**, then click **Confirm** in the **Clean-up Drive** dialog. Start the scan again. |
| **Scan was cancelled** | The OS partition filled up while the scan was running. | Open **Settings** > **Preferences** > **Storage**, click **Clean-up**, then click **Confirm** in the **Clean-up Drive** dialog. Start the scan again. |
| **No removable files were found on this device.** | None of the folders offered for clean-up hold files that can be removed. | The space is used by the drive's own files, which cannot be removed. Clean-up does not free it. |
| **A folder holds too many files to measure them all; its size may be larger than shown.** | At least one listed folder may be larger than the size shown. | Clean-up still removes all the files in that folder. |

## [**Manually skip files during scan**](/docs/mddrive/process/processing-your-device-with-metadefender-drive-bare-metal#manually-skip-files-during-scan)

With **Operator Skip Files** on ([Preferences → Scan Settings](/docs/mddrive/configuration/preferences---scan-settings)):

1. During the scan, select a file still in **Processing** and skip it.
2. Pick a skip reason.

Skip a file in Processing and pick a reason

- The file is skipped for this scan only; files already processed keep their verdict.
- After the scan, skipped files show under **Skipped Files** with the reason.

Skipped Files with the skip reason
