<!-- source: https://www.opswat.com/docs/mddrive/configuration/preferences-----archive-and-filetype-handling -->

# Preferences → FileType Analysis and Archive Handling

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

From v4.4.11, **FileType Analysis** has its own setting, separate from **Archive Handling**. These settings control file type detection, archive extraction and scan time.

- **Enable FileType Analysis**: identify each file's real type from its content. Can be on by itself.

Archive Handling requires FileType Analysis.

- Archive handling off: FileType Analysis is unlocked and keeps its value.
- FileType Analysis on, archive handling off: types are identified, archives are not extracted.
- In a custom scan, FileType Analysis shows as a pre-selected technology.

  FileType Analysis pre-selected in a custom scan

- **Enable archive handling**: extract archives and scan every file inside. FileType Analysis is then selected and locked.
- **Max recursion level**: the scan fails if an archive is nested deeper.
- **Max number of files extracted**: the scan fails if an archive holds more files.
- **Max total size of extracted files (in megabytes)**: the scan fails above this size.
- **Enable scan of original unextracted archive**: scan the archive itself before extracting.
- **Timeout for archive analysis (in minutes)**: max time per archive.
- **Archive passwords**: up to 50 passwords, shown as **N of 50 passwords**. **Manage** adds, edits or deletes them; the eye button shows one. See [Archive Passwords](/docs/mddrive/configuration/preferences-----archive-and-filetype-handling#archive-passwords).

FileType Analysis and Archive Handling settings

Info

- Full, Custom and Smart Scan follow these settings. An option off here can't be turned on in a scan.
- After upgrading, FileType Analysis takes the current archive handling value.
## [Archive Passwords](/docs/mddrive/configuration/preferences-----archive-and-filetype-handling#archive-passwords)

Each scan tries the listed passwords on encrypted 7z, ZIP, RAR, PDF, Word, Excel and PowerPoint files. When one works, the content is scanned and the file is no longer reported as password-protected.

- Up to 64 characters per password.
- An emoji counts as two characters.

Archive passwords: add, show or delete passwords (up to 50)

**Reset to Default** empties the password list.

Central Management

While the Drive is enrolled, the list is managed in Central Management: device **Settings** > **Archive password** > **Manage**.

It can't be changed on the Drive.
