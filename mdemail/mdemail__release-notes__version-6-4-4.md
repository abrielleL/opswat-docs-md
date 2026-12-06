<!-- source: https://www.opswat.com/docs/mdemail/release-notes/version-6-4-4 -->

# Release 6.4.4

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

| Release | 6.4.4 |
| --- | --- |
| Release date | 30th November, 2026 |
| Scope | This maintenance release adds support for PostgreSQL 18. It also updates several third-party components, extends address rewrite, and brings small usability improvements. |

SMTP rewrite is deprecated

SMTP (Simple Mail Transfer Protocol) rewrite, the *SMTP sender or recipient rewriting* option of security rules, is deprecated since release 6.4.3. It is still available in this release, and it is planned to remove it in an upcoming release. Until then, it applies only when no address rewrite entry is selected for the email.

**Customers who use SMTP rewrite should move their settings to address rewrite entries before they upgrade to that release.** The installer of that release will not upgrade a system where a security rule still uses SMTP rewrite. For details see [Migrate from SMTP rewrite to address rewrite](/docs/mdemail/configuration/migrate-from-smtp-rewrite-to-address-rewrite).

## [New & Improved](/docs/mdemail/release-notes/version-6-4-4#new--improved)

### [PostgreSQL 18 for the Embedded Database](/docs/mdemail/release-notes/version-6-4-4#postgresql-18-for-the-embedded-database)

MetaDefender® Email Gateway Security now creates the embedded database of new installations on PostgreSQL 18, and it also supports PostgreSQL 18 as an external database. Upgraded systems keep their PostgreSQL 14 database and continue to operate. On these systems, administrators should convert the embedded database to PostgreSQL 18 in a maintenance window. The signed `Upgrade-EmbeddedDatabase.ps1` script does the conversion.

Supported PostgreSQL versions

- Email Gateway Security 6.4.4 supports the PostgreSQL major version 18, minor release 18.4 or later. On systems that were upgraded from an earlier release, it still works with the major version 14 until the database is upgraded. But PostgreSQL 14 is not supported, because it has no vendor support any more
- With PostgreSQL 18, Email Gateway Security uses a database version that the PostgreSQL project supports until November 2030, almost four years from this release
- The installer does not convert the database. If the database is older than PostgreSQL 18, the installer shows a notification and continues
- The management console shows the *Database upgrade required* notification until the database runs on PostgreSQL 18. The **About product** dialog shows the PostgreSQL minor release, for example 18.7, in the *PostgreSQL Version* row
- A later release of Email Gateway Security will not operate on PostgreSQL 14
Upgrade the database after the product upgrade

- Embedded database: run `tools\Upgrade-EmbeddedDatabase.ps1` from the installation folder. Email Gateway Security does not process emails during the conversion. Make a backup or a system snapshot first
- External database: the database administrator should upgrade the PostgreSQL server

For details see [Upgrade the embedded database to PostgreSQL 18](/docs/mdemail/installation/upgrade-the-embedded-database-to-postgresql-18), [Upgrade an external database to PostgreSQL 18](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18) and [Prerequisites](/docs/mdemail/installation/prerequisites).

### [Rewrite Scope for Address Rewrite Entries](/docs/mdemail/release-notes/version-6-4-4#rewrite-scope-for-address-rewrite-entries)

Address rewrite entries have a new *Rewrite scope* section. Administrators can select that the mapping rules are also applied to the Message-ID, In-Reply-To and References email headers, to the addresses in calendar invitations, and to the recipient addresses in delivery and read notifications.

How the rewrite scope works

- All new scope items are off by default, also after the upgrade. The envelope and the address headers are always rewritten, as before
- When the Message-ID header is rewritten, the MIME (Multipurpose Internet Mail Extensions) boundaries that repeat it are also rebuilt
- The scope items do not apply to emails that are delivered with the Microsoft 365 integration, and they do not apply in the Exchange integration mode
- The new *Address rewrite matcher timeout* setting under **Settings > General > Email** limits the time of one regular expression match. The default is 250 milliseconds

