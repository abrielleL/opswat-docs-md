<!-- source: https://www.opswat.com/docs/mddrive/getting-started/scan-from-metadefender-drive-in-session -->

# Getting Started with MetaDefender Drive In-Session

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

MetaDefender Drive works out of the box. With Windows running, plug the Drive into a USB Type-A port.

Prerequisite

In-Session requires Windows 10 or later on a 64-bit x86 (x86-64) device with 4 CPU cores and 4 GB RAM. See [System Requirements and Compatibility](https://www.opswat.com/docs/mddrive/getting-started/system-requirements-and-compatibility#metadefender-drive-in-session).

Caution

No ARM processors: run In-Session on a 64-bit x86 (x86-64) Windows device.

Firewall and Proxy

Behind a firewall or proxy, allow the addresses In-Session needs. See [Configure Firewall and Network Proxy](/docs/mddrive/advanced-usages/configure-firewall-and-network-proxy).

1. In the ***root*** of the MetaDefender Drive partition, open ***MetaDefender Drive In-Session Scan.exe***.
2. In-Session starts with a splash screen.

   In-Session splash screen

   Launching In-Session from Smart Touch

   On Drive with Smart Touch, the Smart Touch screen shows **In-Session Scan Detected**.
3. The app opens on **Overview**. **Posture Check** runs **Deep Compliance** first, then **Malware scan**.

   With **Auto Run** on, a banner reads **Smart Scan starts automatically in …** with **Cancel** and **Start Now**. When the countdown ends, the scan runs to the end.

   Auto Run countdown banner: Cancel or Start Now
4. Run a scan from the **Malware Scan** tab, then open its report. Posture Check results, scan types and reports: [Perform In-Session Scans](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session).

## [Engines](/docs/mddrive/getting-started/scan-from-metadefender-drive-in-session#engines)

In-Session has its own built-in engines: Bitdefender, ESET and OPSWAT Predictive Alin AI. [MetaDefender Drive Toolkit](/docs/mddrive/getting-started/drive-toolkit) copies newer ones to the Drive; In-Session uses them from its next start. Details: [Update Engines](/docs/mddrive/getting-started/update-engines).

Scan Engine Details: 3/3 engines ready

## [Settings](/docs/mddrive/getting-started/scan-from-metadefender-drive-in-session#settings)

Auto Run, Posture Check options, the scan types shown, and Smart Scan are set on the In-Session **Settings** page. On a Drive enrolled in Central Management, they are set from Central Management and the page is view-only. Details: [Settings for MetaDefender Drive In-Session](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#settings-for-metadefender-drive-in-session) and [Manage In-Session settings with Central Management](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#manage-in-session-settings-with-central-management).

Keep In-Session up to date and managed:

- [MetaDefender Drive Toolkit](/docs/mddrive/getting-started/drive-toolkit)
- [Manage MetaDefender Drives with OPSWAT Management](/docs/mddrive/configuration/managing-drives-with-central-management)
