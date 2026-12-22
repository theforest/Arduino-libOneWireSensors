# OneWireSensors

An Arduino library that reads temperature from one or more 1-Wire sensors on a
single bus, identifies each device automatically, and returns temperatures and
device IDs in one pass.

It wraps the popular
[OneWire](https://github.com/PaulStoffregen/OneWire) library (v2.x recommended)
and handles device discovery, type detection, conversion triggering, scratchpad
reads, and CRC validation for you.

## Features

- **Automatic device discovery**: scans the 1-Wire bus and identifies each
  sensor by family code (up to 128 devices).
- **One-call API**: `getOWTemps()` returns the number of valid sensors, their
  temperatures, and their IDs.
- **CRC-checked reads**: addresses and temperature data are verified with
  CRC-8 before use.
- **Integer or floating-point output**: pick integer degrees (default,
  smaller code) or floats via a compile-time flag.
- **Configurable footprint**: disable support for sensor families you don't
  use to save program space (up to ~800 bytes of savings).
- **9-bit resolution handling**: DS18B20/DS1822 sensors are automatically set
  to 9-bit resolution for faster polling.

## Supported sensors

| Family code | Sensors | Support flag | Status |
|-------------|---------|--------------|--------|
| `0x10` | DS18S20, DS1820, DS1920 | `SUPPORT_DS18X20` | Supported |
| `0x28` | DS18B20 | `SUPPORT_DS18X20` | Supported |
| `0x22` | DS1822 | `SUPPORT_DS18X20` | Supported |
| `0x21` | DS1921G/H/Z iButtons | `SUPPORT_IBUTTON` | DS1921G tested; others untested |
| `0x41` | DS1922L, DS1923, DS1922T, DS1922E iButtons | `SUPPORT_IBUTTON` | DS1922L/DS1923 tested; RTC must be enabled |

Unsupported devices are skipped automatically.

## Installation

1. Install the [OneWire](https://github.com/PaulStoffregen/OneWire) library
   (version 2.x is known to work best) via the Arduino Library Manager.
2. Install this library the same way, or drop the `OneWireSensors` folder into
   your Arduino `libraries` directory.

## API

### `int getOWTemps(OneWire ds, int *temps, uint16_t *ids, int maxdevs)`

Scans the bus and collects readings from supported sensors.

- **`ds`**: an already-constructed `OneWire` instance for the bus pin.
- **`temps`**: caller-allocated output array of at least `maxdevs` entries.
  With the default integer mode, values are in **whole degrees Celsius**,
  truncated toward zero (e.g. `23` for 23.9 °C). In float mode, values are
  fractional degrees Celsius.
- **`ids`**: caller-allocated output array of at least `maxdevs` entries.
  Each ID combines the device family code and its CRC byte (`(addr[0] << 8) | addr[7]`).
  This compact 2-byte ID is deliberate, to save RAM on memory-constrained
  boards; it is not guaranteed to be unique across different sensors.
- **`maxdevs`**: maximum number of devices to collect (also the capacity of
  both arrays).
- **Returns**: the number of valid sensors found (0 if none).

## Configuration

Edit `OneWireSensors.h` before compiling:

```cpp
#define USE_FLOAT 0        // 1 = float temperatures (+~814 bytes flash)
#define SUPPORT_DS18X20 1  // 0 = drop DS18B20/1822/S20/20/1920 support (−214 bytes)
#define SUPPORT_IBUTTON 0  // 1 = add DS1921G/DS1922L/DS1923 support (+578 bytes)
```

At least one of `SUPPORT_DS18X20` or `SUPPORT_IBUTTON` must be `1`.

## Hardware notes

- A **4.7 kΩ pull-up resistor** from the data line to 5 V is required on the
  1-Wire bus.
- Parasite-powered sensors need a solid ground connection; a "strong pull-up"
  (bus powered from the 5 V rail) is more reliable for many sensors.
- Conversion time per poll cycle is about **100 ms** per DS18B20/DS1822
  sensor at 9-bit resolution, **750 ms** per DS18S20/DS1820/DS1920 (fixed
  12-bit conversion), and 600 ms for DS1922L/DS1923 iButtons.

## Known limitations

- iButton CRC checks are placeholders (full-data CRC-16 not implemented).

## Wiring example

| DS18B20 pin | Connect to |
|-------------|------------|
| VCC (3) | 5V |
| GND (1) | GND |
| DQ (2) | Pin 5, with a 4.7 kΩ pull-up resistor to 5V |

## License

Copyright 2013 kamotswind

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.