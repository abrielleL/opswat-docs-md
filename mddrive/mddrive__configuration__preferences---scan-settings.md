<!-- source: https://www.opswat.com/docs/mddrive/configuration/preferences---scan-settings -->

# Preferences → Scan Settings

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

General scan settings, such as **file size** and **scan timeout**: go to **Settings** → **Preferences** → **Scan Settings** and click **Edit Settings.**

- **Max File Size to scan** [in megabytes]:

  - Default: 200 MB per file.
  - The upper limit depends on the Drive's free space.
- **Max Minutes to Scan a File** [in minutes]
- **Max Minutes per Engine to Scan a File** [in minutes]
- **Enable Differential Scan**

  - **Unchecked**: no hash database is recorded. Turning it off wipes the scan history and stored hashes. File Integrity Check still works when a baseline is set.
  - **Checked**: hashes are recorded after each scan; later scans skip files whose hash is still valid within **Baseline Hash Valid Period**, so they run faster.

Baseline Hash Valid Period (in days)

- Max 3 days on MetaDefender Drive 64 GB, 365 days on MetaDefender Drive 2 (1 TB).

  Baseline Hash Valid Period
- Baseline hashes are not kept when upgrading or re-flashing.

How to use it: [Speeding Up Scans with Differential Scan](/docs/mddrive/knowledge-base/speeding-up-scans-with-differential-scan) .

- **Enable Operator Skip Files**

  - **Checked**: Operators can skip files during a scan (off by default).

    Operator skip reasons

Using **Skip Files**: [Configure MetaDefender Drive and Perform Pre-Boot Scans](/docs/mddrive/process/processing-your-device-with-metadefender-drive-bare-metal) .

- **Restart Engines That Exhaust Memory During a Scan** (checked by default)

  - **Checked**: on low memory, the scan pauses, the engine restarts, the scan resumes. See [Engines During a Scan](/docs/mddrive/getting-started/engines-technologies-statuses).
  - **Unchecked**: engines are not watched during a scan; **Stop Unstable Engines During a Scan** is cleared and disabled too.
- **Stop Unstable Engines During a Scan** (unchecked by default)

  - **Checked**: an engine that crashes or runs out of memory three times in the same scan is stopped for the rest of the scan; the remaining files are scanned without it. The last remaining engine is never stopped.
- Both settings are locked when Central Management manages the drive's settings.

Scan Settings
