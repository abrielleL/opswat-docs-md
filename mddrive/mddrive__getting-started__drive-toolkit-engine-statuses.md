<!-- source: https://www.opswat.com/docs/mddrive/getting-started/drive-toolkit-engine-statuses -->

# Drive Toolkit Engine Statuses

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

MetaDefender Drive Toolkit downloads engine packages to your Windows PC so you can copy them to drives. The **Engines** page lists every engine in two groups:

- **Bare-Metal Engines and technologies**: The engines the drive uses when you boot a device from it.
- **In-Session Engines**: The engines used for in-session scans.

Each engine has two packages: the engine and its database. The **Version** and **Database** columns show the version of each package the PC holds. The **Status** column shows one status for the whole engine.

If the page shows **No engines have been downloaded yet**, no engine packages are on the PC. Please select **Check for Updates** to download them. While the update runs, the page shows **Checking for engine updates**.

## [Status Column](/docs/mddrive/getting-started/drive-toolkit-engine-statuses#status-column)

| Status | What it means | What to do |
| --- | --- | --- |
| **Ready** | Both packages are on the PC and passed their check. The engine can be copied to a drive. | Nothing. |
| **Outdated** | The engine is ready, but a newer package is available, or the last update could not download it. | Select **Check for Updates** to get the newer package. If the last update failed, a warning icon is shown; hover over the status to see why. |
| **Unknown** | The engine is ready, but the Toolkit's last check for updates could not reach the download source, so it cannot tell whether a newer package is available. | Hover over the status to see the source the Toolkit checked: the OPSWAT update server, or My OPSWAT Central Management with its address. Check this PC's connection to it, then select **Check for Updates**. |
| **Downloading** | A package is being downloaded. A progress bar shows how far it has got, and the download speed once it is known. | Wait. |
| **Verifying** | A downloaded package is being checked. | Wait. |
| **Not ready** | A package is missing, or a downloaded package is incomplete or damaged. The engine cannot be copied to a drive. | Hover over the status to see why, then select **Check for Updates** to download the package again. |

MetaDefender Drive Toolkit Engines page with every engine and In-Session engine **Ready** and **Up to date**

## [Notes Under Each Version](/docs/mddrive/getting-started/drive-toolkit-engine-statuses#notes-under-each-version)

| Note | What it means |
| --- | --- |
| **Up to date** | The PC holds the newest package. |
| **New version available** / **New database available** | A newer engine or database package is available. |
| **Updated … ago** | The Toolkit cannot tell whether a newer package is available, so it shows how old the package is. |
| **Updated … ago** with a warning icon | The database is more than 7 days old, and the Toolkit cannot tell whether a newer one is available. |

MetaDefender Drive Toolkit Engines page with **Verifying**, **Outdated** and **New database available** states

Note

The Toolkit checks for new packages when it starts and each time you select **Check for Updates**. If the check cannot reach the update server, for example when the PC is offline, the page shows how old each package is instead of **Up to date**. Please select **Check for Updates** again once the PC is online.

MetaDefender Drive Toolkit Engines page while engine packages download after **Check for Updates**

## [Why an Engine Is Outdated or Not Ready](/docs/mddrive/getting-started/drive-toolkit-engine-statuses#why-an-engine-is-outdated-or-not-ready)

When the last update could not download a package, the **Outdated** or **Not ready** status shows a warning icon. Hover over it to see **Update failed**, the cause with one action, and each package that failed, for example **Database: Failed to update to 1796343906.**

| Cause shown | What to do |
| --- | --- |
| **Network connection lost during download.** | Reconnect, then select **Check for Updates**. |
| **The update could not be saved on this PC.** | Check free disk space, then select **Check for Updates**. |
| **Another program on this PC was holding the downloaded file.** | Wait a moment, then select **Check for Updates**. |
| **The OPSWAT update server could not provide the update.** or **My OPSWAT Central Management could not provide the update.** | Select **Check for Updates** later. |

A **Not ready** engine without a failed update says what is wrong with its packages:

| Message | What to do |
| --- | --- |
| **The database is not on this PC. Select Check for Updates to download it.** | Select **Check for Updates**. |
| **The engine is not on this PC. Select Check for Updates to download it.** | Select **Check for Updates**. |
| **A downloaded file is incomplete or damaged. Select Check for Updates to download it again.** | Select **Check for Updates**. |

An **Unknown** engine shows: **Unable to determine whether the current version/database is up to date. Please check connection to download source**, followed by the source the Toolkit checked when it can be named.
