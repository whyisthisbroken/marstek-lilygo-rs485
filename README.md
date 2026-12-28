# Marstek Venus E ESPHome Configuration

<img src="images/banner.png" alt="Marstek Venus E for ESPHome: the battery connects over RS485 to a LilyGO T-CAN485, which sends data to Home Assistant over Wi-Fi" width="100%">

[![ESPHome](https://img.shields.io/badge/ESPHome-2026.12%2B-blue.svg)](https://esphome.io/)
[![Hardware](https://img.shields.io/badge/Hardware-LilyGO%20T--CAN485-green.svg)](https://www.lilygo.cc/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

ESPHome configuration for monitoring and controlling a Marstek Venus E battery over Modbus RTU (RS485) with a LilyGO T-CAN485 board. It provides battery, inverter and energy sensors, charging controls, diagnostics, a local web interface and Home Assistant integration.

## Features

- Battery, AC, cell-voltage and temperature measurements
- Runtime estimate based on battery power, state of charge and configured cutoff values
- Daily, monthly and lifetime charge/discharge readings
- Work-mode selection, charge/discharge controls and power limits
- 24 warning binary sensors
- ESPHome web interface, encrypted API and OTA updates
- Status LED and device diagnostics

## Screenshots

The built-in ESPHome web interface, shown with demo data:

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/web-info.png" alt="Info: power, state of charge, energy counters, temperatures and cell voltages"></td>
    <td width="50%" valign="top"><img src="images/web-warnings.png" alt="Warnings: 24 battery, grid and communication warnings"></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/web-control.png" alt="Control: work mode, charge and discharge controls and power limits"></td>
    <td width="50%" valign="top"><img src="images/web-diagnostic.png" alt="Diagnostic: Wi-Fi, versions, battery connections and status LED"></td>
  </tr>
</table>

## Hardware

| Component  | Requirement                                    |
| ---------- | ---------------------------------------------- |
| Controller | LilyGO T-CAN485 (ESP32)                        |
| Battery    | Marstek Venus E                                |
| Connection | RS485 using the battery's Weipu SP17 connector |

The battery's included cable can be used, or a suitable two-wire RS485 cable can be connected to A+/B-. Check the connector pinout before making a cable.

The configuration requires an ESP32 of revision 3.1 or newer with 4 MB of Winbond flash. Other boards may fail to boot.

## Install

See [INSTALL ESPhome on LilyGo.md](INSTALL%20ESPhome%20on%20LilyGo.md) for USB driver, first-flash and troubleshooting instructions. The configuration targets ESPHome 2026.12 or newer.

Place `secrets.yaml` next to `Marstek Lilygo ESPHome Config.yaml`:

```yaml
wifi_ssid: "YourWiFiName"
wifi_password: "YourWiFiPassword"
api_encryption_key: "YourBase64Key"
```

Generate a 32-byte API key with:

```sh
python -c "import base64, secrets; print(base64.b64encode(secrets.token_bytes(32)).decode())"
```

The OTA platform reuses the API encryption key. No separate OTA password is configured. Keep `secrets.yaml` private and do not commit it.

Compile and flash over USB:

```sh
esphome run "Marstek Lilygo ESPHome Config.yaml"
```

After the first USB flash, use ESPHome Device Builder or run `esphome run` with `--device marstek.local` or the device's current IP address for OTA updates.

**Updating from older firmware:** This configuration enables `sram1_as_iram`, which requires a bootloader from ESP-IDF 5.1 or newer. OTA updates do not replace the bootloader, and a device with an older one will not start. If you are unsure which bootloader is installed, flash once over USB.

The configuration uses DHCP by default. Static addressing and `use_address` are optional; uncomment and set them in the YAML only if your network requires it.

The time zone is set to `Europe/Berlin`. Change `timezone` in the YAML if you live elsewhere.

## Home Assistant

Add the device through the ESPHome integration. Home Assistant can discover it automatically; otherwise add the ESPHome integration manually and provide the device's address and API encryption key.

## Status LED

The onboard LED shows whether the battery responds over RS485 and whether the battery's own Wi-Fi signal is good. It does not show the Wi-Fi status of the LilyGO board. The status is checked every 10 seconds.

| LED             | Meaning                                                                                                                |
| --------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Green           | Battery data is available and the battery's Wi-Fi signal is OK; the LED turns off after about 60 s                     |
| Blinking purple | No battery data; check the RS485 wiring and the battery                                                                |
| Blinking blue   | The battery's Wi-Fi signal is weak (-80 dBm or lower) or has not been read yet                                         |
| Blinking red    | No battery data, and the battery's Wi-Fi signal was weak or has never been read, for example no response since startup |

When the battery stops responding, the state of charge has no valid value until communication is restored. Consider this in automations that use it.

## Sensors and Controls

### Sensors

| Sensor                                                                      | Unit    | Update                                       |
| --------------------------------------------------------------------------- | ------- | -------------------------------------------- |
| Battery Voltage, Battery Current, Battery Power                             | V, A, W | 3 s                                          |
| AC Voltage, AC Current, AC Power                                            | V, A, W | 3 s                                          |
| Battery State Of Charge                                                     | %       | 15 s                                         |
| Battery Total Energy                                                        | kWh     | 60 s                                         |
| Battery Remaining Capacity                                                  | kWh     | When state of charge or total energy updates |
| Max. Cell Voltage, Min. Cell Voltage, Cell Voltage Delta                    | V       | 60 s                                         |
| Daily, Monthly and Total Charging / Discharging Energy                      | kWh     | 300 s                                        |
| Internal, Internal MOS1, Internal MOS2, Max. Cell and Min. Cell Temperature | °C      | 300 s                                        |
| Wifi Signal Strength (battery), ESP WiFi Signal Strength (LilyGO)           | dBm     | 300 s                                        |

Positive battery power means charging, negative means discharging.

Text sensors report the inverter state, battery runtime estimate, software, firmware and BMS versions, power restriction, and the battery's Wi-Fi, Bluetooth and cloud status. The 24 warning binary sensors cover temperature, fan, grid, battery, BMS and communication faults and are polled every 3 seconds.

### Controls

| Control                                         | Type   | Values                        |
| ----------------------------------------------- | ------ | ----------------------------- |
| User Work Mode                                  | Select | `manual`, `anti-feed`, `ai`   |
| RS485 Control Mode                              | Select | `enable`, `disable`           |
| Forcible Charge-Discharge                       | Select | `stop`, `charge`, `discharge` |
| Backup Function                                 | Select | `enable`, `disable`           |
| Forcible Charge Power, Forcible Discharge Power | Number | 0-2500 W                      |
| Max. Charge Power, Max. Discharge Power         | Number | 0-2500 W                      |
| Charge To SOC                                   | Number | 12-100 %                      |
| Charging Cutoff Capacity                        | Number | 80-100 %                      |
| Discharging Cutoff Capacity                     | Number | 12-30 %                       |
| LilyGo Restart                                  | Button | -                             |

Home Assistant can keep entity IDs from an earlier registration even when an ESPHome entity name changes.

## Polling and Performance

### Polling intervals

The clearest response-time gains come from refreshing battery power and remaining capacity more often:

| Metric                     | Upstream configuration                    | This configuration                                                                         | Difference vs. upstream                                    |
| -------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| Battery power polling      | 5-second controller                       | 3-second controller                                                                        | About 1.7x more frequent polling; 40% shorter interval     |
| Remaining capacity refresh | Fixed 300-second interval                 | Recalculated on state-of-charge updates (15 seconds) and total-energy updates (60 seconds) | Up to 20x more frequent source updates                     |
| Modbus scheduling          | One 5-second controller for all registers | Four controller groups: 3, 15, 60 and 300 seconds                                          | Fast measurements and slow counters use separate schedules |

The upstream configuration still sets `skip_updates` on many sensors, but current ESPHome versions ignore that option, so all of its registers are polled every 5 seconds.

These are configured update intervals, not measured API or display latency.

### ESP-IDF build tuning

<details>
<summary>Show build-time settings and hardware requirements</summary>

These build-time settings are separate from the Modbus polling intervals:

- **Compiler:** `compiler_optimization: PERF` selects `-O2` rather than ESPHome's default size optimization. It can improve execution speed, at the cost of a larger binary.
- **Flash:** `flash_mode: qio` and `flash_frequency: 80MHZ` select 80 MHz QIO, which increases flash access bandwidth. The flash chip and board wiring must support both settings. The Winbond-specific driver reduces unused flash-driver code and IRAM use; it assumes the chip is Winbond.
- **IRAM:** `sram1_as_iram` makes up to 40 KB more IRAM available. The lwIP base and TCP-specific options place networking hot paths in IRAM; ESP-IDF 6.1.1 estimates about 10 KB and 17 KB respectively. Wi-Fi and UART IRAM options also trade IRAM for throughput or interrupt handling.
- **Wi-Fi buffering:** The T-CAN485 has no PSRAM. With AMPDU RX enabled, ESP-IDF 6.1.1 therefore defaults to 10 static RX buffers and an RX BA window of 6. This configuration raises the buffer count to 16, using about 9.6 KB more static RAM than that default. The 16 buffers are enough for the current BA window; no custom window size is set.
- **Resource reductions:** IPv6 is disabled and log levels are reduced to save code and memory. Disabling IPv6 removes that capability. Bluetooth is off by default because no component requests it.
- **Hardware requirements:** The configuration requires ESP32 revision 3.1 or newer, 4 MB flash, a Winbond flash chip and QIO at 80 MHz. These are compatibility constraints, not universal optimizations; unsupported hardware may fail to boot.

Options that only repeat ESP-IDF or ESPHome defaults are not set in the YAML. This covers AMPDU RX/TX, Wi-Fi IRAM and RX IRAM optimization, `CONFIG_LWIP_SO_REUSE`, `CONFIG_LWIP_STATS`, `CONFIG_LWIP_TCPIP_RECVMBOX_SIZE`, the 4 MB flash size, lwIP core locking and keeping libc locks out of IRAM. The effects described here are configuration intent, not measured percentage improvements; numeric performance claims require controlled runtime tests.

No CPU frequency is set explicitly. ESPHome defaults the original ESP32 to its maximum supported frequency of 240 MHz.

</details>

## Credits and References

- [Original Marstek Venus LilyGO RS485 project by Superduper1969](https://github.com/Superduper1969/MarstekVenus-LilygoRS485)
- [ha-marstek-venus integration by scruysberghs](https://github.com/scruysberghs/ha-marstek-venus)
- [Marstek Venus C/E Modbus register documentation](https://duravolt.nl/wp-content/uploads/Duravolt-Plug-in-Battery-Modbus.pdf)
- [LilyGO T-CAN485 documentation](https://github.com/Xinyuan-LilyGO/T-CAN485)
- [Modbus register spreadsheet](https://docs.google.com/spreadsheets/u/0/d/e/2PACX-1vSyu0LKoSrQQzvrosMH-sOcSKT7pgHSXEwAcIJe0cy3NCrmwiLH6VDGjh0_2HOKhL0nZmnI3Mk5Fb_d/pubhtml?gid=319238506&single=true&pli=1)
- [ESPHome documentation](https://esphome.io/)
- [Home Assistant ESPHome integration](https://www.home-assistant.io/integrations/esphome/)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
