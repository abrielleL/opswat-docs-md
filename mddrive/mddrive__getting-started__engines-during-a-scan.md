<!-- source: https://www.opswat.com/docs/mddrive/getting-started/engines-during-a-scan -->

# Engines During a Scan

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

While a scan runs, MetaDefender Drive watches the memory used by the selected anti-malware engines. If an engine uses too much memory, MetaDefender Drive restarts it so the scan can go on.

When this happens:

- The scan waits while the engine finishes the files it is scanning and starts again.
- A warning names the engine and says what is happening.
- Files the engine did not finish are reported without its result. The results from the other engines are kept.
- The restart is shown only by this warning. The Engines page cannot be opened while a scan runs, and the Initializing Engines window does not open for a restart.

Turn this off, or stop engines that keep failing, with **Restart Engines That Exhaust Memory During a Scan** and **Stop Unstable Engines During a Scan** in [Preferences → Scan Settings](/docs/mddrive/configuration/preferences---scan-settings).

## [Warnings You May See During a Scan](/docs/mddrive/getting-started/engines-during-a-scan#warnings-you-may-see-during-a-scan)

| Warning | What it means | What to do |
| --- | --- | --- |
| *Engine* is using too much memory and is being restarted. Scanning waits while it finishes the files it is scanning and until it is ready again; files it does not finish within a minute will be reported without its result. | The engine is being restarted to free memory. | Wait. The scan continues by itself. |
| *Engine* did not become ready again after a restart. Files will be reported without its result. | The engine could not be switched back on. | Let the scan finish. If it happens often, contact OPSWAT Support. |
| *Engine* was stopped for the rest of this scan because it became unstable. The remaining files are scanned without it. | **Stop Unstable Engines During a Scan** is on, and the engine was restarted or crashed three times. | Let the scan finish. If you need results from every engine, scan the remaining files again. |

## [In the Scan Report](/docs/mddrive/getting-started/engines-during-a-scan#in-the-scan-report)

The TXT and PDF scan reports add a **Note** line under each engine that was restarted, crashed, or stopped during the scan. For example:

`Note: Restarted 2 times to release memory; Stopped for the rest of the scan at 10:42:07`

Note

When the scan ends, MetaDefender Drive switches back on every engine that was left off by a restart or stopped during the scan. On the Engines page, the engine returns to **Active** once it is ready. If it could not be switched back on, it shows **Available**, and the next scan switches it on.
