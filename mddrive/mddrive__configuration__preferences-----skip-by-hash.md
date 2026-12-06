<!-- source: https://www.opswat.com/docs/mddrive/configuration/preferences-----skip-by-hash -->

# Preferences → Skip By Hash

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

**Skip by Hash** excludes a file from later scans by its hash, not its name or path.

From 4.4.9, the list of any enrolled drive can be managed from OPSWAT Central Management (see [Manage MetaDefender Drives with OPSWAT Management](https://www.opswat.com/docs/mddrive/configuration/managing-drives-with-central-management)).

Preferences > Skip by Hash

## [Add an Entry on MetaDefender Drive](/docs/mddrive/configuration/preferences-----skip-by-hash#add-an-entry-on-metadefender-drive)

1. Go to **Preferences > Skip by Hash**.
2. Click **Edit Settings**, then **Add**.
3. Enter the **File name**, its **SHA1** or **SHA256**, and a **Reason**.
4. Click **Save**.

Add a file hash to skip

## [Field limits](/docs/mddrive/configuration/preferences-----skip-by-hash#field-limits)

| Field | Limit |
| --- | --- |
| File name | 255 characters |
| SHA1 hash | Exactly 40 hexadecimal characters |
| SHA256 hash | Exactly 64 hexadecimal characters |
| Reason | 30 characters |

## [Remove an Entry](/docs/mddrive/configuration/preferences-----skip-by-hash#remove-an-entry)

Removal affects only later scans. Existing reports keep their "Skipped by hash - <reason>" line.

## [Import a List of File Hash Values](/docs/mddrive/configuration/preferences-----skip-by-hash#import-a-list-of-file-hash-values)

From 4.4.10, administrators can import a hash list. See [Skip by Hash](/docs/mddrive/getting-started/skip-by-hash-using-dtk).

Import a hash list from Drive Toolkit

## [Add an Entry on My OPSWAT Central Management](/docs/mddrive/configuration/preferences-----skip-by-hash#add-an-entry-on-my-opswat-central-management)

Add hashes centrally in My OPSWAT Central Management: **Inventory → Devices → Settings → Skip by Hash**.

Skip by Hash in My OPSWAT Central Management

Caution

An enrolled Drive uses the Skip by Hash list from Central Management.

Hashes added on the Drive after enrollment reach Central Management only when the Drive enrolls again.
