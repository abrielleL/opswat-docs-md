<!-- source: https://www.opswat.com/docs/mddrive/process/quarantine-threats-in-session-scan -->

# Quarantine Potential Threats after an In-Session Scan

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

Quarantine after an In-Session scan. How quarantine works, the settings and rescan behavior: [Quarantine Potential Threats In-Place](/docs/mddrive/process/quarantine-potential-threats-in-place).

## [Configure Quarantine Settings for MetaDefender Drive In-Session](/docs/mddrive/process/quarantine-threats-in-session-scan#configure-quarantine-settings-for-metadefender-drive-in-session)

1. Open **Settings → Enable Quarantine**.
2. Check **Enable Quarantine**.
3. Optional: check **Automatically quarantine detected files** (no confirmation pop-up).
4. Save.

## [Quarantine Process](/docs/mddrive/process/quarantine-threats-in-session-scan#quarantine-process)

With automatic quarantine off, the **Quarantine detected files** pop-up opens after the scan:

- **Skip** with nothing selected: no file is quarantined; a normal report follows.
- Select files (or all), then **Quarantine (x)**.

The scan screen shows **Quarantining x blocked files** with progress:

## [Quarantine Results](/docs/mddrive/process/quarantine-threats-in-session-scan#quarantine-results)

When done, the **Quarantine Files** tab lists the quarantined files.

**Open folder** on a quarantined file explains why it can't be opened.

Quarantine fails when Windows Real-Time Protection is on
> Microsoft Defender Real-Time Protection may remove an infected file before MetaDefender Drive quarantines it, so the quarantine fails. Turn Real-Time Protection off before the scan, and back on afterward.

## [Reopen Quarantine Reports](/docs/mddrive/process/quarantine-threats-in-session-scan#reopen-quarantine-reports)

1. Go to **Malware Scan**, then **History**.
2. Open the **Quarantine** tab for every quarantined file.
3. Restore from here: see [Restore Quarantined Threats](https://www.opswat.com/docs/mddrive/process/restore-quarantined-threats).