For details see [Address rewrite](/docs/mdemail/configuration/address-rewrite#rewrite-scope) and [Settings](/docs/mdemail/configuration/settings#email).

### [Connection Test for the Anti-Spam Engine](/docs/mdemail/release-notes/version-6-4-4#connection-test-for-the-anti-spam-engine)

Administrators can now test if the anti-spam engine is reachable with the new *Test connection* button under **Settings > General > Anti-Spam**. The test uses the current network and proxy settings, and it shows the reason when the connection fails.

For details see [Settings](/docs/mdemail/configuration/settings#anti-spam).

### [Filter by SMTP Server IP Address](/docs/mdemail/release-notes/version-6-4-4#filter-by-smtp-server-ip-address)

The filter panels of Email History, Quarantine and Refused Emails have a new *SMTP server IP address* field. It shows only the emails that Email Gateway Security received from a specific SMTP server.

For details see [Email History](/docs/mdemail/operating/email-history#filtering), [Quarantine](/docs/mdemail/operating/quarantine) and [Refused Emails](/docs/mdemail/operating/refused-emails).

### [Instance Name in Detailed List View](/docs/mdemail/release-notes/version-6-4-4#instance-name-in-detailed-list-view)

In the *Detailed view* of the Email History and Quarantine lists, each entry now shows the name of the Email Gateway Security instance that processed the email last. This helps in a scalable deployment, where any instance can receive an email, and any instance can process it or try again after a failure.

For details see [Email History](/docs/mdemail/operating/email-history#list-verbosity) and [Scalable deployment operation](/docs/mdemail/operating/scalable-deployment-operation).

## [Changed](/docs/mdemail/release-notes/version-6-4-4#changed)

### [Version 5 Upgrades Go Through 6.4.3](/docs/mdemail/release-notes/version-6-4-4#version-5-upgrades-go-through-643)

The installer no longer contains the version 5 migration tool, and it refuses to upgrade a version 5 system. To upgrade from version 5, first upgrade to release 6.4.3, run the migration tool there, and then upgrade to this release.

For details see [Migration](/docs/mdemail/installation/migration).

## [Fixed](/docs/mdemail/release-notes/version-6-4-4#fixed)

### [Scan Results of Previous Email Shown](/docs/mdemail/release-notes/version-6-4-4#scan-results-of-previous-email-shown)

In Email History, the details of an email without attachments could show the scan results of the email that was selected before it. The details now show only the scan results of the selected email.

### [Test Connection to TLS Database Servers](/docs/mdemail/release-notes/version-6-4-4#test-connection-to-tls-database-servers)

During an installation with an external database, *Test Connection* failed when the PostgreSQL server offered TLS (Transport Layer Security). The installer now contains updated PostgreSQL client tools, and the connection test works.

For details see [Installation](/docs/mdemail/installation/installation).

### [Database Creation with Uppercase User Names](/docs/mdemail/release-notes/version-6-4-4#database-creation-with-uppercase-user-names)

In all earlier version 6 releases, the installer could not create the database when the user name of the database user contained uppercase letters. This error is now fixed, and the installer creates the database whatever the letter case of the user name is.

Upgrade from version 5

An upgrade from version 5 goes through release 6.4.3, and that release still has this error. Use a database user name without uppercase letters there.

For details see [Version 6.1.0](/docs/mdemail/release-notes/version-6-1-0#errata) and [Migration](/docs/mdemail/installation/migration#preparation-for-the-migration).

## [Updated](/docs/mdemail/release-notes/version-6-4-4#updated)

### [PostgreSQL Updated to 18.7 and 14.25](/docs/mdemail/release-notes/version-6-4-4#postgresql-updated-to-187-and-1425)

New installations get the embedded PostgreSQL 18.7. Upgraded systems run their PostgreSQL 14 database with the minor release 14.25 until the conversion, and the PostgreSQL client tools are from the minor release 18.7.

### [OpenSSL Updated to Release 3.5.9](/docs/mdemail/release-notes/version-6-4-4#openssl-updated-to-release-359)

All components of Email Gateway Security now use OpenSSL 3.5.9.

### [Nginx Updated to Release 1.31.9](/docs/mdemail/release-notes/version-6-4-4#nginx-updated-to-release-1319)

The web server of the management console now uses Nginx 1.31.9.

### [.NET Runtime Updated to 10.0.15](/docs/mdemail/release-notes/version-6-4-4#net-runtime-updated-to-10015)

The installer now installs the ASP.NET Core Hosting Bundle 10.0.15, and the Microsoft 365 module contains the same .NET runtime release.

For details see [Prerequisites](/docs/mdemail/installation/prerequisites#software).

### [libcurl Updated to Release 8.23.0](/docs/mdemail/release-notes/version-6-4-4#libcurl-updated-to-release-8230)

Email Gateway Security now uses libcurl 8.23.0.

## [Errata](/docs/mdemail/release-notes/version-6-4-4#errata)

### [Login Failure of the configutil Tool](/docs/mdemail/release-notes/version-6-4-4#login-failure-of-the-configutil-tool)

The `configutil.exe` command line tool cannot export or import the configuration. Every sign-in of the tool fails with the `{"err":"Failed to login"}` error, also with a valid user name and password.

This error is present in releases 6.4.1 to 6.4.4. The export and the import in the management console are not affected. This is planned to be fixed in an upcoming release. Until then, export and import the configuration under **Settings > General / Configuration** in the management console.

For details see [Configuration import or export](/docs/mdemail/configuration/configuration-import-or-export).

### [Force Scan on Mismatch Always Rescans](/docs/mdemail/release-notes/version-6-4-4#force-scan-on-mismatch-always-rescans)

With MetaDefender Core™, the *Force scan on mismatch* option of hash lookup finds a file name mismatch for every file. As a result, Email Gateway Security scans every email part again, and hash lookup does not save processing time when this option is enabled.

The option is disabled by default, and MetaDefender Cloud™ is not affected. This is planned to be fixed in an upcoming release. Until then, disable *Force scan on mismatch* if you want to use cached scan results.

For details see [Policy](/docs/mdemail/configuration/policy#scan).
