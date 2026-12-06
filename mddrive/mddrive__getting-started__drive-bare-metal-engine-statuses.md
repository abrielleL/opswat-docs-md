<!-- source: https://www.opswat.com/docs/mddrive/getting-started/drive-bare-metal-engine-statuses -->

# Drive Bare Metal Engine Statuses

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

When you boot a device from MetaDefender Drive, the drive scans with its own engines. Their status is shown in two places:

- The **Engines** page.
- The **Initializing Engines** window, which opens when you start a scan or a forensic collection. See [Engine Statuses When Starting a Scan](/docs/mddrive/getting-started/engine-statuses-when-starting-a-scan).

## [At a Glance](/docs/mddrive/getting-started/drive-bare-metal-engine-statuses#at-a-glance)

| Group | Statuses | What to do |
| --- | --- | --- |
| **Ready** | Active, Available, Ready to scan | Nothing. The engine can scan. |
| **Wait** | Waiting for download, Downloading, Prepared, Staging, Validating, Extracting, Updating, Scheduled | Wait. The engine is being installed or updated and moves on by itself. |
| **Needs attention** | Licensed, Download failed, Temporary failed, Failed, Content invalid | The engine cannot scan. This is usually fixed by running an engine update. |

On the Engines page, the dot next to an engine name is green when the engine is **Active** or **Available**, and orange for every other status.

**Not Selected** appears only in the Initializing Engines window. It means the current scan does not use the engine. No action is needed.

## [How an Engine Moves Through Its Statuses](/docs/mddrive/getting-started/drive-bare-metal-engine-statuses#how-an-engine-moves-through-its-statuses)

1. **Licensed**: Your license includes the engine, but it is not installed on the drive yet.
2. When you run an engine update that includes it, the engine moves to **Waiting for download**, then **Downloading**, then **Prepared**.
3. The engine is installed: **Staging**, **Validating**, **Extracting**, **Updating**.
4. **Scheduled**: The engine is installed and about to be switched on.
5. **Active**: The engine is ready to scan.

An installed engine can switch between **Active** and **Available** (installed but switched off). MetaDefender Drive switches it on automatically when a scan uses it.

If a download or installation fails, the engine shows a failure status. See [Needs Attention](/docs/mddrive/getting-started/drive-bare-metal-engine-statuses#needs-attention).

Note

An **Active** engine keeps scanning while its next update downloads and installs. During a definitions update, its row can stay on **Active**.

## [Engines Page](/docs/mddrive/getting-started/drive-bare-metal-engine-statuses#engines-page)

The Engines page has one tab for each kind of engine:

- **Archive / FileType Engines**
- **Anti-Malware Engines**
- **Vulnerability Engine**
- **Data Loss Prevention Engine**
- **In-Session Scan** (see [Drive In-Session Engine Statuses](/docs/mddrive/getting-started/drive-in-session-engine-statuses))

The **Last Update** column shows the date of the engine's current definitions when the engine is **Active**. It is blank for every other status. The **Archive / FileType Engines** and **Data Loss Prevention Engine** tabs do not have this column.

If a tab shows **Waiting on … engines**, no engine of that kind is listed yet.

### [Ready](/docs/mddrive/getting-started/drive-bare-metal-engine-statuses#ready)

| Status | What it means | What to do |
| --- | --- | --- |
| **Active** | The engine is installed, switched on, and used for scanning. | Nothing. |
| **Available** | The engine is installed but switched off, for example because your engine settings do not use it. | Nothing. It is switched on automatically when a scan uses it. |

### [Wait](/docs/mddrive/getting-started/drive-bare-metal-engine-statuses#wait)

| Status | What it means | What to do |
| --- | --- | --- |
| **Waiting for download** | An update for this engine is queued. | Wait. |
| **Downloading** | The engine or its definitions are being copied to the drive. A progress bar shows how far it has got. The download speed and time remaining are shown when they are known. | Wait. Keep the network connection (online update) or the update media (offline update) available until the download finishes. |
| **Prepared** | The download is complete and the engine is waiting to be installed. | Wait. If it stays here for a long time, see [If a Status Does Not Change](/docs/mddrive/getting-started/drive-bare-metal-engine-statuses#if-a-status-does-not-change). |
| **Staging**, **Validating**, **Extracting**, **Updating** | The engine is being checked, unpacked, and installed. | Wait. |
| **Scheduled** | The engine is installed and about to be switched on. | Wait. It becomes **Active** by itself. |

Anti-Malware Engines tab while the engine definitions download

Anti-Malware Engines tab with engines in the Prepared, Validating, Staging and Active statuses

### [Needs Attention](/docs/mddrive/getting-started/drive-bare-metal-engine-statuses#needs-attention)

| Status | What it means | What to do |
| --- | --- | --- |
| **Licensed** | Your license includes this engine, but it is not installed on the drive yet. | Run an engine update: **Online Updates** on the Engines page, or an offline update package. |
| **Download failed** | The engine could not be copied to the drive. | Check the network connection or the offline update media, then run the engine update again. |
| **Temporary failed** | Installing the engine failed, but it is retried by itself. | Wait. If the status does not change, run an engine update. |
| **Failed** | The engine could not be installed and will not be retried by itself. It cannot scan. | Run an engine update that includes this engine. |
| **Content invalid** | The update package for this engine is damaged or incomplete. | Run the update again with a freshly downloaded package. If it happens again, contact OPSWAT Support. |

Note

Some failure statuses can appear with an underscore, depending on the drive, for example **Temporarily_failed** or **Content_invalid**. They have the same meaning as the statuses above.

## [If a Status Does Not Change](/docs/mddrive/getting-started/drive-bare-metal-engine-statuses#if-a-status-does-not-change)

1. **Downloading** with a progress bar that does not move: Check the network connection or the offline update media.
2. **Prepared**, **Staging**, or another install status that does not change: Installing an engine has no time limit, and it can take a long time on low-spec devices or with a large offline update. If the status still does not change, run the engine update again.
3. An engine that keeps returning to **Failed** or **Content invalid** after an update: Contact OPSWAT Support. Include the engine name and the drive's logs.
