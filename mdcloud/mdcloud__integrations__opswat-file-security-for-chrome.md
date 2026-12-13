<!-- source: https://www.opswat.com/docs/mdcloud/integrations/opswat-file-security-for-chrome -->

# OPSWAT File Security for Chrome

[View as Markdown](https://www.opswat.com/docs/mdcloud/integrations/opswat-file-security-for-chrome.md) Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

**OPSWAT File Security for Browser** scans the files you download in Google Chrome before you open them. Each download is sent to [MetaDefender Cloud](https://metadefender.com/), or to your organization's MetaDefender Core server, and checked with 20+ anti-malware engines. Depending on the scanning workflow, MetaDefender can also return a sanitized copy of the file (Deep CDR), analyze it in a sandbox, and check it for vulnerabilities, sensitive data and AI-generated content. [Add the extension here](https://chromewebstore.google.com/detail/fjampemfhdfmangifafmianhokmpjbcj).

### [**How it works**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#how-it-works)

1. You start a download, or right-click a link and select **Scan with OPSWAT**.
2. The extension holds the file and sends it to MetaDefender. A file up to the in-memory size stays in memory and is saved to your computer only after the scan.
3. MetaDefender returns a verdict:

   - **Clean**: the file is saved.
   - **Sanitized**: a sanitized copy is saved instead of the original.
   - **Malicious**, or blocked by the scanning workflow: the file is not saved, or is removed if it was already saved, and a notification tells you.
   - **Not scanned**, for example because MetaDefender could not be reached: the file is saved and marked **Not scanned**, or blocked if **Block downloads when scanning fails** is on.
4. Every result is kept in **Scan history**.

### [**Before you start**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#before-you-start)

You need:

- **Google Chrome 120 or later.**
- **A MetaDefender Cloud account** (a free one is enough), or the address and API key of your organization's MetaDefender Core server.

### [**Install the extension**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#install-the-extension)

1. Open [OPSWAT File Security for Browser](https://chromewebstore.google.com/detail/fjampemfhdfmangifafmianhokmpjbcj) in the Chrome Web Store, click **Add to Chrome**, then **Add extension**.
2. The extension opens its **About** page and the MetaDefender Cloud sign-in page. Sign in, or create a free account. The extension scans with your account's API key, and the **About** page shows the key and its limits.
3. To keep the extension in the toolbar, click the **Extensions** icon and pin **OPSWAT File Security for Browser**.
4. Turn on the two browser settings below.

#### [**Turn on the browser settings**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#turn-on-the-browser-settings)

Two settings let the extension scan every download. Chrome only lets you turn them on yourself:

- **Allow in Incognito**: without it, downloads in Incognito windows are not scanned.
- **Allow access to file URLs**: without it, a file that is saved before it is scanned cannot be read, so it is not scanned. This applies to downloads above the in-memory size and to files behind a single-use link.

1. Open the extension's **Settings** page. The **Setup** card shows each setting as **Pending** or **Completed**.
2. Click **Open Chrome extension settings**.
3. Turn on **Allow in Incognito** and **Allow access to file URLs**.

### [**Scan downloads automatically**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#scan-downloads-automatically)

**Scan downloads** is on by default, so every download is scanned before it is saved. When a download starts:

- The extension popup opens and shows the scan's progress. If Chrome cannot open the popup, for example because the window is not focused, a notification says **Scanning** and the file name instead.
- If **Open a status tab while scanning** is on, a tab shows the progress and the result instead of the popup.
- When the scan ends, a notification shows the file name and the result, unless **Show browser notifications** is off.

These downloads are saved without a scan, and are still listed in Scan history:

- Downloads from an allowlisted domain. They show as **Skipped (allowlist)**.
- Files larger than **Skip scanning regular-link files larger than**. The popup opens to tell you, and they show as **Skipped (size)**.
- Files larger than the in-memory size, when **Downloads above this size** is set to **Skip the scan**.

To stop scanning downloads, turn off **Scan downloads** in **Settings** → **Scanning**.

#### [**Password-protected files**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#password-protected-files)

When MetaDefender needs a password to scan an archive or a document, the popup asks for it.

1. Enter the password in **Archive password** (or **Document password**). It is used once for this scan and never stored.
2. Click **Scan archive** (or **Scan document**).

If you closed the popup, open **Scan history** and click the lock icon on the file's row. You have 3 tries. The file is blocked after 3 wrong passwords, or if no password is given in time: one hour by default, or the time your organization set.

## [**Browser Extension Menu**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#browser-extension-menu)

The main navigation tool is the left side menu of the extension's page. It has four sections: **Settings**, **Scan history**, **Blocked download** and **About**, each of which is discussed in further detail below. Open it from the popup, or right-click the extension icon and select **Options**.

At the top right, the help icon links to this documentation, the Privacy Policy and the Terms of Service, and the theme icon switches between **Light Theme**, **Dark Theme** and **System Theme**. **Sign In** shows there while you are not signed in to MetaDefender Cloud.

### [**Extension popup**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#extension-popup)

Click the extension icon in the toolbar to open the popup. It shows:

- The current or most recent scan: the file name, its size, the site it came from, and its progress or verdict.
- **Scan Results**: the number of **Processed files**, **Blocked Files** and **Allowed Files**.
- **Recent**: the 3 scans before it.

Click a file name to open it in Scan history. The gear icon opens **Settings**, and **View Scan History** opens Scan history.

## [**Scan History**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#scan-history)

Scan history lists every file the extension scanned, newest first, up to the last 1,000 scans. Open it with **View Scan History** in the popup, by clicking a file name in the popup, or from the menu.

The top of the list has a **Search for ...** input to find files by name, a verdict filter to show one verdict or **AI generated content**, and a period filter to show **All time**, **Today**, the **Last 7 days** or the **Last 30 days**.

The list displays:

- **File**: the file name. Hover over it to see the full result.
- **Verdict**: the overall result, see the table below.
- **Malware**: how many anti-malware engines detected a threat, out of the engines that scanned the file.
- **AI content**: **AI generated content** or **No AI content detected**, when the scanning workflow checks for it. Click it to open the AI content results.
- **Advanced Threats**, **Vulnerabilities**, **Data Loss** and **Sanitization**: the result of each of these MetaDefender technologies, for example **Detected**, **Not Detected** or **Not Active**. They show **Pending** while the scan runs.
- **File Type**, **Size**, and when the file was **Scanned**.
- **Share Report**: the buttons for the row, see below.

Click a column header to sort by it. With more than 10 scans, the list is split into pages.

Click a row to open the scan results on MetaDefender Cloud, or on your MetaDefender Core server. The buttons in the **Share Report** column:

- **Enter password** (lock icon): scan a password-protected archive or document, see Password-protected files.
- **Scan again** (refresh icon): offered for files that were skipped, not scanned, or blocked because the scan failed or the password was wrong or missing.
- **Share**: offered for a **Clean**, **Sanitized** or **Malicious** file scanned on MetaDefender Cloud without private processing. It opens **Share scan result**, where you can copy the report link, open the MetaDefender report, or share it on X, LinkedIn or Facebook. Anyone with the link can see the report, including the file name and scan results. Sharing on Facebook copies the summary, so you can paste it into your post.
- **View scan results** (report icon): open the scan results.

| Verdict | Meaning |
| --- | --- |
| Scanning | The scan is in progress. |
| Clean | No threat detected. The file was saved. |
| Sanitized | A sanitized copy was saved instead of the original. |
| Malicious | A threat was detected. The file was blocked. |
| Blocked | The scanning workflow blocked the file without detecting a threat. |
| Password required | The scan is waiting for the file's password. |
| Skipped (size) | The file is above a size limit and was saved without a scan. |
| Skipped (allowlist) | The file comes from an allowlisted domain and was saved without a scan. |
| Not scanned | The scan could not run, and the file was saved. |
| Blocked (scan failed) | The scan could not run, and the file was blocked: **Block downloads when scanning fails** is on. |
| Blocked (wrong password) | 3 wrong passwords were entered. |
| Blocked (no password) | No password was given in time. |

Scan history is kept by the extension in your browser profile. It is separate from your account's scan history on MetaDefender Cloud or MetaDefender Core.

### [**Blocked download**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#blocked-download)

**Blocked download** in the menu lists every download the extension blocked, with the **Blocked Reason** and when it was scanned. Click a row to open its scan results, or scan it again where possible. When a file was blocked because **Allow access to file URLs** is off, the row links to the Chrome setting.

## [**Settings**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#settings)

Open **Settings** from the gear icon in the popup, or from the menu. Every change is saved as you make it. A setting set by your organization shows **Managed by your organization** and cannot be changed.

The **Setup** card at the top shows the two browser settings, see Turn on the browser settings above. The settings below it are grouped in four tabs.

### [**Scanning**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#scanning)

| Option | Applies to | Description |
| --- | --- | --- |
| Scan downloads | Cloud, Core | Scan every download before it is saved. On by default. When off, downloads are saved without a scan. |
| Scan with | Cloud, Core | The service that scans your files: **MetaDefender Cloud, default API key** (the account you are signed in with), **MetaDefender Cloud, custom API key**, or **On-premises MetaDefender Core**. |
| API key | Cloud | With a custom API key: your 32-character MetaDefender Cloud API key. It is checked with MetaDefender Cloud before it is saved. |
| Core URL, Core API key | Core | The address of your MetaDefender Core server, starting with `http` or `https`, and its API key. They are checked with the server before they are saved. |
| Plan | Cloud | Your MetaDefender Cloud plan and its scan limit. When you are not signed in, **Sign in** shows here. |
| Scanning workflow | Cloud, Core | The MetaDefender Cloud workflow, or MetaDefender Core rule, every file goes through. **Multiscanning (default)** or **Default rule** uses the one set on your account or server. |
| Private processing | Cloud | Files are not kept or shared after the scan. Available with a paid MetaDefender Cloud plan. |
| Block downloads when scanning fails | Cloud, Core | When on, a download that cannot be scanned is blocked. When off (default), it is saved and marked **Not scanned**. |

### [**Size & Performance**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#size--performance)

| Option | Applies to | Description |
| --- | --- | --- |
| Store small downloads in memory | Cloud, Core | Downloads up to this size, in MB, are held in memory and only saved after a clean verdict. This includes files behind a single-use link. Leave empty to use your account's upload limit. |
| Downloads above this size | Cloud, Core | **Save it, then scan it from disk** (default), or **Skip the scan**. |
| Skip scanning regular-link files larger than | Cloud, Core | Files above this size, in MB, are saved without a scan. Empty means no limit. |

### [**Allowlist**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#allowlist)

| Option | Applies to | Description |
| --- | --- | --- |
| Allowlisted domains | Cloud, Core | Downloads from these domains and their subdomains are not scanned. They are listed in Scan history as **Skipped (allowlist)**. |

### [**Notifications & Browsing**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#notifications--browsing)

| Option | Applies to | Description |
| --- | --- | --- |
| Show browser notifications | Cloud, Core | A notification when a scan completes or a download is blocked. On by default. |
| Open a status tab while scanning | Cloud, Core | Shows the progress and the result in a new tab, with **Download sanitized file**, **Retry scan** and **View details** when they apply. Off by default. |
| Safe URL | Cloud | Warns before opening a website flagged as harmful. The address of each page you open is sent to MetaDefender Cloud. Off by default. |
| Usage tracking | Cloud | Sends your user id to MetaDefender Cloud with file uploads. The counts of your scans and their verdicts per browser profile stay on your device. Off by default. |

## [**About**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#about)

The **About** page is where your account info is displayed, and it opens when you install the extension. It shows:

- With MetaDefender Cloud: your API key, its limit interval, its Reputation, Prevention and Sandbox API limits, the maximum file size, and **License User**: **Paid** or **Free**. When you are not signed in, it asks you to sign in or add an API key in Settings.
- With MetaDefender Core: the Core URL, its API key and the rule. MetaDefender Cloud limits do not apply.

The extension uses the same account as MetaDefender Cloud. To raise your limits, [contact OPSWAT Sales](https://www.opswat.com/contact).

## [**Deployment & management options**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#deployment--management-options)

Administrators can force-install the extension on managed Chrome and Edge browsers and lock its settings with a policy. Every setting set this way shows **Managed by your organization**; the others stay under the user's control. Supported channels:

- **Group Policy** (ADMX template), for Chrome and Edge on Windows
- **Microsoft Intune** (Microsoft Endpoint Manager), for Chrome and Edge on Windows
- **Google Admin console** (Chrome Enterprise / ChromeOS), for Chrome on any OS
- **macOS configuration profile**, for Chrome and Edge on macOS
- **Linux policy file**, for Chrome on Linux

A policy cannot turn on **Allow in Incognito** or **Allow access to file URLs**; it can require them, in which case downloads are paused until the user turns both on. Policies written for version 4.x keep working without changes.

Go to the Chrome Web Store and [add OPSWAT File Security for Browser here](https://chromewebstore.google.com/detail/fjampemfhdfmangifafmianhokmpjbcj).

### [**OPSWAT File Security for Browser available for EDGE Browser**](/docs/mdcloud/integrations/opswat-file-security-for-chrome#opswat-file-security-for-browser-available-for-edge-browser)

Enhance your file security protection directly in Microsoft EDGE Browser. OPSWAT File Security for Browser extension protects your sensitive documents with advanced threat detection, quick access controls, and seamless browser integration - safeguarding every file you download from the internet. Edge installs the extension from the Chrome Web Store.
