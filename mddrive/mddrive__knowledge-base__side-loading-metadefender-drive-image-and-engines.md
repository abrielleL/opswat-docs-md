<!-- source: https://www.opswat.com/docs/mddrive/knowledge-base/side-loading-metadefender-drive-image-and-engines -->

# Side-loading MetaDefender Drive Image and Engines for Drive Toolkit

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
#### [Overview:](/docs/mddrive/knowledge-base/side-loading-metadefender-drive-image-and-engines#overview)

Copy the MetaDefender Drive image and engines from a Toolkit with internet to a Toolkit on an air-gapped workstation.

#### [MetaDefender Drive Image location:](/docs/mddrive/knowledge-base/side-loading-metadefender-drive-image-and-engines#metadefender-drive-image-location)

In the Toolkit folder, open *../../MetaDefenderDriveToolkit/current* (1). It must hold:

- *release-note.html*
- *mdd-dd.yml*
- *mdd-pkg.dd*
- *partition-layout-info*

Image files in the current folder

#### [MetaDefender Drive engines location:](/docs/mddrive/knowledge-base/side-loading-metadefender-drive-image-and-engines#metadefender-drive-engines-location)

- *../../MetaDefenderDriveToolkit/engines* (1): engine definitions and databases (2) for the Boot Scan session.

Boot Scan engines in the engines folder

- *../../MetaDefenderDriveToolkit/wins_defs* (1): databases and engine packages (2) for the In-Session scan.

In-Session engines in the wins_defs folder

#### [Side loading Image and Engines:](/docs/mddrive/knowledge-base/side-loading-metadefender-drive-image-and-engines#side-loading-image-and-engines)

Copy the folders with a secure USB storage into the same folders of the air-gapped Toolkit:

| Folder | Holds |
| --- | --- |
| *../../MetaDefenderDriveToolkit/current* | Image |
| *../../MetaDefenderDriveToolkit/engines* | Boot Scan engines |
| *../../MetaDefenderDriveToolkit/win_defs* | In-Session engines |
