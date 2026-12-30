# Hourly weather forecast APIs: coverage, fields and terms

Checked with live calls and the providers' terms pages on 2026-12-29. Fields below are the ones a calendar or imaging planner needs: temperature, dew point, wind, rain chance, cloud cover, conditions.

## weather.gov (`api.weather.gov`)

- US only. `GET /points/{lat},{lon}` returned 404 for a point in Rome.
- Requires a `User-Agent` header. The string can be anything; the docs advise making it unique to the application and adding contact information. The docs say an API key will replace this in the future.
- The grid-data URL from `/points` (`forecastGridData`) returns per-property `values` with `validTime` ISO ranges (`.../PT1H`, `PT2H`, `PT3H`, `PT14H`), so a client expands them to hourly. In one New York response, temperature had 95 values and dew point 54 (3-hour blocks).
- The `weather` property is a list of coverage, weather and intensity objects and can be empty.
- Data is public domain; do not claim it as your own or imply NWS endorsement. Source: <https://www.weather.gov/disclaimer>, <https://www.weather.gov/documentation/services-web-api>

## Open-Meteo (`api.open-meteo.com/v1/forecast`)

- Global, no key. Hourly variables confirmed in one call: `temperature_2m`, `apparent_temperature`, `dew_point_2m`, `wind_speed_10m` (km/h), `precipitation_probability`, `cloud_cover`, `cloud_cover_low`, `cloud_cover_mid`, `cloud_cover_high`, `relative_humidity_2m`, `visibility` (m), `weather_code` (WMO code, needs mapping to conditions).
- Free tier is non-commercial only: under 10,000 calls/day, 5,000/hour, 600/minute. Data is CC BY 4.0, so credit it. Sources: <https://open-meteo.com/en/terms>, <https://open-meteo.com/en/pricing>

## MET Norway (`api.met.no/weatherapi/locationforecast/2.0/complete`)

- Requires a `User-Agent` with contact information, CC BY 4.0 attribution, under 20 requests per second, and local caching. Source: <https://api.met.no/doc/TermsOfService>
- Instant details observed: `air_temperature`, `apparent_air_temperature`, `dew_point_temperature`, `wind_speed` (m/s), `cloud_area_fraction` plus `_high`, `_medium`, `_low`, `fog_area_fraction`, `relative_humidity`.
- No precipitation probability appeared in the `next_1_hours` or `next_6_hours` details of the `complete` product; only `precipitation_amount`.

## 7Timer astro product (`www.7timer.info/bin/astro.php`)

- Global, no key. Query `lon`, `lat`, `ac=0`, `unit=metric`, `output=json`. Returns 3-hourly `dataseries` with `cloudcover`, `seeing`, `transparency`, `lifted_index`, `rh2m`, `wind10m`, `temp2m`, `prec_type`. Seeing and transparency are coarse integer scales.
- Free to use and redistribute except for commercial purposes, at your own risk; the author asks program developers to notify them. Source: <https://www.7timer.info/doc.php?lang=en>

## Astrospheric

- Has a Data API (`GetForecastData_V1`: 81-hour forecast from latitude and longitude, updated every 6 hours, inside the RDPS model bounds). It requires an Astrospheric Professional account and a private key; commercial or public use goes through the vendor. Calling undocumented endpoints is against its terms.
