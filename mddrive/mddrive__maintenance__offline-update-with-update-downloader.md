<!-- source: https://www.opswat.com/docs/mddrive/maintenance/offline-update-with-update-downloader -->

# Update Engines Offline Directly on MetaDefender Drive with OPSWAT Update Downloader

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

Without MetaDefender Drive Toolkit, add the engine packages straight to the MetaDefender Drive.

Before you begin: download the engine packages with MetaDefender Update Downloader. See [Update MetaDefender Drive Offline](https://www.opswat.com/docs/mddrive/maintenance/update-engines-in-airgap).

## [Add the Engine Packages to MetaDefender Drive](/docs/mddrive/maintenance/offline-update-with-update-downloader#add-the-engine-packages-to-metadefender-drive)

1. Download the engine package files from Update Downloader.
2. Open the drive's NTFS partition and extract the *.zip* files into */update/defs/*. Each *engine.yml* and *engine.zip* must sit in the root of */update/defs/*.
3. Delete any file that is not *.zip* or *.yml*.
4. Restart and boot from the MetaDefender Drive. The engine updates are installed.

At the next boot:

- a *.zip* that no *.yml* refers to is deleted without a message (it can never be installed);
- if a *.yml* can't be read, no *.zip* is deleted.

The warning shown when an engine is not installed because its update package on the drive was incomplete

Engine package files copied into the */update/defs/* folder of the MetaDefender Drive partition

Info

The steps above only copy the definitions. The engines are installed and initiated at the next boot.

If a licensed engine is not installed because its package was incomplete, a warning shows when the update finishes: **<Engine> is not installed: its update package on the drive was incomplete. Please use Online Update or copy the engines again with MetaDefender Toolkit.** Several engines are named in one warning.

Online Update and Central Management updates never delete files in */update/defs/* they did not download.
