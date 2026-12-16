
# LtAmp · [Open the Web Preset Exporter](https://antyss77.github.io/LtAmp/)

Reverse engineering and tools for the Fender Mustang LT series guitar amplifiers.

## Web Preset Exporter

A browser-based tool to connect directly to your Mustang LT25 via USB and export all 60 presets.

- Direct USB connection using WebHID.
- No additional software installation required.
- Export presets with Fender display names and parameter values.
- Works with compatible browsers such as Chrome and Brave.

**[Launch the Web Preset Exporter](https://antyss77.github.io/LtAmp/)**

## LtAmpDotNet

A cross-platform .NET library and CLI for communicating with Fender Mustang LT amplifiers over USB HID.

Features include:
- USB communication using Protocol Buffers.
- Preset retrieval and export.
- Fender parameter display values.
- Support for preset management.

## Protocol Documentation

Communication with the amplifier uses USB HID and [Protocol Buffers](https://github.com/protocolbuffers/protobuf).

See the [protocol documentation](Docs/Protocol.md) for technical details.

## Project Status

This project is actively developed and explores tools for interacting with Fender Mustang LT amplifiers.

Contributions, testing and feedback are welcome.
