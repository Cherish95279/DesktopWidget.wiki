## Troubleshooting

This page provides solutions to common problems that may occur when using DesktopWidget.

### DesktopWidget does not start

Try the following:

1. Restart DesktopWidget.
2. Restart Windows.
3. Make sure you are using a supported version of Windows.
4. If the problem continues, reinstall the latest version.

If you installed DesktopWidget from the Microsoft Store, make sure the Store installation has completed successfully.

### The widget does not display correctly

If the widget appears incorrectly, try:

1. Restarting DesktopWidget.
2. Checking the display scaling settings in Windows.
3. Checking the selected theme.
4. Switching to the default theme.
5. Checking the widget layout settings.

If the problem only occurs with a custom theme, verify that the theme files and image dimensions follow the Theme Development Guide.

### A custom theme cannot be imported

Check the following:

* The file is a valid ZIP archive.
* `bg.png` and `face.png` are present.
* File names are spelled correctly.
* PNG files use the required format.
* The directory structure is supported.

For detailed theme requirements, see **Theme Development**.

### Weather information is unavailable

If weather information cannot be loaded:

1. Check your internet connection.
2. Check the selected weather provider.
3. Check the API key if the selected provider requires one.
4. Check the configured city or location.
5. Try another supported weather provider.

Open-Meteo can be used without an API key.

### System monitoring information is incorrect

If CPU, GPU, memory, or network information appears incorrect:

1. Restart DesktopWidget.
2. Make sure Windows is functioning normally.
3. Check whether the problem affects only one monitoring item.
4. Update Windows and relevant hardware drivers if necessary.

Different hardware and Windows configurations may affect the information reported by monitoring components.

### DesktopWidget does not start automatically with Windows

Check the **Windows startup** setting in DesktopWidget.

If startup is enabled but the application still does not start automatically:

1. Restart Windows.
2. Check Windows startup settings.
3. Disable and re-enable DesktopWidget startup.
4. Reinstall the application if necessary.

### Automatic updates do not work

If DesktopWidget does not detect an update:

1. Check your internet connection.
2. Restart DesktopWidget.
3. Check whether a newer version has actually been released.
4. Try checking for updates again later.

Updates may take some time to become available through distribution platforms.

### Pro features are not available after purchase

If you have purchased Pro features but they are not available:

1. Make sure you are using the same account associated with the purchase.
2. Restart DesktopWidget.
3. Check your Microsoft Store account and purchase status.
4. Make sure you are using the latest version.

If the problem persists, contact the project maintainer and provide the relevant purchase information without sharing passwords or other sensitive information.

### Where should I report a problem?

If none of the solutions above resolve the problem, create an Issue in the DesktopWidget GitHub repository.

Please include:

* DesktopWidget version
* Windows version
* Problem description
* Steps to reproduce
* Screenshots or error messages when available

Do not include passwords, API keys, personal files, or other sensitive information.

### Before reporting a problem

Before opening an Issue, make sure you are using the latest available version and check the FAQ and relevant Wiki pages.

Providing clear reproduction steps makes it easier to identify and resolve the problem.
