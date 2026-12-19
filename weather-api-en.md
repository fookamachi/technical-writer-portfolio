# Weather API (OpenWeatherMap) — Documentation

## Overview

The **OpenWeatherMap Weather API** provides access to current weather conditions and weather forecasts through HTTP requests.

The API can be integrated into web applications, mobile applications, and backend services.

This guide covers two endpoints:

- **Current Weather Data** — retrieves current weather conditions.
- **5 Day / 3 Hour Forecast** — retrieves a five-day weather forecast with data at three-hour intervals.

**Provider:** OpenWeatherMap  
**Protocol:** HTTPS  
**Default response format:** JSON  
**Authentication:** API key

> This documentation covers the standard OpenWeatherMap API 2.5 endpoints. Feature availability and usage limits depend on the user's subscription.

---

## Table of Contents

- [Quick Start](#quick-start)
- [Authentication](#authentication)
- [Base URL](#base-url)
- [Endpoints](#endpoints)
- [Request Parameters](#request-parameters)
- [Request Examples](#request-examples)
- [Response Format](#response-format)
- [Error Handling](#error-handling)
- [Rate Limits](#rate-limits)
- [Best Practices](#best-practices)
- [Additional Resources](#additional-resources)

---

## Quick Start

To retrieve current weather conditions, send a GET request to the `/weather` endpoint with geographic coordinates and an API key.

### Example request

```bash
curl "https://api.openweathermap.org/data/2.5/weather?lat=52.3676&lon=4.9041&appid=YOUR_API_KEY&units=metric"
```

The example uses the geographic coordinates of Amsterdam.

Replace `YOUR_API_KEY` with a valid API key.

### Example response

The following is a shortened example of a JSON response:

```json
{
  "coord": {
    "lon": 4.9041,
    "lat": 52.3676
  },
  "weather": [
    {
      "id": 500,
      "main": "Rain",
      "description": "light rain",
      "icon": "10d"
    }
  ],
  "main": {
    "temp": 18.5,
    "feels_like": 18.2,
    "humidity": 82
  },
  "wind": {
    "speed": 3.6
  },
  "sys": {
    "country": "NL",
    "sunrise": 1713500000,
    "sunset": 1713550000
  },
  "name": "Amsterdam",
  "cod": 200
}
```

The values are provided to illustrate the response structure. They do not represent current weather conditions.

---

## Authentication

An API key is required to access the OpenWeatherMap API.

An **API key** is a unique identifier associated with a user account. It is used to authenticate API requests and verify access permissions.

### How to obtain an API key

1. Create an account on the [OpenWeatherMap website](https://openweathermap.org/).
2. Open the API key management section.
3. Generate a new key or use an existing one.
4. Make sure the key is activated and your subscription provides access to the requested API.

### Passing the API key

For the standard endpoints covered in this guide, the API key must be passed using the `appid` request parameter:

```text
appid=YOUR_API_KEY
```

### API key security

- Do not publish a valid API key in a public repository.
- Do not embed the key directly in client-side JavaScript code in a public web application.
- For backend applications, store the key in environment variables or another secure storage solution.
- If a key becomes publicly accessible, replace it through your account settings.

---

## Base URL

The base URL for the endpoints covered in this guide is:

```text
https://api.openweathermap.org/data/2.5
```

A complete request URL consists of the base URL, an endpoint path, and the required query parameters.

---

## Endpoints

### 1. Current weather

```http
GET /weather
```

Returns current weather conditions for a specified location.

**Full endpoint URL:**

```text
https://api.openweathermap.org/data/2.5/weather
```

The recommended way to specify a location is to use geographic coordinates.

### 2. Five-day forecast

```http
GET /forecast
```

Returns a five-day weather forecast with data at three-hour intervals.

**Full endpoint URL:**

```text
https://api.openweathermap.org/data/2.5/forecast
```

The response contains a list of forecast entries for consecutive time intervals.

---

## Request Parameters

### Common parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `lat` | float | Yes | Geographic latitude |
| `lon` | float | Yes | Geographic longitude |
| `appid` | string | Yes | API key |
| `units` | string | No | Measurement system: `standard`, `metric`, or `imperial` |
| `lang` | string | No | Language of weather condition descriptions |

The `lat` and `lon` parameters must be provided together.

If `units` is omitted, the API uses the `standard` measurement system.

### Measurement systems

| Value | Temperature | Wind speed |
|---|---|---|
| `standard` | Kelvin | m/s |
| `metric` | Celsius | m/s |
| `imperial` | Fahrenheit | miles/hour |

### Additional forecast parameter

The `/forecast` endpoint also supports the following parameter:

| Parameter | Type | Required | Description |
|---|---|---|---|
| `cnt` | integer | No | Number of forecast time entries to return |

If `cnt` is omitted, the API returns the available five-day forecast with three-hour intervals.

### Location lookup

The built-in search by city name (`q`), ZIP code (`zip`), and city ID (`id`) is deprecated. OpenWeatherMap recommends using the separate **Geocoding API** to convert city names and postal codes into geographic coordinates.

After retrieving the coordinates, pass them to the weather API using the `lat` and `lon` parameters.

Documentation: [Geocoding API](https://openweathermap.org/api/geocoding-api).

---

## Request Examples

### Get current weather

```bash
curl "https://api.openweathermap.org/data/2.5/weather?lat=52.3676&lon=4.9041&appid=YOUR_API_KEY&units=metric"
```

### Get a five-day forecast

```bash
curl "https://api.openweathermap.org/data/2.5/forecast?lat=52.3676&lon=4.9041&appid=YOUR_API_KEY&units=metric"
```

### Get a forecast with a limited number of entries

```bash
curl "https://api.openweathermap.org/data/2.5/forecast?lat=52.3676&lon=4.9041&cnt=8&appid=YOUR_API_KEY&units=metric"
```

In this example, `cnt=8` limits the response to eight forecast time entries.

---

## Response Format

By default, the API returns data in JSON format.

### Main fields in the `/weather` response

| Field | Type | Description |
|---|---|---|
| `coord.lon` | number | Geographic longitude |
| `coord.lat` | number | Geographic latitude |
| `weather[].id` | integer | Weather condition ID |
| `weather[].main` | string | Main weather condition category |
| `weather[].description` | string | Text description of weather conditions |
| `main.temp` | number | Temperature |
| `main.feels_like` | number | Feels-like temperature |
| `main.humidity` | integer | Relative humidity, % |
| `wind.speed` | number | Wind speed |
| `sys.sunrise` | integer | Sunrise time as a UNIX timestamp |
| `sys.sunset` | integer | Sunset time as a UNIX timestamp |
| `name` | string | Location name |
| `cod` | integer | Response code |

Some fields may be omitted depending on data availability and weather conditions.

### Main fields in the `/forecast` response

| Field | Type | Description |
|---|---|---|
| `list` | array | List of forecast time entries |
| `list[].dt` | integer | Forecast time as a UNIX timestamp |
| `list[].main.temp` | number | Forecast temperature |
| `list[].main.humidity` | integer | Relative humidity, % |
| `list[].weather[].description` | string | Weather condition description |
| `list[].wind.speed` | number | Wind speed |
| `list[].dt_txt` | string | Forecast date and time in text format |
| `city.name` | string | Location name |

Each item in the `list` array represents a separate forecast time interval.

---

## Error Handling

When processing API responses, check the HTTP status code and consider the error message returned by the API.

### Common HTTP status codes

| Code | Meaning | Possible cause |
|---|---|---|
| `200` | OK | The request was processed successfully |
| `400` | Bad Request | Invalid request parameters |
| `401` | Unauthorized | Missing, invalid, or inactive API key; insufficient subscription access |
| `404` | Not Found | Invalid endpoint or requested location not found |
| `429` | Too Many Requests | An applicable API usage limit has been reached |
| `500` | Internal Server Error | Internal server error |
| `502` | Bad Gateway | An error occurred between servers |
| `503` | Service Unavailable | The service is temporarily unavailable |
| `504` | Gateway Timeout | The server did not respond within the expected time |

### Example error response

The following is a shortened example of a response returned when a requested city cannot be found:

```json
{
  "cod": "404",
  "message": "city not found"
}
```

The actual error message and response structure may vary depending on the error.

### Error handling recommendations

- Check the HTTP status code of every response.
- Do not treat a valid JSON response as a successful request without checking its status.
- Use the returned error message to diagnose the issue.
- Do not retry requests with invalid parameters or an incorrect API key without first addressing the cause.
- For temporary server errors, implement a limited number of retries with increasing delays.

---

## Rate Limits

Available request limits depend on the API product and active subscription.

For free access to the Current Weather API and 5 Day / 3 Hour Forecast, the OpenWeatherMap pricing page lists the following limits:

- Up to 60 API calls per minute.
- Up to 1,000,000 API calls per month.

Subscription terms and available limits may change. Before using the API in a production application, check the latest information on the official pricing page:

[OpenWeatherMap Pricing](https://openweathermap.org/price).

If an applicable limit is exceeded, the API may return the HTTP status `429 Too Many Requests`.

---

## Best Practices

### Caching

If an application frequently requests weather data for the same location, consider caching API responses.

Caching helps reduce repeated requests and lowers the load on the API.

When caching data, consider the applicable OpenWeatherMap licence and data usage terms, as well as the freshness of weather information.

### Handling temporary errors

For temporary server errors (`500`, `502`, `503`, `504`), retry logic can be implemented.

Recommended practices:

- Limit the number of retry attempts.
- Increase the delay between attempts.
- Respect the `Retry-After` header if it is present.
- Do not retry requests that require corrected parameters or authentication details.

### API key security

Store the API key in a secure storage solution or environment variable. Do not expose it in source code or public repositories.

### Working with coordinates

Use the `lat` and `lon` pair to specify a location unambiguously. If a user enters a city name or postal code, retrieve the corresponding coordinates through the Geocoding API first.

---

## Additional Resources

- [OpenWeatherMap — Official Website](https://openweathermap.org/)
- [Current Weather Data API](https://openweathermap.org/api/current)
- [5 Day / 3 Hour Forecast API](https://openweathermap.org/api/forecast5)
- [Geocoding API](https://openweathermap.org/api/geocoding-api)
- [API Guide](https://openweathermap.org/guide)
- [Pricing](https://openweathermap.org/price)
- [Frequently Asked Questions](https://openweathermap.org/faq)

---

## Conclusion

The OpenWeatherMap Weather API provides current weather data and forecasts that can be integrated into various applications and services.

Reliable API integration requires correctly specifying geographic coordinates, protecting the API key, accounting for subscription limits, and handling errors appropriately.

Using the official documentation during development and maintenance helps keep an integration accurate, reliable, and up to date.
