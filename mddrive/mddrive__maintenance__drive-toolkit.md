<!-- source: https://www.opswat.com/docs/mddrive/maintenance/drive-toolkit -->

# Maintain and Update MetaDefender Drive by MetaDefender Drive Toolkit

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

Use **MetaDefender Drive Toolkit** to keep your MetaDefender Drives up to date and to fix a Drive that does not work as expected. To install the Toolkit and check what the Toolkit computer needs, see [Getting Started with MetaDefender Drive Toolkit](/docs/mddrive/getting-started/drive-toolkit).

## [Keep Drives Up to Date](/docs/mddrive/maintenance/drive-toolkit#keep-drives-up-to-date)

| Task | How |
| --- | --- |
| **Update the Toolkit and the Drive image** | When a new version is available, a yellow bar on the Toolkit opens the **Updates** page. The Toolkit updates itself first, then downloads the new Drive image. See [Updates](/docs/mddrive/getting-started/update-drive-and-toolkit). |
| **Install the new image on your Drives** | Flash the downloaded image from the **Create Drives** page. Each Drive's settings, configurations and reports are backed up first and restored after the flash. See [Create MetaDefender Drives](/docs/mddrive/getting-started/create-drive). |
| **Update engines** | Download the engine updates, then copy them to the Drives from **Manage Engines**. The engines are installed on the next boot. See [Update Engines](/docs/mddrive/getting-started/update-engines). |
| **Update without internet access** | See [Update Engines and Drive Image Offline Using Drive Toolkit](/docs/mddrive/maintenance/offline-update-with-drive-drive-toolkit) and [Side-loading MetaDefender Drive Image and Engines for Drive Toolkit](/docs/mddrive/knowledge-base/side-loading-metadefender-drive-image-and-engines). |
| **Update from Central Management** | When your Drives are enrolled in My OPSWAT Central Management, the Toolkit can download the Drive image and engines from it. See [My OPSWAT Central Management Integration](/docs/mddrive/getting-started/central-management-integration). |
| **Activate or reactivate a license** | See [License Activations](/docs/mddrive/getting-started/activations) and [License Reactivation](/docs/mddrive/knowledge-base/reactivate-license). |

## [Fix a Drive](/docs/mddrive/maintenance/drive-toolkit#fix-a-drive)

1. **Reflash the Drive.** If a Drive misbehaves after an update, or its software is damaged, flash the latest image again from the **Create Drives** page. Reports and settings are kept. See [Create MetaDefender Drives](/docs/mddrive/getting-started/create-drive).
2. **The Drive does not boot, or Windows reports it as corrupted.** Follow [MetaDefender Drive Fails to Boot](/docs/mddrive/knowledge-base/restoring-metadefender-drive). It starts with the Toolkit and, if that is not enough, explains how to wipe the Drive with Windows tools and restore it with the Toolkit.

   Wiping Erases All Data

   Wiping a Drive removes all its data, including scan reports and settings. Copy anything you need off the Drive first. A reflash from the Toolkit does not wipe the Drive.
3. **The Toolkit does not see the Drive.** See [Toolkit Fails to Detect Some Drives](/docs/mddrive/knowledge-base/failed-to-detect-or-interact-with-drives).
4. **The Toolkit says no Drive image is found.** See [How to fix the "No drive image found" issue?](/docs/mddrive/knowledge-base/how-to-fix-the--no-drive-image-found---issue-).
5. **Still not fixed.** Generate a support package from **Advanced Options** → **Support** and send it to OPSWAT support. See [Support](/docs/mddrive/getting-started/advanced-support).
