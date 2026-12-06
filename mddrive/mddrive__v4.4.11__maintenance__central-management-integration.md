<!-- source: https://www.opswat.com/docs/mddrive/v4.4.11/maintenance/central-management-integration -->

# My OPSWAT Central Management Integration

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

When a MetaDefender Drive is managed by My OPSWAT Central Management (OCM), the MetaDefender Drive Toolkit can connect to the same OCM. On the **My OPSWAT Integration** page, the Toolkit sends scan reports to OCM and downloads updates from OCM instead of the OPSWAT update server.

## [Connect the Toolkit to Central Management](/docs/mddrive/v4.4.11/maintenance/central-management-integration#connect-the-toolkit-to-central-management)

- **Server URL** — the OCM integration address for MetaDefender Drive.
- **Registration Code** — the code that identifies this device to OCM.

Managed drives

These values come from the managed MetaDefender Drive. When a managed drive is plugged in, the Toolkit fills them in for you.

## [Choose what to synchronize](/docs/mddrive/v4.4.11/maintenance/central-management-integration#choose-what-to-synchronize)

- **Automatically sync report after scan** — after each scan, the Toolkit sends the scan report to OCM.
- **Update from this Central Management server** — the Toolkit gets updates from OCM instead of the OPSWAT update server:

  - **MetaDefender Drive Image** — the Toolkit downloads the MetaDefender Drive image from OCM.
  - **Engines and Technologies** — the Toolkit downloads engine and technology updates from OCM.

## [Update the MetaDefender Drive image from Central Management](/docs/mddrive/v4.4.11/maintenance/central-management-integration#update-the-metadefender-drive-image-from-central-management)

With **MetaDefender Drive Image** turned on, the Toolkit checks OCM for a newer drive image.

Prerequisite

Please make sure My OPSWAT Central Management is reachable and is version 10.7.26080 or later, and that every drive plugged into the Toolkit uses the same OCM with image update turned on.

- When OCM has a newer image, the Toolkit offers it like any other update. A banner appears on the **Dashboard**, and you download it from **Advanced Options > Updates**.
- When OCM has no image yet, this is not an error. The Toolkit reports that no new image is available and asks OCM to prepare one.
- When the prerequisites are not met, the Toolkit updates from the OPSWAT update server as before.

If a check fails

When the Toolkit cannot reach or read from My OPSWAT Central Management, the Dashboard shows one short message that says what went wrong and what to do — for example, to check the connection or to update OCM to the required version.
