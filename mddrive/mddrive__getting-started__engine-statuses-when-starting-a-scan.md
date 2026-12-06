<!-- source: https://www.opswat.com/docs/mddrive/getting-started/engine-statuses-when-starting-a-scan -->

# Engine Statuses When Starting a Scan

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

When you start a scan or a forensic collection, MetaDefender Drive switches on the engines the scan needs and switches off the ones it does not need. The **Initializing Engines** window lists every engine while this happens, with the engines that are not ready yet at the top.

- The statuses refresh every few seconds.
- The scan starts by itself once every engine it needs is ready.
- The window has no time limit. It stays open until every engine the scan needs is ready, an engine fails, or you click **Cancel**.

| Status | What it means | What to do |
| --- | --- | --- |
| **Ready to scan** | The engine is on and ready for this scan. | Nothing. |
| **Scheduled** | The engine is installed and being switched on for this scan. | Wait. |
| **Not Selected** | This scan does not use the engine. | Nothing. |
| **Prepared**, **Downloading**, **Staging**, and the other install statuses | Same meaning as on the [Engines page](/docs/mddrive/getting-started/drive-bare-metal-engine-statuses): the engine is still being installed. | Wait, or click **Cancel** and start the scan when the Engines page shows the engine as **Active**. |
| **Download Failed**, **Failed**, and the other failure statuses | Same meaning as on the Engines page. | The scan cannot use the engine. See [Messages When Starting a Scan](/docs/mddrive/getting-started/engine-statuses-when-starting-a-scan#messages-when-starting-a-scan). |

## [Why the Same Engine Can Read Differently](/docs/mddrive/getting-started/engine-statuses-when-starting-a-scan#why-the-same-engine-can-read-differently)

| Engines page | Initializing Engines | Why |
| --- | --- | --- |
| Active | Ready to scan | Same status, different wording. |
| Available | Scheduled | The engine is installed but switched off. The scan is switching it on, so it shows orange until it is ready. |
| Any status | Not Selected | The scan does not use the engine, so its install status does not matter here. |
| Licensed | Not listed | The engine is not installed, so there is nothing for the scan to switch on. |

## [Messages When Starting a Scan](/docs/mddrive/getting-started/engine-statuses-when-starting-a-scan#messages-when-starting-a-scan)

| Message | What it means | What to do |
| --- | --- | --- |
| Engines are still being installed (N of M ready). Please wait for the installation to complete before scanning. | An engine update is still installing engines. Scanning now would leave some engines out. | Wait until the Engines page shows the engines as **Active**, then start the scan again. |
| **Engine Update Warning**: Some engines are not ready to use and will affect the overall scan results. Are you sure you want to continue? | One or more engines the scan needs are not ready. When the drive can tell which engines, the message names them. | Click **Yes** to scan with the engines that are ready. The results may be incomplete. For full coverage, click **No** and run an engine update. |
| **Engine Policy Violation**: N engines have been outdated for over N days. Please update them to continue, or cancel to select a different scan type allowed by policy. | Your engine policy does not allow scanning with engines this old. | Click **UPDATE ENGINES** to open the Engines page, or **Edit Anti-Malware Engines Settings** to change which engines are used. You can also click **Cancel** and choose a scan type the policy allows. |
| Malware engines are not active and scanning cannot start. Install or Update the engines to enable scanning. | An engine the scan needs could not be switched on, or no engines are installed. | Open the Engines page, fix any engine that needs attention, then scan again. |
| The File Type and Archive engines are not ready, so scanning cannot start. Please try again once both engines are available. | Every scan needs the File Type and Archive engines, and they were not ready in time. | Check the **Archive / FileType Engines** tab on the Engines page. If either engine needs attention, run an engine update, then try again. |

The **Engine Update Warning** dialog shown when some engines are not ready before a scan

## [If the Window Stays on the Same Statuses](/docs/mddrive/getting-started/engine-statuses-when-starting-a-scan#if-the-window-stays-on-the-same-statuses)

Click **Cancel**, open the Engines page, and handle any engine that is not **Active** or **Available**. See [Drive Bare Metal Engine Statuses](/docs/mddrive/getting-started/drive-bare-metal-engine-statuses).
