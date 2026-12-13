<!-- source: https://www.opswat.com/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6 -->

# Deploy and Configure

[View as Markdown](https://www.opswat.com/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6.md) Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

Administrators can install the extension on managed Chrome and Edge browsers and push its settings centrally.

| Channel | Browsers | Section |
| --- | --- | --- |
| Group Policy (Active Directory) | Chrome, Edge on Windows | Group Policy |
| Microsoft Intune (Microsoft Endpoint Manager) | Chrome, Edge on Windows | Microsoft Intune |
| Google Admin console (Chrome Enterprise / ChromeOS) | Chrome on any OS | Google Admin console |
| Configuration profile | Chrome, Edge on macOS | macOS |
| Policy file | Chrome on Linux | Linux |

## [What a policy can and cannot do](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#what-a-policy-can-and-cannot-do)

- **Can**: force-install the extension (ExtensionInstallForcelist), and push its settings as one value named settings holding a JSON object. Every key set in that object is locked in the extension's Settings page and shown as "Managed by your organization". Keys left out stay under the user's control.
- **Cannot**: turn on "Allow in Incognito" or "Allow access to file URLs" for the extension. Chrome and Edge only let the user flip those in chrome://extensions / edge://extensions. Use compliance_enforcement to make them mandatory: downloads are held until the user turns both on, with a checklist that walks them through it.

## [Extension ID](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#extension-id)

The templates below carry the placeholder EXTENSION_ID wherever the extension's ID belongs. Before using them, replace every EXTENSION_ID with your extension's 32-letter ID:

- Chrome Web Store: the last part of the extension's store URL.
- Or install the extension once and copy the ID from chrome://extensions / edge://extensions (turn on "Developer mode" to see it).

Edge installs the extension from the Chrome Web Store, so it uses the same ID and the same update URL https://clients2.google.com/service/update2/crx.

## [Settings keys](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#settings-keys)

The settings value is a JSON object. Use the type listed for each key: a value outside the allowed values falls back to the default, and an unknown key is ignored.

| Key | Type | Allowed values | Default | Effect |
| --- | --- | --- | --- | --- |
| scan_downloads | boolean |  | false | Scan every download. |
| scan_service | string | cloud, custom, core | cloud | Scan with MetaDefender Cloud on the default key, MetaDefender Cloud on custom_apikey, or on-premises MetaDefender Core. When unset, core is picked if core_url and core_apikey are set, else custom if custom_apikey is set. |
| custom_apikey | string | 32 characters | empty | MetaDefender Cloud API key used with scan_service: custom. |
| core_url | string | URL | empty | MetaDefender Core address used with scan_service: core. |
| core_apikey | string |  | empty | MetaDefender Core API key. |
| core_rule | string |  | empty | MetaDefender Core rule to scan with. Empty uses Core's default rule. |
| selected_workflow | string |  | empty | MetaDefender Cloud workflow to scan with. Empty uses the default workflow. |
| private_processing | boolean |  | false | Keep scan results private on MetaDefender Cloud (paid plans). Not available with MetaDefender Core. |
| block_on_scan_failure | boolean |  | false | true: a download whose scan fails is blocked. false: it is delivered and marked "not scanned" in Scan History. |
| large_file_action | string | disk, skip | disk | Downloads above the in-memory size: disk saves the file, then scans it from disk; skip delivers it without a scan. |
| file_size_limit | integer (MB) |  | none | Skip scanning regular-link files larger than this. |
| storage_file_size | integer (MB) |  | none | Store downloads up to this size in memory for scanning. Can only lower the platform limit. |
| password_prompt_timeout | integer (seconds) | at least 30 | 3600 | How long a password-protected download waits for its password. After it, or after 3 wrong passwords, the file is deleted. |
| domain_allowlist | array of strings | domains | [] | Downloads from these domains are not scanned. |
| safe_url | boolean |  | false | Warn before opening a website flagged as harmful. |
| show_notifications | boolean |  | true | Browser notification when a scan completes or a download is blocked. |
| show_status_page | boolean |  | false | Open a tab with progress and the result while scanning. |
| usage_tracking | boolean |  | false | Send the user id to MetaDefender Cloud with uploads and count scans and verdicts per browser profile on the device. |
| user_id | string |  | empty | Your own id for the user, recorded instead of the browser profile's account id when usage_tracking is on. |
| compliance_enforcement | boolean |  | false | true: downloads are held until the user turns on both "Allow in Incognito" and "Allow access to file URLs"; the user sees a checklist and the held downloads resume once both are on. |

Policies written for earlier versions of the extension keep working: remove_unscanned_downloads is read as block_on_scan_failure and share_results as the opposite of private_processing. When both the old and new key are set, the new key wins. Other earlier keys are ignored.

Example settings, with every key. Use it as the starting point for every channel: change the values you want and remove the keys you want users to control themselves.

{
"scan_downloads": true,
"scan_service": "cloud",
"custom_apikey": "",
"core_url": "",
"core_apikey": "",
"core_rule": "",
"selected_workflow": "",
"private_processing": false,
"block_on_scan_failure": true,
"large_file_action": "disk",
"file_size_limit": 2000,
"storage_file_size": 500,
"password_prompt_timeout": 3600,
"domain_allowlist": ["opswat.com", "metadefender.com"],
"safe_url": true,
"show_notifications": true,
"show_status_page": false,
"usage_tracking": false,
"user_id": "",
"compliance_enforcement": true
}
## [Incognito](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#incognito)

While "Allow in Incognito" is off, downloads in Incognito windows are invisible to the extension and are never scanned. Unless users must turn that toggle on (compliance_enforcement), disable Incognito with the browser policy IncognitoModeAvailability = 1 (Edge: InPrivateModeAvailability = 1). Each channel below shows where to set it.

## [Group Policy](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#group-policy)

Installs the extension in Chrome and Edge on domain-joined Windows devices and pushes its settings.

### [Prerequisites](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#prerequisites)

- A domain controller and a Group Policy Object (GPO) linked to the organizational unit (OU) holding the target computers.
- Rights to edit that GPO and to write to the domain's Central Store (\\<domain>\SYSVOL\<domain>\Policies\PolicyDefinitions). If the Central Store folder does not exist, create it and copy C:\Windows\PolicyDefinitions into it first.
- Google's Chrome policy templates: download "Chrome Enterprise policy templates" from Google, windows\admx\chrome.admx, google.admx and their en-US\*.adml.
- Microsoft's Edge policy templates: download "Microsoft Edge policy files" from Microsoft, windows\admx\msedge.admx and en-US\msedge.adml.
- The extension's ID, see Extension ID.

### [1. Prepare the OPSWAT template](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#1-prepare-the-opswat-template)

1. Save the two files below as opswat_file_security.admx and en-US\opswat_file_security.adml.
2. Open opswat_file_security.admx in a text editor and replace both EXTENSION_ID with your extension's ID. Save.

**opswat_file_security.admx**

<?xml version="1.0" encoding="utf-8"?>
<policyDefinitions revision="1.0" schemaVersion="1.0">
<policyNamespaces>
<target prefix="opswatfilesecurity" namespace="OPSWAT.Policies.FileSecurity" />
</policyNamespaces>
<resources minRequiredRevision="1.0" />
<categories>
<category name="OPSWATFileSecurity" displayName="$(string.OPSWATFileSecurity)" />
</categories>
<policies>
<policy name="ChromeSettings" class="Machine" displayName="$(string.ChromeSettings)" explainText="$(string.Settings_Explain)" presentation="$(presentation.Settings)" key="Software\Policies\Google\Chrome\3rdparty\extensions\EXTENSION_ID\policy">
<parentCategory ref="OPSWATFileSecurity" />
<elements>
<text id="settings" valueName="settings" maxLength="1000000" required="true" />
</elements>
</policy>
<policy name="EdgeSettings" class="Machine" displayName="$(string.EdgeSettings)" explainText="$(string.Settings_Explain)" presentation="$(presentation.Settings)" key="Software\Policies\Microsoft\Edge\3rdparty\extensions\EXTENSION_ID\policy">
<parentCategory ref="OPSWATFileSecurity" />
<elements>
<text id="settings" valueName="settings" maxLength="1000000" required="true" />
</elements>
</policy>
</policies>
</policyDefinitions>

**en-US\opswat_file_security.adml**

<?xml version="1.0" encoding="utf-8"?>
<policyDefinitionResources revision="1.0" schemaVersion="1.0">
<displayName>OPSWAT File Security for Browser</displayName>
<description>Managed settings for the OPSWAT File Security for Browser extension in Google Chrome and Microsoft Edge.</description>
<resources>
<stringTable>
<string id="OPSWATFileSecurity">OPSWAT File Security for Browser</string>
<string id="ChromeSettings">Extension settings (Google Chrome)</string>
<string id="EdgeSettings">Extension settings (Microsoft Edge)</string>
<string id="Settings_Explain">Pushes the extension's settings as one JSON object, for example the contents of policy.json. Every key you set is locked in the extension's Settings page and shown as "Managed by policy". Keys you leave out stay under the user's control.
The keys, their types and allowed values are listed in the key reference of the deployment README.
Install the extension separately with the browser's ExtensionInstallForcelist policy. This policy only configures it.</string>
</stringTable>
<presentationTable>
<presentation id="Settings">
<textBox refId="settings">
<label>Settings (JSON):</label>
</textBox>
</presentation>
</presentationTable>
</resources>
</policyDefinitionResources>
### [2. Add the templates to the Central Store](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#2-add-the-templates-to-the-central-store)

1. Copy chrome.admx, google.admx, msedge.admx and opswat_file_security.admx to \\<domain>\SYSVOL\<domain>\Policies\PolicyDefinitions.
2. Copy chrome.adml, google.adml, msedge.adml and opswat_file_security.adml to \\<domain>\SYSVOL\<domain>\Policies\PolicyDefinitions\en-US.
3. Close and reopen the Group Policy Management Editor so it loads them.

### [3. Force-install the extension](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#3-force-install-the-extension)

In the Group Policy Management Editor, edit your GPO:

1. **Chrome**: Computer Configuration → Policies → Administrative Templates → Google → Google Chrome → Extensions → **Configure the list of force-installed apps and extensions**.

   1. Select **Enabled**, click **Show...**.
   2. Add the value EXTENSION_ID;https://clients2.google.com/service/update2/crx, with your extension's ID. Click **OK**, **OK**.
2. **Edge**: Computer Configuration → Policies → Administrative Templates → Microsoft Edge → Extensions → **Control which extensions are installed silently**.

   1. Select **Enabled**, click **Show...**.
   2. Add the same value as for Chrome. Click **OK**, **OK**.

### [4. Push the settings](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#4-push-the-settings)

1. Take the example settings from Settings keys, change the values you want, and remove the keys you want users to control themselves.
2. **Chrome**: Computer Configuration → Policies → Administrative Templates → OPSWAT File Security for Browser → **Extension settings (Google Chrome)**.

   1. Select **Enabled**.
   2. Paste your JSON into **Settings (JSON)**. Line breaks are fine. Click **OK**.
3. **Edge**: same folder → **Extension settings (Microsoft Edge)**, same steps.

### [5. Disable Incognito (recommended)](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#5-disable-incognito-recommended)

See Incognito for why.

1. **Chrome**: Computer Configuration → Policies → Administrative Templates → Google → Google Chrome → **Incognito mode availability** → **Enabled** → **Incognito mode disabled**. Click **OK**.
2. **Edge**: Computer Configuration → Policies → Administrative Templates → Microsoft Edge → **Configure InPrivate mode availability** → **Enabled** → **InPrivate mode disabled**. Click **OK**.

### [6. Apply and verify](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#6-apply-and-verify)

1. On a target computer, run gpupdate /force in a command prompt.
2. Restart Chrome and Edge.
3. Follow Verify.

### [Remove](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#remove)

1. Set the policies from steps 3 and 4 to **Not Configured** (or **Disabled**).
2. Run gpupdate /force on the computers and restart the browsers. The settings unlock and, once the extension is no longer force-installed, users can remove it.

## [Microsoft Intune](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#microsoft-intune)

Installs the extension in Chrome and Edge on Intune-managed Windows devices and pushes its settings.

### [Prerequisites](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#prerequisites)

- Intune administrator rights in the Microsoft Intune admin center (intune.microsoft.com).
- A device group holding the target Windows devices.
- The extension's ID, see Extension ID.

### [1. Force-install the extension and disable Incognito](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#1-force-install-the-extension-and-disable-incognito)

1. Intune admin center → **Devices** → **Configuration** → **Create** → **New Policy**.
2. Platform **Windows 10 and later**, profile type **Settings catalog**. Click **Create**.
3. Name it OPSWAT File Security - install. Click **Next**.
4. Click **Add settings**, then:

   1. Search Configure the list of force-installed apps and extensions, open **Google Google Chrome Extensions**, tick it.
   2. Search Control which extensions are installed silently, open **Microsoft Edge Extensions**, tick it.
   3. Recommended, see Incognito: search Incognito mode availability (**Google Google Chrome**) and Configure InPrivate mode availability (**Microsoft Edge**), tick both.
5. Close the picker. For each force-install setting, switch it to **Enabled** and add the value EXTENSION_ID;https://clients2.google.com/service/update2/crx, with your extension's ID.
6. Set **Incognito mode availability** to **Incognito mode disabled** and **Configure InPrivate mode availability** to **InPrivate mode disabled**.
7. Click **Next**, assign the device group, **Next**, **Create**.

### [2. Push the settings](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#2-push-the-settings)

1. Take opswat_file_security.admx from Group Policy step 1, replace both EXTENSION_ID with your extension's ID, and copy the whole file.
2. Take the example settings from Settings keys, change the values you want, and remove the keys you want users to control themselves.
3. Intune admin center → **Devices** → **Configuration** → **Create** → **New Policy**.
4. Platform **Windows 10 and later**, profile type **Templates** → **Custom**. Click **Create**.
5. Name it OPSWAT File Security - settings. Click **Next**.
6. Add one OMA-URI row per entry of the table below, copying Name, OMA-URI and Data type as given. The ADMX row must come first.
7. Click **Next**, assign the same device group, **Next**, **Create**.

| Name | OMA-URI | Data type | Value |
| --- | --- | --- | --- |
| OPSWAT File Security ADMX | ./Device/Vendor/MSFT/Policy/ConfigOperations/ADMXInstall/OPSWATFileSecurity/Policy/OPSWATFileSecurityAdmx | String | The ADMX contents copied in step 1 |
| OPSWAT File Security settings (Chrome) | ./Device/Vendor/MSFT/Policy/Config/OPSWATFileSecurity~Policy~OPSWATFileSecurity/ChromeSettings | String | The settings value below |
| OPSWAT File Security settings (Edge) | ./Device/Vendor/MSFT/Policy/Config/OPSWATFileSecurity~Policy~OPSWATFileSecurity/EdgeSettings | String | The settings value below |

Settings value for the Chrome and Edge rows, built from the example settings. If you changed the settings, rebuild it as <enabled/><data id="settings" value="JSON"/> with your JSON on one line and every " in it written as &quot;.

<enabled/><data id="settings" value="{&quot;scan_downloads&quot;:true,&quot;scan_service&quot;:&quot;cloud&quot;,&quot;custom_apikey&quot;:&quot;&quot;,&quot;core_url&quot;:&quot;&quot;,&quot;core_apikey&quot;:&quot;&quot;,&quot;core_rule&quot;:&quot;&quot;,&quot;selected_workflow&quot;:&quot;&quot;,&quot;private_processing&quot;:false,&quot;block_on_scan_failure&quot;:true,&quot;large_file_action&quot;:&quot;disk&quot;,&quot;file_size_limit&quot;:2000,&quot;storage_file_size&quot;:500,&quot;password_prompt_timeout&quot;:3600,&quot;domain_allowlist&quot;:[&quot;opswat.com&quot;,&quot;metadefender.com&quot;],&quot;safe_url&quot;:true,&quot;show_notifications&quot;:true,&quot;show_status_page&quot;:false,&quot;usage_tracking&quot;:false,&quot;user_id&quot;:&quot;&quot;,&quot;compliance_enforcement&quot;:true}"/>
### [3. Apply and verify](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#3-apply-and-verify)

1. On a target device: **Settings** → **Accounts** → **Access work or school** → your account → **Info** → **Sync**.
2. In the Intune admin center, both profiles show **Succeeded** for the device.
3. Restart Chrome and Edge.
4. Follow Verify.

If the custom profile reports an error for the Edge row, Windows refused the registry path for an imported template. Write the value with a PowerShell script instead (**Devices** → **Scripts and remediations** → **Platform scripts** → **Add**, run as system), with your ID and one-line JSON:

$key = 'HKLM:\SOFTWARE\Policies\Microsoft\Edge\3rdparty\extensions\EXTENSION_ID\policy'
New-Item -Path $key -Force | Out-Null
Set-ItemProperty -Path $key -Name 'settings' -Value 'SETTINGS'
### [Remove](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#remove)

1. Delete both profiles, or remove the device group from their assignments.
2. Sync the devices and restart the browsers.

## [Google Admin console](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#google-admin-console)

Installs the extension in managed Chrome browsers (Chrome Browser Cloud Management or signed-in managed users) and pushes its settings. Edge is not managed from the Google Admin console; use Group Policy or Microsoft Intune for Edge.

### [Prerequisites](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#prerequisites)

- Google Admin console (admin.google.com) rights for **Chrome management**.
- The target browsers enrolled in Chrome Browser Cloud Management, or users signed in to Chrome with a managed account.
- The organizational unit (OU) holding those browsers or users.

No EXTENSION_ID to replace here: the extension is picked from the Chrome Web Store in the console.

### [1. Force-install the extension](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#1-force-install-the-extension)

1. Google Admin console → **Devices** → **Chrome** → **Apps & extensions** → **Users & browsers**.
2. Select the target OU on the left.
3. Click the yellow **+** at the bottom right → **Add from Chrome Web Store**.
4. Search OPSWAT File Security for Browser, open it, click **Select**.
5. In the extension's row, set **Installation policy** to **Force install**. Click **Save**.

### [2. Push the settings](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#2-push-the-settings)

1. Take the policy below. If you changed the example settings, replace the Value string with your JSON on one line, every " in it written as \".
2. In **Apps & extensions** → **Users & browsers**, click the extension's row to open its settings panel on the right.
3. Under **Policy for extensions**, paste the policy. Click **Save**.

{
"settings": {
"Value": "{\"scan_downloads\":true,\"scan_service\":\"cloud\",\"custom_apikey\":\"\",\"core_url\":\"\",\"core_apikey\":\"\",\"core_rule\":\"\",\"selected_workflow\":\"\",\"private_processing\":false,\"block_on_scan_failure\":true,\"large_file_action\":\"disk\",\"file_size_limit\":2000,\"storage_file_size\":500,\"password_prompt_timeout\":3600,\"domain_allowlist\":[\"opswat.com\",\"metadefender.com\"],\"safe_url\":true,\"show_notifications\":true,\"show_status_page\":false,\"usage_tracking\":false,\"user_id\":\"\",\"compliance_enforcement\":true}"
}
}
### [3. Disable Incognito (recommended)](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#3-disable-incognito-recommended)

See Incognito for why.

1. Google Admin console → **Devices** → **Chrome** → **Settings** → **Users & browsers**, same OU.
2. Search Incognito mode, set it to **Disallow incognito mode**. Click **Save**.

### [4. Apply and verify](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#4-apply-and-verify)

1. On a target browser, open chrome://policy and click **Reload policies** (changes can take up to an hour to reach a browser otherwise).
2. Follow Verify.

### [Remove](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#remove)

1. In **Apps & extensions** → **Users & browsers**, select the extension's row and click the trash icon, or set **Installation policy** to **Allow install**. Click **Save**.
2. Reload policies on the browsers. The settings unlock with it.

## [macOS](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#macos)

Chrome reads extension settings from the preference domain com.google.Chrome.extensions.EXTENSION_ID, Edge from com.microsoft.Edge.extensions.EXTENSION_ID, each holding a settings string. Push them with a configuration profile from your MDM (com.apple.ManagedClient.preferences payload), with ExtensionInstallForcelist in the com.google.Chrome / com.microsoft.Edge domain.

## [Linux](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#linux)

Save as /etc/opt/chrome/policies/managed/opswat-file-security.json (root-owned, readable by all), replacing EXTENSION_ID and SETTINGS with your ID and your settings as a one-line JSON string:

{
"ExtensionInstallForcelist": ["EXTENSION_ID;https://clients2.google.com/service/update2/crx"],
"IncognitoModeAvailability": 1,
"3rdparty": {
"extensions": {
"EXTENSION_ID": {
"settings": "SETTINGS"
}
}
}
}

Restart Chrome, then verify.

## [Verify](/docs/mdcloud/integrations/how-to-use-opswat-file-security-for-chromeih6#verify)

On a managed device, for every channel:

1. Open chrome://policy (Edge: edge://policy) and click **Reload policies**.
2. ExtensionInstallForcelist shows your value with status **OK**.
3. Under the extension's ID, settings shows your JSON with status **OK**.
4. IncognitoModeAvailability (Edge: InPrivateModeAvailability) shows 1, if you set it.
5. Open the extension's Settings page: every key you pushed shows "Managed by your organization" and cannot be changed.
