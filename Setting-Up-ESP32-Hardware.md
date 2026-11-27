
- [ESP32-C6 SuperMini Board Instructions](#esp32-c6-supermini)
- [ESP32-C3 SuperMini Board Instructions](#esp32-c3-supermini)

## Hardware Requirements

- **ESP32-C6 SuperMini** OR **ESP32-C3 SuperMini** development board
- **SSD1306 OLED Display** (128x64, I2C)
- **8 Push Buttons** for input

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

## Board Configuration

The project supports both ESP32-C6 and ESP32-C3 boards. Board selection is done through Cargo features on the `catode32-firmware` crate. Exactly one of `c6` or `c3` must be active. C6 is the default.

### ESP32-C6 Supermini

The ESP32-C6 has the maximum support for the project. The ESP32-C6 Supermini dev boards come with an RGB LED that the project can utilize. The ESP32-C6 is also able to fully support Bluetooth, Zigbee, and Thread protocols.

The C6 is set as the default in `.cargo/config.toml`.

#### ESP32-C6 Flashing
```bash
cargo run
```

#### ESP32-C6 Wiring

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

#### ESP32-C3 Flashing
```bash
cargo run --no-default-features --features c3 --target riscv32imc-unknown-none-elf
```

The two chips use different RISC-V variants, so the `--target` flag matters. C6 is `riscv32imac-unknown-none-elf` (with the A extension) and C3 is `riscv32imc-unknown-none-elf` (no A extension). , so you only need to pass `--target` when building for C3.

#### ESP32-C3 Wiring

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


