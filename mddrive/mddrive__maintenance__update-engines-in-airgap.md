<!-- source: https://www.opswat.com/docs/mddrive/maintenance/update-engines-in-airgap -->

# Update MetaDefender Drive Offline In AirGapped Environment

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
## [Update MetaDefender Drive Offline](/docs/mddrive/maintenance/update-engines-in-airgap#update-metadefender-drive-offline)

In air-gapped environments, MetaDefender Drive, the Toolkit and Smart Touch can't reach the OPSWAT update servers. This section keeps engines and versions up to date offline.

- Engines are updated with **MetaDefender Update Downloader**, for the Drive, the Toolkit and Smart Touch (in **Ready To Scan** mode Smart Touch works as a MetaDefender Drive).
- The Smart Touch application itself uses a separate offline package from My OPSWAT.

## [How the Offline Update Works](/docs/mddrive/maintenance/update-engines-in-airgap#how-the-offline-update-works)

1. On a system with internet, download the engine packages with MetaDefender Update Downloader.
2. Carry them to the isolated environment on portable media.
3. Apply them with one of the methods below.

## [Step 1: Set Up MetaDefender Update Downloader](/docs/mddrive/maintenance/update-engines-in-airgap#step-1-set-up-metadefender-update-downloader)

This assumes Update Downloader runs in your network. If not, install it: [MetaDefender Update Downloader](https://www.opswat.com/docs/mddownloader).

1. Add MetaDefender Drive as a product: [Add a new product on Update Downloader](https://docs.opswat.com/mddownloader/operating/products#add-a-new-product-on-update-downloader).
2. Download the engine packages: [Download all update packages](https://docs.opswat.com/mddownloader/operating/download-all-update-packages).

Info

Only updating the Smart Touch application? Skip this step; its package comes from My OPSWAT.

Info

In **Device Scanning** mode, MetaDefender Drive with Smart Touch works like a regular MetaDefender Drive.

## [Step 2: Choose Your Update Method](/docs/mddrive/maintenance/update-engines-in-airgap#step-2-choose-your-update-method)

| If you are updating... | Then follow... |
| --- | --- |
| Engines or the MetaDefender Drive image, and you have access to MetaDefender Drive Toolkit | [Update Engines and Drive Image Offline Using Drive Toolkit](/docs/mddrive/maintenance/offline-update-with-drive-drive-toolkit) |
| Engines directly on a MetaDefender Drive device or a Smart Touch device in Ready To Scan mode, without Drive Toolkit | [Update Engines Offline Directly on MetaDefender Drive](/docs/mddrive/maintenance/offline-update-with-update-downloader) |
| Update Smart Touch Offline | [Update MetaDefender Drive with Smart Touch Offline](/docs/mddrive/maintenance/offline-update-smart-touch) |

## [Alternative: Update Engines and Drive Image Without Update Downloader](/docs/mddrive/maintenance/update-engines-in-airgap#alternative-update-engines-and-drive-image-without-update-downloader)

If the Drive can reach an on-premises My OPSWAT Central Management, or a MetaDefender Kiosk connected to one, update without Update Downloader:

- **From My OPSWAT Central Management**: an enrolled Drive (Central Management 7.8 or later) fetches engine definitions and Drive upgrades from the server. Enable **Update definitions from this OCM** and **Update version from this OCM** when enrolling; the Drive then upgrades to the version hosted there. See [Manage MetaDefender Drives with OPSWAT Management](https://www.opswat.com/docs/mddrive/configuration/managing-drives-with-central-management) and [Enroll MetaDefender Drive to Central Management Server from MetaDefender Drive User Interface](https://www.opswat.com/docs/mddrive/configuration/enroll-cm-from-drive).
- **From MetaDefender Kiosk**: from Drive v4.4.5 and Toolkit v3.8.5, one insertion into a Kiosk with the Drive integration enabled syncs reports, updates engines and upgrades the Drive. The integration must be set up on the Kiosk. See [Use MetaDefender Drive with MetaDefender Kiosk](https://www.opswat.com/docs/mddrive/configuration/use-metadefender-drive-with-kiosk).

Info

If the Drive's Central Management is unreachable at boot, update the engines with MetaDefender Drive Toolkit.
