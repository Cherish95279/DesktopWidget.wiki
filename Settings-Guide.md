# Settings Guide

DesktopWidget provides a centralized settings window for configuring general behavior, displayed information, weather services, themes, updates, and other application features.

## Opening Settings

Open the DesktopWidget settings window from the application interface or system tray.

The settings window contains the following sections:

* General Settings
* Display Items
* Weather Settings
* Theme
* Check for Updates
* Donation
* About

## General Settings

The General Settings page controls basic application behavior and appearance.

### Start with Windows

Enable or disable automatic startup when Windows starts.

If Windows has disabled the startup entry, DesktopWidget can open the Windows startup settings so it can be enabled again.

### Font

Choose the font used by the desktop widget.

You can configure:

* Font family
* Font size
* Font color

Font sizes from 8 to 15 are available.

### Window Mode

DesktopWidget provides three window modes:

* Floating
* Bottom
* Always on Top

These modes control how the widget is positioned relative to other desktop windows.

### Language

DesktopWidget supports eight interface languages:

* 简体中文
* 繁體中文
* English
* Español
* 日本語
* Deutsch
* Français
* 한국어

### View Announcements

Use **View Announcements** to view available remote announcements.

### Restore Defaults

Restore the settings on the General Settings page to their default values.

## Display Items

The Display Items page controls the information shown in the widget.

DesktopWidget currently provides eight configurable information slots:

* Left 1
* Left 2
* Left 3
* Left 4
* Right 1
* Right 2
* Right 3
* Right 4

Available information includes:

* IP
* Weather
* Network Speed
* CPU
* GPU
* Resolution
* Memory
* Gregorian Date
* Lunar Date
* Solar Term
* Uptime
* Detected disk information
* Total disk usage
* Empty

Each information item can only be assigned once within the layout.

Changes to the slot layout take effect immediately and do not require saving or restarting the application.

### Taskbar Information

The Display Items page also provides a taskbar information option.

The available taskbar information includes:

* Network Speed
* Weather
* CPU
* GPU
* Memory
* Uptime
* Detected disk information
* Total disk usage
* Do not display

### Hover Switch

The hover switch controls whether the corresponding hover behavior is enabled.

The available options are:

* On
* Off

### Restore Defaults

Restore the display layout to its default configuration.

## Weather Settings

The Weather Settings page controls the weather service and displayed location.

### Weather Service

DesktopWidget supports the following weather services:

* Amap Weather
* Open-Meteo
* QWeather
* WeatherAPI
* Custom Weather API

Each service may require different configuration information.

### API Key

Enter the API key required by the selected weather service.

The API key field is hidden by default and can be temporarily revealed using the eye button.

### Service Requirements

**Amap Weather**

Requires an Amap API Key and currently supports locations in China.

**Open-Meteo**

Does not require an API key and supports global weather information.

**QWeather**

Requires the QWeather Host and API Key and supports global weather information.

**WeatherAPI**

Requires a WeatherAPI Key and supports global weather information.

**Custom Weather API**

Allows a custom API address and API key to be configured.

### Weather Refresh Interval

Configure how frequently weather information is refreshed.

The available range is:

* 1 minute to 1440 minutes

### Weather Location

Search for a city using the city search field and select the desired location.

## Theme

The Theme page controls the appearance of the desktop widget.

### Theme Selection

Select an available theme from the theme list.

DesktopWidget includes built-in themes and supports user-imported themes.

### Background Color

Choose a preset background color or select a custom color.

### Import Theme

Import a custom theme package.

For information about creating and packaging custom themes, see **Themes** and **Theme Development**.

### Delete Theme

User-imported themes can be deleted.

Built-in themes cannot be deleted.

### Opacity

Adjust the widget opacity.

The available range is:

* 20% to 100%

### Tint Intensity

Adjust the intensity of the theme tint.

### Restore Defaults

Restore the theme settings to their default values.

## Check for Updates

The update page allows you to select an update source and manually check for new versions.

### Update Channel

DesktopWidget provides three update channels:

* Gitee
* GitHub
* Microsoft Store

The Microsoft Store version uses the Microsoft Store update channel and does not allow the update channel to be changed.

### Check for Updates

Click **Check for Updates** to manually check whether a newer version is available.

When an update is available, DesktopWidget provides the corresponding update action for the selected channel.

For Microsoft Store installations, DesktopWidget opens the Microsoft Store to complete the update.

## Donation

The Donation page provides information about supporting DesktopWidget development.

Donation is optional and does not affect access to the application's basic features.

## About

The About page provides information about DesktopWidget, including application and project information.

## Settings Changes

Most settings are applied immediately after they are changed.

Depending on the setting, DesktopWidget may update the widget, reload the theme, or restart a related component automatically.

A restart is generally not required for normal settings changes.
