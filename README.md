# Custom Zephyr ADC Sensor Driver (`adcsensor-driver-zephyr`)

An out-of-tree **Zephyr RTOS** sensor driver and firmware application built for the **Raspberry Pi Pico (RP2040)**. It abstracts raw analog-to-digital conversions using custom Devicetree bindings (`min_volt` / `max_volt` scaling), manages power states, and streams multi-channel environmental telemetry over **UART** to an edge gateway.

---

## 🏗️ Overview & Architecture

Instead of reading raw ADC channels directly in application space, this project implements a proper Zephyr Sensor Subsystem driver (`SENSOR_API`) with custom Devicetree bindings. This allows analog sensors to be configured declaratively via `app.overlay` and polled uniformly via standard `sensor_sample_fetch()` and `sensor_channel_get()` APIs.

```text
[Analog Sensors: MQ135, Soil Moisture, Water Level, LDR]
                         │ (Analog Voltage)
                         ▼
         ┌───────────────────────────────┐
         │   RP2040 ADC Peripheral       │
         │   (Devicetree: app.overlay)   │
         └───────────────┬───────────────┘
                         │
                         ▼
         ┌───────────────────────────────┐
         │  Custom Zephyr Sensor Driver  │
         │  (drivers/sensor/adcs)        │
         │  • min_volt / max_volt scaling│
         └───────────────┬───────────────┘
                         │
                         ▼
         ┌───────────────────────────────┐
         │  Application & Power Mgmt     │
         │  (src/main.c)                 │
         └───────────────┬───────────────┘
                         │ UART (Telemetry Stream)
                         ▼
              [Raspberry Pi Gateway]
```

---

## ✨ Key Features

* **Out-of-Tree Zephyr Sensor Driver:** Implements Zephyr's `sensor_driver_api` under `drivers/sensor/adcs` with custom `Kconfig` symbols.
* **Declarative Devicetree Bindings:** Custom YAML bindings (`dts/bindings/sensor`) supporting configurable voltage bounds (`min_volt` and `max_volt`) per sensor node in `app.overlay`.
* **Multi-Sensor Support:** Configured for Soil Moisture, Water Level, Gas/Air Quality (MQ135), and Ambient Light (LDR) analog sensors.
* **Power Management Integration:** Includes Zephyr power management hooks to optimize idle power consumption between sampling cycles.
* **UART Telemetry Streaming:** Formats and transmits live sensor readings over UART to the host/gateway (Raspberry Pi).

---

## 📂 Repository Structure

```text
adcsensor-driver-zephyr/
├── drivers/
│   └── sensor/
│       └── adcs/             # Custom Zephyr ADC sensor driver implementation & CMakeLists
├── dts/
│   └── bindings/
│       └── sensor/           # Devicetree YAML bindings (min_volt, max_volt properties)
├── src/                      # Main application logic, UART telemetry & power management
├── app.overlay               # RP2040 ADC pinmux, channels & sensor node definitions
├── CMakeLists.txt            # Out-of-tree driver & Zephyr build configuration
├── Kconfig                   # Custom driver Kconfig menu options
├── prj.conf                  # Kernel configs (ADC, Sensor subsystem, UART, PM)
└── run.sh                    # Helper script to build and flash the RP2040 firmware
```

---

## 🛠️ Prerequisites

* **Zephyr SDK & West Workspace:** Configured and initialized (`ZEPHYR_BASE` exported).
* **Target Hardware:** Raspberry Pi Pico (`rpi_pico` / RP2040).
* **Build Tools:** `west`, `cmake`, `ninja`, and `picotool` or OpenOCD/SWD debugger (for flashing).

---

## 🚀 Build & Flash

```bash
west build -b rpi_pico -p always .
west flash
```

---

## 🔌 Hardware & Devicetree Configuration

1. **ADC Channels:** Analog sensors are mapped to RP2040 ADC pins (`GPIO26` / `ADC0`, `GPIO27` / `ADC1`, `GPIO28` / `ADC2`) inside `app.overlay`.
2. **Voltage Scaling:** Each sensor node in `app.overlay` defines `min_volt` and `max_volt` properties (validated by `dts/bindings/sensor`) to map raw millivolt readings into meaningful sensor percentages/values.
3. **UART Output:** Connect the RP2040 UART TX/RX pins (configured in `app.overlay`) to your Raspberry Pi RX/TX GPIO pins to receive the live telemetry stream.

---

## 👤 Author

**Sridharanitharan B**  
Firmware & IoT Engineer  
[Portfolio](https://sridharanitharan.zeal.ninja) • [GitHub](https://github.com/7h3-h4k3r)