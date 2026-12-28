# ESPHome Pulsed Soil Moisture Sensor

ESPHome configuration for reading a resistive **HL-69 / HL-01** soil moisture probe with a **Waveshare ESP32-C3-Zero** and Home Assistant. To slow down probe corrosion and soil polarization, the HL-01 board is powered from `GPIO4` only during each reading.

## Features

- **Pulsed power (`GPIO4`)** — Powers the HL-01 module only during a reading cycle.
- **Dual readings** — Calibrated percentage on `GPIO0` (`AO`, averaged over 5 samples) plus a latched digital threshold sensor on `GPIO1` (`DO`).
- **Status LED (`GPIO10`)** — Dim green idle glow on the built-in WS2812 LED, flashing blue during a measurement.
- **On-demand & scheduled triggers** — Runs every 15 minutes or via the `Measure` button in Home Assistant, with a 10 s cooldown to prevent rapid-click polarization drift.

## Hardware

- Waveshare ESP32-C3-Zero
- HL-69 soil probe + HL-01 comparator board
- Female-to-female DuPont jumper wires
- Heat-shrink tubing (for strain relief and splash protection above the soil line)

## Wiring

| HL-01 Pin | Wire Color | ESP32-C3-Zero Pin | Purpose |
| :--- | :--- | :--- | :--- |
| `VCC` | Red | `GPIO4` | Switched 3.3 V power during readings |
| `GND` | Brown | `GND` | Ground |
| `AO` | White | `GPIO0` | Analog moisture voltage (ADC1) |
| `DO` | Black | `GPIO1` | Digital threshold output |

![Full bench wiring on soldering mat](images/bench-wiring.jpg)

![Waveshare ESP32-C3-Zero underside pinout and wire colors](images/esp32-c3-zero-pinout.jpg)

## Assembly and Pot Placement

Shrink a sleeve over the upper solder pads and cable joint of the **HL-69** probe while leaving the metal prongs bare, and keep the heat-shrink section above the soil line. Mount the **HL-01** comparator board and **Waveshare ESP32-C3-Zero** outside the pot so watering splashes never reach the electronics.

![Heat-shrink tubing shrunk over the HL-69 probe joint](images/probe-heat-shrink.jpg)

![Probe inserted in the olive tree pot with the HL-01 board suspended above the rim](images/installed-in-pot.jpg)

## Installation and Calibration

1. Copy `soil-moisture-sensor.yaml` into ESPHome Device Builder and provide `wifi_ssid`, `wifi_password`, and `soil_moisture_sensor__encryption_key` in `secrets.yaml`.
2. Flash over USB-C the first time (hold `BOOT` while plugging in, release after 1 s, then press `RESET`). Subsequent updates run over Wi-Fi (OTA).
3. Temporarily switch the analog sensor to `device_class: voltage` and `unit_of_measurement: "V"` with `filters:` commented out, record dry-air and water voltages, and update `calibrate_linear` (example values: `2.88 -> 0.0` and `1.63 -> 100.0`).
4. To tune the blue potentiometer on the HL-01, temporarily move `VCC` from `GPIO4` to `3V3`, place the probe in soil at your target dryness, turn until the `OUT` LED flips, then move `VCC` back to `GPIO4`.

## Home Assistant Automation

The [winter watering example](automations/winter-watering.yaml) sends a notification when moisture drops below 12% and stays there for two hours. It is intended for an olive tree in cool winter dormancy (about 10 °C) and limits reminders to at most one every three days; it does not water the plant.

To use it, create an automation in Home Assistant and paste the example into its YAML editor. Replace both occurrences of `sensor.olive_moisture` with your moisture sensor entity ID and `notify.mobile_app_your_phone` with your notification action. Adjust the threshold, duration, reminder interval, and message for your plant and calibrated sensor.

The automation triggers when moisture crosses below the threshold and remains there for two hours. If the three-day limit blocks that trigger, it will not retry until moisture rises to or above the threshold and drops below it again.

## Measurement Notes

Resistive DC probes polarize nearby ions when pulsed repeatedly. Triggering `Measure` several times in a row temporarily pushes the percentage upward; rely on the 15-minute scheduled readings for steady trends.
