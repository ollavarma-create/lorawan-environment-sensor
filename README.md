[![CI](https://github.com/ollavarma-create/lorawan-environment-sensor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ollavarma-create/lorawan-environment-sensor/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

# LoRaWAN Environment Sensor

ESP32, RFM95W (SX1276) and BME280 environmental monitoring using LoRaWAN EU868 and ChirpStack. This repository contains the migrated PlatformIO firmware, with temperature, humidity, pressure and battery telemetry. The existing four-byte payload is unchanged.

## Setup

Install PlatformIO, copy `src/secrets.example.h` to `src/secrets.local.h` and configure credentials locally, build with `pio run`, and register the node in ChirpStack. Use [the decoder](Chirpstack/chirpstack_decoder.js) and [OTA guide](OTA-UPDATE-ESP32_RFM95W_BME280.md).

## Field experience and enclosure

- [LoRaWAN ULP sensor – half-year experience](https://ollavarma-create.github.io/blog/en/posts/lorawan-ulp-sensor-half-year/)
- [Stevenson shield – ESP32 LoRaWAN](https://ollavarma-create.github.io/blog/en/posts/stevenson-shield-esp32-lorawan/)

## Status

Migrated baseline; build and hardware validation pending in this repository. Future work: finer temperature resolution, sensor fault handling and battery calibration.

MIT license.

## Hardware design

- [Original ULP schematic](hardware/Schematics.png)
- [Editable KiCad schematic](hardware/KiCad/ESP32S_RFM95W_BME280_ULP.kicad_sch) and [project](hardware/KiCad/ESP32S_RFM95W_BME280_ULP.kicad_pro)

These are migrated historical design files, not a newly validated PCB or a guarantee of compatibility with every firmware revision. The empty PCB and local KiCad preferences are intentionally omitted.

## Development and CI

Copy `src/secrets.example.h` to `src/secrets.local.h` and edit the local file before flashing. This file is ignored by Git. CI builds with placeholder defaults; never flash those defaults to a deployed node. For Wi-Fi OTA, set a strong OTA password.

Run `pio run` for the firmware and `node test/decoder.test.cjs` for payload regression tests. GitHub Actions runs both on pull requests and pushes to main. Tests preserve the existing payload contract; hardware validation remains separate.
