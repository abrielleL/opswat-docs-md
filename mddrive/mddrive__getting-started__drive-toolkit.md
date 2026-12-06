<!-- source: https://www.opswat.com/docs/mddrive/getting-started/drive-toolkit -->

# Getting Started with MetaDefender Drive Toolkit

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

**MetaDefender Drive Toolkit** offers a user interface that enables **MetaDefender Drive** and **MetaDefender Drive with Smart Touch** users to provision, maintain, and manage the reports of multiple drives from a single interface.

## [System Requirements](/docs/mddrive/getting-started/drive-toolkit#system-requirements)

The computer that runs MetaDefender Drive Toolkit must meet these requirements.

|  |  |
| --- | --- |
| **Operating System** | Windows 10 or later |
| **Processor** | 64-bit x86 (x86-64) |
| **Free disk space** | At least 9 GB on the drive where the Toolkit folder is stored |
| **Network access** | Depends on where the Toolkit gets updates from. See [Network Access](/docs/mddrive/getting-started/drive-toolkit#network-access) below |

Caution

MetaDefender Drive Toolkit does not support ARM-based processors. Please run the Toolkit on a 64-bit x86 (x86-64) Windows computer.

Free Disk Space

The Toolkit downloads and extracts the Drive image inside its own folder. Please make sure the drive that holds the Toolkit folder has at least 9 GB free before you update the Drive image.

Run the Toolkit From a Local Folder

Please copy the Toolkit folder to a local disk on the Windows computer, for example `C:\MetaDefenderDriveToolkit`. Do not run the Toolkit from a network folder or from a folder shared into a virtual machine. Drive image and engine updates can fail there.

Security Software

Security software can lock files while the Toolkit saves them, which can make Drive image or engine updates fail. Please add the Toolkit folder to the exclusion list of your antivirus or EDR software.

## [Network Access](/docs/mddrive/getting-started/drive-toolkit#network-access)

The Toolkit downloads Drive images, engines, and Toolkit upgrades from one of these sources.

|  |  |
| --- | --- |
| **Source** | **What the Toolkit computer needs** |
| OPSWAT servers (default) | Internet access to `update.dl.opswat.com` (engines), `installer-cdn.opswat.com` (Drive images and Toolkit upgrades), and `activation.dl.opswat.com` (license activation) |
| On-premises Central Management | A direct network connection to your Central Management server. Drive image and Toolkit updates need Central Management 10.7.26080 or later |

Behind a firewall or proxy, allow these hosts over HTTPS (port 443), and your Central Management server if you use one: [Configure Firewall and Network Proxy](/docs/mddrive/advanced-usages/configure-firewall-and-network-proxy).

## [Use the Toolkit With Central Management](/docs/mddrive/getting-started/drive-toolkit#use-the-toolkit-with-central-management)

When your MetaDefender Drives are managed by My OPSWAT Central Management, the Toolkit can connect to the same Central Management server. It then sends scan reports to Central Management and can download updates from it instead of the OPSWAT servers.

When the Toolkit Uses Central Management

The Toolkit gets updates from Central Management when the connected Drives are enrolled in the same Central Management server and updates from Central Management are turned on for them. In all other cases, the Toolkit uses the OPSWAT servers.

To connect the Toolkit, choose what it synchronizes, and enroll or unenroll Drives, see [My OPSWAT Central Management Integration](/docs/mddrive/getting-started/central-management-integration).

## [In This Section](/docs/mddrive/getting-started/drive-toolkit#in-this-section)

- [Download and Initiate](/docs/mddrive/getting-started/download-and-initiate)
- [Dashboard](/docs/mddrive/getting-started/dashboard)
- [Inventory](/docs/mddrive/getting-started/inventory)
- [Create MetaDefender Drives](/docs/mddrive/getting-started/create-drive)
- [License Activations](/docs/mddrive/getting-started/activations)
- [Update Engines](/docs/mddrive/getting-started/update-engines)
- [My OPSWAT Central Management Integration](/docs/mddrive/getting-started/central-management-integration)
- [Updates](/docs/mddrive/getting-started/update-drive-and-toolkit)
- [Lock MetaDefender Drive Software](/docs/mddrive/getting-started/lock-otp-with-dtk)
- [Skip by Hash](/docs/mddrive/getting-started/skip-by-hash-using-dtk)
- [Support](/docs/mddrive/getting-started/advanced-support)
