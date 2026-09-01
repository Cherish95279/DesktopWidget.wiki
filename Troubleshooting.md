## Troubleshooting

This page provides solutions to common problems that may occur while using DesktopWidget.

### DesktopWidget Does Not Start

If DesktopWidget does not start:

1. Make sure you are using a supported version of Windows.
2. Try starting the application again.
3. Check whether another DesktopWidget process is already running.
4. Restart Windows and try again.
5. If the problem continues, check for error messages and report the problem through GitHub Issues.

### Weather Information Is Not Displayed

If weather information is missing or cannot be updated:

1. Check your network connection.
2. Open **Settings → Weather Settings**.
3. Check the selected weather service.
4. Verify the API Key if the selected service requires one.
5. Check the selected weather location.
6. Check the weather refresh interval.
7. Try another supported weather service.

For more information, see **Weather Services**.

### API Key Problems

If a weather service reports an API Key error:

* Make sure the key is entered correctly.
* Check whether the key is still valid.
* Check whether the selected service requires additional configuration.
* Verify that the configured host or API URL is correct when applicable.

Do not post API Keys in public Issues or Discussions.

### Theme Cannot Be Loaded

If a theme does not load correctly:

1. Make sure the theme package is valid.
2. Try importing the theme again.
3. Check whether the theme was created according to the current theme specification.
4. Try switching to a built-in theme.

For custom theme development, see **Theme Development**.

### Theme Cannot Be Deleted

Built-in themes cannot be deleted.

Only themes imported by the user can be removed.

### Display Information Is Missing

If a configured information item does not appear:

1. Open **Settings → Display Items**.
2. Check whether the item has been assigned to the desired slot.
3. Check whether the corresponding system or network information is available.
4. Restart DesktopWidget if the displayed information does not update normally.

### Taskbar Information Is Not Displayed

If taskbar information is unavailable:

1. Open **Settings → Display Items**.
2. Check the taskbar information setting.
3. Make sure the selected item is not set to **Do not display**.
4. Restart DesktopWidget and check again.

### Windows Startup Does Not Work

If DesktopWidget does not start with Windows:

1. Open **Settings → General Settings**.
2. Check **Start with Windows**.
3. Open Windows startup settings and make sure DesktopWidget is allowed to start.
4. Restart Windows and test again.

Windows may disable startup applications independently of DesktopWidget.

### Update Check Fails

If DesktopWidget cannot check for updates:

1. Check your network connection.
2. Open **Settings → Check for Updates**.
3. Check the selected update channel.
4. Try another available update channel when supported.
5. Make sure your installed version is not outdated.

Microsoft Store installations use the Microsoft Store update channel.

### Pro Features Are Not Available

If Pro features are unavailable after purchase:

1. Make sure the purchase was completed successfully.
2. Make sure you are using the account associated with the purchase.
3. Restart DesktopWidget.
4. Check the purchase status through the corresponding distribution platform.
5. Make sure DesktopWidget is up to date.

For Microsoft Store purchases, verify the purchase and account status in Microsoft Store.

### DesktopWidget Behaves Abnormally

If the application behaves unexpectedly:

1. Restart DesktopWidget.
2. Restart Windows if necessary.
3. Check whether the problem can be reproduced consistently.
4. Check whether the problem is related to a specific setting, theme, or external service.
5. Update DesktopWidget to the latest version.

### Reporting a Problem

If none of the solutions above resolve the problem, report it through GitHub Issues.

When reporting a problem, provide:

* DesktopWidget version
* Windows version
* Description of the problem
* Steps to reproduce the problem
* Relevant error messages
* Screenshots when useful

Do not include passwords, API Keys, payment information, or other sensitive data.

Before creating a new Issue, search existing Issues to avoid duplicate reports.
