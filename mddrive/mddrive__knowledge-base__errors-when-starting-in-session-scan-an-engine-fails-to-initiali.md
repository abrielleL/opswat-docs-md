<!-- source: https://www.opswat.com/docs/mddrive/knowledge-base/errors-when-starting-in-session-scan-an-engine-fails-to-initiali -->

# Errors when starting In-Session Scan: An engine fails to initialize after a definitions update

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
#### [Overview:](/docs/mddrive/knowledge-base/errors-when-starting-in-session-scan-an-engine-fails-to-initiali#overview)

When running **MetaDefender Drive In-Session Scan**, one engine fails to initialize, for example only 2 of 3 engines are ready. This happens when the Drive has newer engine definitions than its built-in engine supports.

In-Session **Scan Engine Details**: one engine failed to initialize (2/3 engines ready)

#### [Solutions:](/docs/mddrive/knowledge-base/errors-when-starting-in-session-scan-an-engine-fails-to-initiali#solutions)

Update the Drive with MetaDefender Drive Toolkit. In-Session Scan then updates the engine itself, and all engines are ready.

1. In MetaDefender Drive Toolkit, click **Check for Updates** and wait until all engine update downloads are completed.
2. Click **Copy Engines to Drive**.
3. On the Windows computer, open the MetaDefender Drive partition and run **MetaDefender Drive In-Session Scan.exe**.
4. Check that all engines are ready and none has failed.

In-Session **Scan Engine Details** after the update: 3/3 engines ready

For more details, see [Update Engines](https://www.opswat.com/docs/mddrive/getting-started/update-engines).

Info

This is fixed in MetaDefender Drive 4.4.11 and 4.4.12, with MetaDefender Drive Toolkit 3.8.11 and 3.8.12. From these versions, **Copy Engines to Drive** copies each In-Session engine package with its definitions, and In-Session Scan replaces its older built-in engine with it.
