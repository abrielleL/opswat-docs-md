<!-- source: https://www.opswat.com/docs/mddrive/advanced-usages/low-spec-hardware -->

# Running from hardware below the recommendation

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

MetaDefender Drive runs on devices below the [recommended specification](https://www.opswat.com/docs/mddrive/getting-started/system-requirements-and-compatibility), so legacy and outdated devices can be scanned too.

- Devices with less than 2 GB of memory can scan. Tested on 1 GB with one or two anti-malware engines.
- A scan started during an engine update waits for it. If the engines are still busy, it stops with **A scan or engine update is preparing engines. Please wait for it to finish.** Wait, then start again.

Booting on a machine whose processors, memory or USB port speed are below the recommendation:

Engines page on low-spec hardware: the USB interface warning

Insufficient memory warning

The recommended engines and technologies depend on the hardware tier: fewer processors, less memory or a slower USB port give a smaller set.

## [Recommended Engines by Detected Hardware](/docs/mddrive/advanced-usages/low-spec-hardware#recommended-engines-by-detected-hardware)

|  |  |  |
| --- | --- | --- |
| **Detected hardware** | **Anti-malware engines** | **Other technologies** |
| Less than 2 GB RAM, or fewer than 2 processor cores | 1 (AhnLab) | Boot Sector, Firmware |
| 2 – 4 GB RAM, 2 or more cores | 2 (AhnLab, Avira) | Boot Sector, Firmware |
| 4 – 8 GB RAM, 4 or more cores, USB 2.0 port | Up to 4 (AhnLab, Avira, ESET, K7) | Boot Sector, Firmware, FileType |
| 4 – 8 GB RAM, 4 or more cores, USB 3.0 port (or faster) | All licensed engines | All, except Data Loss Prevention |
| 8 GB RAM or more | All licensed engines | All |

- *4 – 8 GB RAM with only 2 or 3 cores uses the 2 – 4 GB row.*
- *Device Integrity always runs.*
- *The recommendation only removes engines and technologies; it never adds any.*
- *With 2 engines on older hardware, a scan can take about 1 hour.*

Use Smart Scan on Low Spec Hardware

Below the recommended requirements, use Smart Scan with one anti-malware engine, or accept the recommended engines when asked before the scan.

- You confirm the recommended engines: click **Continue**, or **Proceed to Standard Mode** to accept slow performance.

Device does not meet minimum requirements: recommended settings for this device

Online, Offline and Central Management engine updates install one engine at a time on such hardware. On **Engines**, one engine downloads while the others show **Waiting for download**:

One engine downloads, the others wait

Engines page on low-spec hardware: the engine upgrade requirements message

Warning

Boot MetaDefender Drive for the first time on a device above the minimum requirements, so the engines deploy and are ready.

A first boot on a low-spec device can cause:

- engines not loading;
- engines showing **Failed**;
- no scan possible.

After the update, only the recommended engines are initiated on **Engines**. Go to the dashboard and start a scan.

Only the recommended engines are initiated

Engines and utilities outside the recommended set (Vulnerability Analysis, Data Leak Prevention, Country of Origin Audit) are not available. Click **Start Custom Scanning**:

Custom Processing with the recommended engines

A warning says some engines are not updated or initiated. Let the update finish, or click **Yes** to scan with the ready engines:

Engine Update Warning

**Initializing Engines** opens; the scan starts when it completes.

Initializing Engines: the scan starts automatically once initialization is completed

Track the scan and process the results:

Scan results

Note

MetaDefender Drive does not upgrade itself on hardware below the recommendation. A version check shows **Version upgrade is not available when booting from low spec hardware.** Upgrade from a device that meets the recommended specification.

Engine upgrades need USB 3.0 (or faster) and at least 8 GB of RAM
