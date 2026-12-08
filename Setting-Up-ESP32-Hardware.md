- [Software Setup](#software-requirements)
- [ESP32-C6 Setup](#esp32-c6-supermini)
- [ESP32-C3 Setup](#esp32-c3-supermini)
- [ESP32-H2 Setup](#esp32-h2-supermini)
- [Customizing Pin Layouts](#custom-pin-layouts)
- [Adding Battery Monitoring (Optional)](#adding-battery-monitoring)

## Software Requirements

- Rust toolchain (install via [rustup](https://rustup.rs))
- `espflash` (`cargo install espflash`)

### Installation

The firmware is a single Rust binary. Everything (game logic, sprites, translation strings) is compiled into one image and flashed to the device.

#### Set Up Build Tools (one-time)

Install Rust via [rustup](https://rustup.rs) if you don't already have it. The `rust-toolchain.toml` in this repo pins the toolchain and installs the RISC-V targets automatically the first time you build.

Install `espflash`, which builds, flashes, and monitors the device:
```bash
cargo install espflash
```

The `espflash` runner is already wired up in `.cargo/config.toml`, so `cargo run` on the firmware crate will flash and start a serial monitor.

`espflash` auto-detects the serial port. If you have more than one device connected, pass `--port` after a `--` separator:
```bash
cargo run --release -- --port /dev/tty.usbmodem1234
```

`cargo run` will build, flash, and drop you into the serial monitor. Press `Ctrl+C` to exit the monitor without resetting the device.


## Hardware Requirements

- **ESP32-C6 SuperMini** OR **ESP32-C3 SuperMini** development board
- **SSD1306 OLED Display** (128x64, I2C)
- **8 Push Buttons** for input

## Board Configuration

The project supports both ESP32-C6 and ESP32-C3 boards. Board selection is done through Cargo features on the `catode32-firmware` crate. Exactly one of `c6` or `c3` must be active. C6 is the default.

### ESP32-C6 Supermini

The ESP32-C6 has the maximum support for the project. The ESP32-C6 Supermini dev boards come with an RGB LED that the project can utilize. The ESP32-C6 is also able to fully support Bluetooth, Zigbee, and Thread protocols.

The C6 is set as the default in `.cargo/config.toml`.

#### ESP32-C6 Flashing
```bash
cargo run --release
```

#### ESP32-C6 Suggested Wiring

**Display (I2C):**
|Display Pin | ESP32-C6 Pin |
|--------|----------|
|VCC | 3V3 |
|GND | GND |
|SDA | GPIO4 |
|SCL | GPIO7 |

**Buttons:**
Each button connects between GPIO pin and GND (internal pull-ups enabled).
| Button | GPIO Pin |
|--------|----------|
| UP     | GPIO14   |
| DOWN   | GPIO18   |
| LEFT   | GPIO20   |
| RIGHT  | GPIO19   |
| A      | GPIO1    |
| B      | GPIO0    |
| MENU1  | GPIO3    |
| MENU2  | GPIO2    |

### ESP32 C3 Supermini

The ESP32-C3 SuperMini doesn't have an RGBLED by default on the dev board so RGB features aren't supported. Everything else works.

#### ESP32-C3 Flashing
```bash
cargo run --release --no-default-features --features c3 --target riscv32imc-unknown-none-elf
```

The two chips use different RISC-V variants, so the `--target` flag matters. C6 is `riscv32imac-unknown-none-elf` (with the A extension) and C3 is `riscv32imc-unknown-none-elf` (no A extension). , so you only need to pass `--target` when building for C3.

#### ESP32-C3 Suggested Wiring

**Display (I2C):**
|Display Pin | ESP32-C3 Pin |
|--------|----------|
|VCC | 3V3 |
|GND | GND |
|SDA | GPIO20 |
|SCL | GPIO21 |

**Buttons:**
Each button connects between GPIO pin and GND (internal pull-ups enabled).
| Button | GPIO Pin |
|--------|----------|
| UP     | GPIO0    |
| DOWN   | GPIO1    |
| LEFT   | GPIO3    |
| RIGHT  | GPIO4    |
| A      | GPIO5    |
| B      | GPIO6    |
| MENU1   | GPIO07  |
| MENU2   | GPIO10  |

> **Note:** The ESP32-C3 configuration avoids strapping pins (GPIO2, GPIO8, GPIO9) to prevent boot issues.

### ESP32-H2 Supermini

The H2 has Bluetooth but no Wi-Fi, so playdates and the Wi-Fi scanner aren't available on it. Everything else works.

#### ESP32-H2 Flashing

```
cargo run --release --no-default-features --features h2 --target riscv32imac-unknown-none-elf
```

#### ESP32-H2 Suggested Wiring

| Display pin | ESP32-H2 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | GPIO4 |
| SCL | GPIO5 |

| Button | ESP32-H2 |
|---|---|
| UP | GPIO10 |
| DOWN | GPIO11 |
| LEFT | GPIO12 |
| RIGHT | GPIO14 |
| A | GPIO0 |
| B | GPIO1 |
| MENU1 | GPIO3 |
| MENU2 | GPIO2 |

Only the D-pad can wake the H2 from deep sleep. GPIO13 is left free because
some boards have an LED on it.

## Custom Pin Layouts

The wiring tables above are the defaults. If you wired your Catode32 differently, or your board's pins differ, you can tell the firmware which
pins you used. No code changes needed.

### Pin Setting Values

| Setting | What it sets |
|---|---|
| `CATODE32_PIN_SDA`, `CATODE32_PIN_SCL` | Display pins |
| `CATODE32_PIN_UP`, `_DOWN`, `_LEFT`, `_RIGHT` | D-pad buttons |
| `CATODE32_PIN_A`, `_B`, `_MENU1`, `_MENU2` | Other buttons |
| `CATODE32_PIN_LED` | Status LED |
| `CATODE32_LED_KIND` | `ws2812` (RGB), `pwm-low` (single colour, lit when the pin is low), `pwm-high`, or `none` |
| `CATODE32_PIN_BATTERY` | Battery monitoring pin, or `none` (the default). See [Battery Monitoring](#battery-monitoring-optional) |
| `CATODE32_I2C_KHZ` | Display speed in kHz, default 400 |

Pins are GPIO numbers: `13` or `GPIO13` both work. You only need to list the pins that differ from the defaults.

### Saving Your Custom Layout
Put your settings in a file, for example `board.toml` in the catode32 folder:

```toml
[env]
CATODE32_PIN_UP = "13"
CATODE32_PIN_BATTERY = "6"
```

and add `--config board.toml` when you build:

```
cargo run --config board.toml
```

Keep one file per device if you have several.

To try a single change without a file, set it in front of the command instead:
`CATODE32_PIN_UP=13 cargo run`.

### Sanity Checking
The build stops with an error if a pin doesn't exist on your chip, is used twice, or is connected to the chip's flash memory or USB port.
It warns you, without stopping, if a button is on a strapping pin (holding it down while the chip resets can change how it boots) or if no button can wake the device from deep sleep.

The first lines of the serial log show the layout the firmware was built with:

```
[Boot] Board: ESP32-C6: SDA=4 SCL=7 UP=13 DOWN=18 ... (overridden: UP)
```

## Adding Battery Monitoring (optional)

If your device runs on a LiPo, it can read the battery voltage and show an estimated charge on the **Debug Power** screen.

### Wiring a Voltage Divider

Because LiPo batteries have a higher voltage than the ESP32's ADC pin can handle, a voltage divider is needed to drop it by half first.

Wire two 100kΩ resistors in series from the battery's + to ground, with the point between them going to an analog pin. The pin then sees half
the battery voltage.

```
B+ ──[100kΩ]──┬──[100kΩ]── GND
              │
           GPIO6 (C6)
```

Optionally add a 100nF capacitor from the pin to GND. It steadies the reading.
It's needed if you use larger resistors such as 1MΩ to save power.


The voltage is most accurate on battery power with the radio idle.

### Updating the Build to Read the Battery
With the voltage divider added, tell the firmware which pin to read:

```
CATODE32_PIN_BATTERY=6 cargo run --release
```

| Chip | Pins that can read the battery | Suggested |
|---|---|---|
| ESP32-C6 | GPIO0–6 | GPIO6 (free in the default wiring) |
| ESP32-C3 | GPIO0–4 | GPIO2 (free, but a strapping pin) |
| ESP32-H2 | GPIO1–5 | none free in the default wiring |

The build stops with an error if the pin can't read analog voltages or is
already used by the display or a button.

