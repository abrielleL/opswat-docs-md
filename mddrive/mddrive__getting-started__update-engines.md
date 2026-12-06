<!-- source: https://www.opswat.com/docs/mddrive/getting-started/update-engines -->

# Update Engines

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

MetaDefender Drive Toolkit automatically checks for the latest engine versions included in your license. The downloaded updates will be stored in the host device's local storage. From the **Manage Engines** page, you can check if any of your drives' engines is outdated so you can copy the latest version to this drive.

1. Click **Check for Updates** and wait until all engine update downloads are completed and the engines show the **ready** status under the **Version** and **Database** columns, then click the **Copy Engines to Drive** button.

MetaDefender Drive Toolkit **Manage Engines** page while engine databases download

MetaDefender Drive Toolkit **Manage Engines** page with every engine and database ready and up to date

Drive Toolkit will download all of the engines that are available for every license tier

Please notice that by click check for updates, all of engines that are available for all of license tiers will be downloaded, including the engines for In-Session scanner.

Error

If you click the **Copy Engines to Drive** button before the engine updates are downloaded, you will receive the following *"Engine update is still in progress"* error.

The **Engine Update Warning** shown when engines are copied while their update is still in progress

2. Track the engines copying progress until you see the *"Engines copied successfully"* status displayed next to all drives.

Info

Copying engines to MetaDefender Drive from MetaDefender Drive Toolkit's Manage Engines page copies the engine definition packages to the MetaDefender Drives, and the In-Session engine packages as well.

For MetaDefender Drive In-Session, it copies each In-Session engine (Bitdefender, ESET and OPSWAT Predictive Alin AI) together with its definitions.

The engines will be fully installed and become fully functional with the next boot.

If a licensed engine is still not installed after that boot because its package was incomplete, MetaDefender Drive shows a warning notification when the engine update finishes: **<Engine> is not installed: its update package on the drive was incomplete. Please use Online Update or copy the engines again with MetaDefender Toolkit.**

When In-Session Scan starts, it checks the copied engine package and replaces its older built-in engine.

.
