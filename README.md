[![Coverage Status](https://coveralls.io/repos/github/jimmycleuren/loxone-weather-service/badge.svg?branch=master)](https://coveralls.io/github/jimmycleuren/loxone-weather-service?branch=master)

# Loxone weather service

This is a small app to emulate the loxone weather service using Weatherbit or OpenWeatherMap as a data source.

## What you need
- Some place to run the application (on a server running php, or as a docker container)
- A Weatherbit or OpenWeatherMap api key
- Override the 'weather.loxone.com' dns record and point it to this application (I've done this on my pihole).

## Usage
### Docker-compose
- Copy the 2 files from examples/compose
- Adjust <weatherbit-key> in the docker-compose.yml file with your own key
- docker compose up -d

### Building from source
- `docker compose up -d --build` in the repository root builds the image (including `vendor/`) and starts it; nothing has to be installed on the host.
- For development, add the overlay that mounts your working copy: `docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d`. This hides the `vendor/` of the image, so run `composer install` on the host first. Without it you get `Failed opening required '.../vendor/autoload_runtime.php'`.

### Configuration
All settings are environment variables.

| Variable | Default | |
|---|---|---|
| `WEATHERBIT_KEY` | empty | Weatherbit api key |
| `OPENWEATHERMAP_KEY` | empty | OpenWeatherMap api key |
| `WEATHER_PROVIDER` | `auto` | `auto` (Weatherbit if its key is set, else OpenWeatherMap), `weatherbit` or `openweathermap` |
| `REDIS_URL` | empty | Optional, e.g. `redis://redis:6379`. Empty: locations and forecasts are stored as files in `var/data` (mount a volume there) |

Upgrading from a release that required Redis: keep `REDIS_URL` set and the stored locations are kept.

## Limitations
- Works with the Miniserver Gen 1 (it does not support HTTPS, so it always talks plain HTTP to this service). The Miniserver Gen 2 validates the TLS certificate of the weather service, so emulating `weather.loxone.com` over HTTPS with your own certificate does not work there (reported in [#369](https://github.com/jimmycleuren/loxone-weather-service/issues/369): `SSL Init Error` on firmware 15.6.5.6, and on 17.1.6.30 the HTTPS connection never reaches the emulator; a Let's Encrypt certificate can't help since it can't be issued for a loxone.com name). This service only speaks plain HTTP on port 6066 and has no TLS support. No workaround is known; for a Gen 2 a custom weather service via a Virtual HTTP Input is the fallback reported to work.
- Your miniserver will also check if you have a valid weather subscription (through service monitoring) and show you a warning that you do not have an active weather service. In the future, this will be handled by the application as well, so the warning disappears.

## Credits
Parts of this code are based on
- https://github.com/mjesun/loxberry-simple-weather-service
- https://github.com/sarnau/Inside-The-Loxone-Miniserver