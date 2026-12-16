# LtAmp · [Open the Web Preset Exporter](https://antyss77.github.io/LtAmp/)

Reverse engineering and tools for the Fender Mustang LT series guitar
amplifiers.

## Web Preset Exporter

A browser-based tool to connect directly to your Mustang LT25 via USB
and export all 60 presets.

-   Direct USB connection using WebHID.
-   No additional software installation required.
-   Export presets with Fender display names and parameter values.
-   Works with compatible browsers such as Chrome and Brave.

**[Launch the Web Preset Exporter](https://antyss77.github.io/LtAmp/)**

## Example Preset Exports

The following examples use two factory presets included with the Fender
Mustang LT25: **FENDER CLEAN** and **DREAMY**.

They illustrate how presets are exported as plain text (`.txt`) files,
with readable Fender effect names and parameter values.

All other presets are exported using the same format.

### FENDER CLEAN

A simple clean preset featuring an amplifier, compressor and spring
reverb.

``` text
Preset: FENDER CLEAN

amp: TWIN CLEAN
  GAIN: 4.0
  VOLUME: 5.7
  TREBLE: 4.1
  MIDDLE: 5.5
  BASS: 6.0

stomp: COMPRESSOR
  TYPE: MID

reverb: SPRING 65
  LEVEL: 5.5
  DECAY: 4.5
  TONE: 10.0
```

### DREAMY

A more elaborate preset demonstrating all five processing sections.

``` text
Preset: DREAMY

amp: TWIN CLEAN
  GAIN: 4.0
  VOLUME: 4.9
  TREBLE: 7.5
  MIDDLE: 8.0
  BASS: 7.0

stomp: COMPRESSOR
  TYPE: HIGH

mod: VIBRATONE
  LEVEL: 9.8
  SPEED: 1.0
  DEPTH: 2.6
  FEEDBACK: 7.1
  PHASE: 5.7

delay: ECHO
  LEVEL: 5.2
  TIME: 253.9
  FEEDBACK: 2.9
  WOW: 5.5

reverb: PLATE
  LEVEL: 4.9
  DECAY: 5.5
  TONE: 8.5
```

## LtAmpDotNet

A cross-platform .NET library and CLI for communicating with Fender
Mustang LT amplifiers over USB HID.

Features include: - USB communication using Protocol Buffers. - Preset
retrieval and export. - Fender parameter display values. - Support for
preset management.

## Protocol Documentation

Communication with the amplifier uses USB HID and [Protocol
Buffers](https://github.com/protocolbuffers/protobuf).

See the [protocol documentation](Docs/Protocol.md) for technical
details.

## Project Status

This project is actively developed and explores tools for interacting
with Fender Mustang LT amplifiers.

Contributions, testing and feedback are welcome.