# LoRaWAN Environment Sensor

ESP32, RFM95W (SX1276) and BME280 environmental monitoring using LoRaWAN EU868 and ChirpStack. This repository contains the migrated PlatformIO firmware, with temperature, humidity, pressure and battery telemetry. The existing four-byte payload is unchanged.

## Setup

Install PlatformIO, configure device-specific credentials in `src/settings.h` locally (never commit them), build with `pio run`, and register the node in ChirpStack. Use [the decoder](Chirpstack/chirpstack_decoder.js) and [OTA guide](OTA-UPDATE-ESP32_RFM95W_BME280.md).

## Field experience and enclosure

- [LoRaWAN ULP sensor – half-year experience](https://ollavarma-create.github.io/blog/en/posts/lorawan-ulp-sensor-half-year/)
- [Stevenson shield – ESP32 LoRaWAN](https://ollavarma-create.github.io/blog/en/posts/stevenson-shield-esp32-lorawan/)

## Status

Migrated baseline; build and hardware validation pending in this repository. Future work: finer temperature resolution, sensor fault handling and battery calibration.

MIT license.
