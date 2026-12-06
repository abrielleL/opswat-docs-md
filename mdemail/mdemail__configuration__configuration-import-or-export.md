<!-- source: https://www.opswat.com/docs/mdemail/configuration/configuration-import-or-export -->

# Configuration import or export

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

To export the current configuration of Email Gateway Security click **Settings > General / Configuration / Export configuration**.

To import a previously exported configuration back click **Settings > General / Configuration / Import configuration**.

## [Command line tool](/docs/mdemail/configuration/configuration-import-or-export#command-line-tool)

Known issue since version 6.4.1

The `configutil.exe` tool cannot export or import the configuration. Every sign-in of the tool fails with the `{"err":"Failed to login"}` error, also with a valid user name and password.

This is planned to be fixed in an upcoming release. Until then, use **Export configuration** and **Import configuration** in the management console, as described above.

Email Gateway Security provides a command line tool as well to do the configuration export and import. The tool is called configutil.exe and is located in the mailagenthost sub folder.

Usage: configutil.exe [OPTIONS] Options:
-l, --url=VALUE REST Url (Default: http://localhost:8058)
-u, --user=VALUE User name (Required)
-p, --password=VALUE Password (Required)
-i, --import Import configuration
-e, --export Export configuration
-f, --file=VALUE File name (Required)
-h, -?, --help Show this help
