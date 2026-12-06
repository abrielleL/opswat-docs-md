<!-- source: https://www.opswat.com/docs/mddrive/process/quarantine-threats-bare-metal-scan -->

# Quarantine Potential Threats after a Bare Metal Scan

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

Quarantine after a Bare Metal scan. How quarantine works, the settings and rescan behavior: [Quarantine Potential Threats In-Place](/docs/mddrive/process/quarantine-potential-threats-in-place).

## [Configure Quarantine Settings](/docs/mddrive/process/quarantine-threats-bare-metal-scan#configure-quarantine-settings)

1. Open **Settings → Preferences** and click **Edit** on the **Quarantine Files** card.
2. Check **Enable Quarantine**.
3. Optional: check **Automatically quarantine detected files** (no confirmation pop-up).

   **In-Place Quarantine Card with options in Preferences**
4. Save.
5. **Open** on the card restores quarantined files from a record. See [Restore Quarantined Threats](/docs/mddrive/process/restore-quarantined-threats).

## [Quarantine Process](/docs/mddrive/process/quarantine-threats-bare-metal-scan#quarantine-process)

With automatic quarantine off, the **Quarantine detected files** pop-up opens after the scan:

Quarantine detected files

- **Skip** with nothing selected: no file is quarantined.

  Skip: leave the threats as they are
- Select files (or all), then **Quarantine selected**.

  Quarantine selected

The scan screen shows **Quarantining files... x of y**:

Quarantining files, with progress

## [Quarantine Results](/docs/mddrive/process/quarantine-threats-bare-metal-scan#quarantine-results)

When done, the quarantine results show:

Quarantine results

| Result | Meaning |
| --- | --- |
| Success | The file was quarantined successfully. |
| Success – File changed since scan | The file was quarantined, but its contents changed between the scan and the quarantine step. |
| Failed | The file could not be quarantined. A reason is shown alongside the result. |
| Not Quarantined | The file was identified as a threat but was not processed by the quarantine step. |

Each file's result is in the **Quarantined** column of the scan report and on the **Quarantine Files** tile.

Quarantined column in the scan report

### [Hibernated volumes](/docs/mddrive/process/quarantine-threats-bare-metal-scan#hibernated-volumes)

If Windows on the source volume was not fully shut down, the file can't be moved and **Failed** shows:

- **Windows is hibernated or Fast Startup is on. Shut down Windows fully, then scan again.**
- **...then try again.**

Shut the machine down fully (no Hibernate, no Fast Startup), then boot MetaDefender Drive and scan again.
