# Weather Services

DesktopWidget supports multiple weather service providers. You can choose the service that best fits your location and requirements.

## Supported Services

### Amap Weather

Amap Weather is primarily intended for locations in China.

**Required configuration:**

* Amap API Key
* City or location

### Open-Meteo

Open-Meteo provides global weather information and does not require an API key.

**Required configuration:**

* City or location

This is the simplest option for users who do not want to configure an API key.

### QWeather

QWeather provides global weather information.

**Required configuration:**

* QWeather Host
* API Key
* City or location

### WeatherAPI

WeatherAPI provides global weather information.

**Required configuration:**

* API Key
* City or location

### Custom Weather API

DesktopWidget also supports custom weather API configurations.

You can specify:

* API URL
* API Key
* City or location

Custom APIs should return weather information in a format supported by DesktopWidget.

## Selecting a Weather Service

Open **Settings → Weather Settings** and select the desired weather service.

After selecting a service, fill in the required configuration fields and select the weather location.

## Weather Location

Use the city search function to search for a location.

After selecting a location, DesktopWidget stores the selected location and uses it for subsequent weather requests.

## Refresh Interval

The weather refresh interval can be configured from:

* 1 minute
* up to 1440 minutes

A longer refresh interval reduces the number of requests sent to the weather service.

## API Key Security

API keys should be treated as sensitive information.

Do not publish your API key in:

* Screenshots
* GitHub Issues
* Discussions
* Theme packages
* Public configuration files

If an API key is accidentally exposed, revoke or regenerate it through the corresponding weather service.

## Troubleshooting Weather Problems

If weather information cannot be displayed:

1. Check the network connection.
2. Verify the selected weather service.
3. Check the API Key if required.
4. Check the weather location.
5. Check the API URL when using a custom service.
6. Try another weather service.

If the problem continues, see **Troubleshooting**.
