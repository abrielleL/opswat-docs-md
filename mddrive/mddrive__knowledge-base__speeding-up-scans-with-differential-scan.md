<!-- source: https://www.opswat.com/docs/mddrive/knowledge-base/speeding-up-scans-with-differential-scan -->

# Speeding Up Scans with Differential Scan

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
## [Overview](/docs/mddrive/knowledge-base/speeding-up-scans-with-differential-scan#overview)

A full scan of a large disk can take hours or days. A device scanned often (e.g. several times a week) was re-scanned from scratch each time, though most files had not changed.

## [Solution](/docs/mddrive/knowledge-base/speeding-up-scans-with-differential-scan#solution)

Turn on **Differential Scan** (**Settings → Preferences → Scan Settings**). Every scanned file's hash is stored on the device; a later scan with the same settings sends only new, changed or expired files to the engines.

Example: a laptop with 1,908,762 files (887.20 GB) took **53:23:54** on the first Full Scan and **02:14:17** on the second, nearly 24× faster with no loss of coverage.

Setup, the skip rules and hash retention: [Differential Scan](/docs/mddrive/process/speeding-up-scans-with-differential-scan).
