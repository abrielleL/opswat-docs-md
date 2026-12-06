<!-- source: https://www.opswat.com/docs/mdmft/v3.11.6/configuration/external-user-settings -->

# External User Settings

View as Markdown Summarize this page Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

### Show My Files for External Users

Controls whether External Users can access the **My Files** page. When enabled, External Users can see and browse their own files. When disabled, the My Files page is hidden and inaccessible for all External Users.

### Allow External Users to Share Files

Controls whether External Users can share files with others. When enabled, External Users can share files as usual. When disabled, sharing is unavailable for External Users, but they can still access files that have been shared with them.

> **Note:** This option is only available when file sharing is globally enabled. If file sharing is turned off system-wide, this control is disabled. It can be enabled under **Settings / File Setting**

### Disable External User Creation

Disables external user creation for all users, including administrators. The "Users" → "External Users" page will disappear from the left menu for all users.

This is useful when temporary accounts and file sharing with external users are not desired.

The options below will be inactive when this option is active.

### Disable External User Creation by Users

Prevents users from creating external user accounts while still allowing administrators to do so. Users will not see the "Users" → "External Users" page on the left menu.

This is useful when temporary accounts and file sharing with external people is not desired.

### Enforce Random Password for External Users

When enabled, the system automatically generates a secure password for new external user accounts. The password is sent directly to the external user via email — account creators cannot set or view it.

If disabled (default), the account creator sets the password manually during account creation.

### Disable External User Expiration

Controls whether external user accounts have an expiration date. When enabled, the creation dialog will no longer require an expiration date, and editing the expiration date for existing external users will be disabled.

### Disable Editing External User Expiration Date by Users

Controls the expiration time of external user accounts created by your users. For example, this configuration ensures that your users cannot create external user accounts valid for more than a day and cannot edit the expiration date for existing external user accounts.

### Default External User Expiration Period

Sets the default period after which a external user account is permanently removed from the system.

Warning

Existing guests will not be able to log in after this option is enabled.

### Limit Login Attempts for External Users

Enables the user lockout feature for external users. Locks out external users if they fail to authenticate within the maximum amount of login attempts. The lockout duration is set by the "Lock account for (minutes)" configuration field.

| Setting | Description |
| --- | --- |
| Login attempts allowed before the account is locked | Number of failed login attempts allowed before the account is locked |
| Lock account for (minutes) | Duration for which the account is locked if the number of failed login attempts exceeds the predefined limit |
| Reset failed login attempts counter after (minutes) | Resets the failed login attempts counter after the specified duration; 0 - Counter is never reset; X - Counter resets after X minutes |

### Enable Restriction of Maximum External User Accounts

Restrict the maximum number of external user accounts per user. Administrators can set this limit using the "Maximum Number of External User Accounts Allowed" input.
