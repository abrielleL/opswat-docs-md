<!-- source: https://www.opswat.com/docs/mddrive/v4.4.11/maintenance/drive-toolkit -->

# Maintain and Update MetaDefender Drive by MetaDefender Drive Toolkit

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

**MetaDefender Drive Toolkit** offers a user interface that enables **MetaDefender Drive, MetaDefender Drive with Smart Touch users** to provision, maintain, and manage the reports of multiple drives from a single interface.

## [System Requirements](/docs/mddrive/v4.4.11/maintenance/drive-toolkit#system-requirements)

The computer that runs MetaDefender Drive Toolkit must meet these requirements.

|  |  |
| --- | --- |
| **Operating System** | Windows 10 or later |
| **Processor** | 64-bit x86 (x86-64) |
| **Free disk space** | At least 9 GB on the drive where the Toolkit folder is stored |
| **Network access** | Depends on where the Toolkit gets updates from. See [Network Access](/docs/mddrive/v4.4.11/maintenance/drive-toolkit#network-access) below |

Caution

MetaDefender Drive Toolkit does not support ARM-based processors. Please run the Toolkit on a 64-bit x86 (x86-64) Windows computer.

Free Disk Space

The Toolkit downloads and extracts the Drive image inside its own folder. Please make sure the drive that holds the Toolkit folder has at least 9 GB free before you update the Drive image.

Run the Toolkit From a Local Folder

Please copy the Toolkit folder to a local disk on the Windows computer, for example `C:\MetaDefenderDriveToolkit`. Do not run the Toolkit from a network folder or from a folder shared into a virtual machine. Drive image and engine updates can fail there.

Security Software

Security software can lock files while the Toolkit saves them, which can make Drive image or engine updates fail. Please add the Toolkit folder to the exclusion list of your antivirus or EDR software.

### [Network Access](/docs/mddrive/v4.4.11/maintenance/drive-toolkit#network-access)

The Toolkit downloads Drive images, engines, and Toolkit upgrades from one of these sources.

|  |  |
| --- | --- |
| **Source** | **What the Toolkit computer needs** |
| OPSWAT servers (default) | Internet access to `update.dl.opswat.com` (engines), `installer-cdn.opswat.com` (Drive images and Toolkit upgrades), and `activation.dl.opswat.com` (license activation) |
| On-premises Central Management | A direct network connection to your Central Management server. Drive image and Toolkit updates need Central Management 10.7.26080 or later |

When the Toolkit Uses Central Management

The Toolkit gets updates from Central Management when the connected Drives are enrolled in the same Central Management server and updates from Central Management are turned on for them. In all other cases, the Toolkit uses the OPSWAT servers.

Firewall and Proxy

If your network uses a firewall or a proxy, please add these addresses to its allow list over HTTPS (port 443): `update.dl.opswat.com`, `installer-cdn.opswat.com`, and `activation.dl.opswat.com`. License activation always uses `activation.dl.opswat.com`, also when the Drives get updates from on-premises Central Management. If you use on-premises Central Management, please also allow the Toolkit computer to reach your Central Management server.

For the full list, see [System Requirements and Compatibility](https://www.opswat.com/docs/mddrive/getting-started/system-requirements-and-compatibility#metadefender-drive-toolkit).
