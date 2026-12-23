# Freezer Monitor

<img src="Images/thumbnail.jpg" alt="thumbnail" width="500">

Battery-powered freezer monitor for Home Assistant and ESPHome. It continuously watches freezer temperature using a flat printed circuit sensor probe, wakes Home Assistant immediately for high-temperature events, and uses RTC-controlled power cycling for long battery life.

Setup Video: https://youtu.be/nzpPNruYSMk

Technical Video: https://youtu.be/-qzcmOnRHUw

Setting up Helpers and Notifications: https://youtu.be/nKuBQElTua8

Etsy (purchase): https://www.etsy.com/listing/4555225886/freezer-monitor-for-home-assistant

## Contents

- [Requirements](#requirements)
- [Assemble and charge](#assemble-and-charge)
  - [Replacement battery safety](#replacement-battery-safety)
- [First-time setup](#first-time-setup)
- [How it works](#how-it-works)
  - [Optional persistent Keep Awake helper](#optional-persistent-keep-awake-helper)
- [Device controls and readings](#device-controls-and-readings)
- [Alerts and notifications](#alerts-and-notifications)
  - [Create a phone push or email alert](#create-a-phone-push-or-email-alert)
- [Updating and advanced ESPHome use](#updating-and-advanced-esphome-use)
  - [Manual USB flashing](#manual-usb-flashing)
- [Errata](#errata)
- [Project files](#project-files)
- [Troubleshooting](#troubleshooting)

## Requirements

- Home Assistant with the ESPHome integration. If you build or update firmware from the project YAML, use ESPHome **2026.12.0 or newer**. You do not need the ESPHome Device Builder to use a pre-flashed monitor.
- A 2.4 GHz Wi-Fi network.
- The supplied pre-flashed Freezer Monitor, FPC probe, and battery.
- Optional: Home Assistant Companion App for phone push notifications, or an existing Home Assistant email notification service for email alerts.

## Assemble and charge

1. Connect the temperature probe.
2. Connect the supplied battery.
3. Charge the battery through the USB port.
4. Continue with first-time setup below.

** Please avoid hot plugging the probe. Always disconnect all power sources before inserting or removing the probe, otherwise the sensor may be damaged. **

<img src="Images/Front_Notes.jpg" alt="Front view showing probe connection" width="500">

### Replacement battery safety

Use only a single-cell 3.7 V LiPo battery with a PH-style connector. Verify connector polarity before connecting a replacement battery. Reversed polarity can permanently damage the PCB.

## First-time setup

1. Power the freezer monitor via USB. It stays awake by default for configuration.
2. Provision Wi-Fi using either Bluetooth Improv or the `Freezer Monitor Setup` captive portal. Provisioning has a ten minute timeout. Power cycle the device to reopen the provisioning window if it expires. The fallback `Freezer Monitor Setup` Wi-Fi network is unsecured. Complete provisioning promptly and configure one unprovisioned monitor at a time.
3. Finish Home Assistant discovery and setup by going to **Settings → Devices & services** and adding the freezer monitor. Home Assistant assigns the device API encryption key during this process.
4. Go into the device settings and set alert thresholds and heartbeat schedule if desired.
5. Unplug from USB power and turn off **Keep On for Configuration** in the device controls. Normal low-power monitoring starts after the current wake period. Note: without an initial valid RTC time sync, normal shutdown cycles cannot start, and the device will not power itself off. Once an initial time sync happens, the RTC can maintain time even if it cannot sync every power cycle (such as when wifi is down), so this is only an issue at initial setup.

## How it works

The probe-side TMP102 sensor monitors freezer temperature continuously, even when the ESP32 is powered off. The RX8111 RTC controls ESP32 power: it raises an alarm for a scheduled wake and can capture a timestamp when the probe signals a temperature event.

| Term | Meaning |
| --- | --- |
| **Alarm** | A scheduled RTC heartbeat wake. Default: every 12 hours. |
| **Event / Alert** | A freezer temperature above **High Temp Threshold**. This wakes the ESP32 immediately. |

During a normal alarm wake, the monitor reports freezer and ambient temperature, battery voltage and percentage, Wi-Fi signal, and wake status. If Home Assistant subscribes to entity states within 15 seconds of startup, the monitor waits another seven seconds before attempting to power off. If no state subscriber connects in that window, it attempts to power off after about 15 seconds rather than waiting indefinitely. A graceful API disconnect can add up to five seconds. A failed alarm write or a probe alert that has not cleared can postpone shutdown.

The default heartbeat schedule is every 12 hours. **Wake Start Hour (UTC)** and **Wake Start Minute** determine the base heartbeat time; **Wake Interval Hours** selects interval length in between heartbeats. Wake times for the device are then derived from the selected time and interval settings. All schedule times are UTC. Adjust them manually when local-time or daylight-saving changes require it. Setting wake interval to 0 will wake the device once a day (every 24hrs).

The monitor must be awake and connected to Wi-Fi before Home Assistant can update the device settings. Normal wake windows are brief; enable **Keep On for Configuration** while making several changes, updating firmware, or adopting the device.

### Optional persistent Keep Awake helper

The device control **Keep On for Configuration** always remains available and works while the monitor is awake. For an optional control that remembers a request made while the monitor is powered off, create a Home Assistant **Toggle** helper named `Freezer Monitor Keep Awake`. Its entity ID must be `input_boolean.freezer_monitor_keep_awake`.

Use **Settings → Devices & services → Helpers → Create helper → Toggle**. The helper state is stored by Home Assistant. On the monitor's next successful connection to Home Assistant, its saved state is applied: on keeps the monitor awake; off resumes normal RTC power cycling. Using the device's existing **Keep On for Configuration** control also updates the helper when it exists.

You will also need to allow the device to perform actions for the helper to function. Navigate to **Settings → Devices & services → ESPHome** and find the device in the list. Click on the gear to access the options, and check the box for **Allow the device to perform Home Assistant actions.**

The helper cannot power on the monitor immediately and cannot apply its value during a wake where the monitor cannot connect to Home Assistant. Users who do not create the helper can continue using the device control normally during an awake period.

## Device controls and readings

| Home Assistant entity | Purpose |
| --- | --- |
| **CONTROLS**| |
| **Acknowledge Freezer Alarm** | Acknowledges a temperature event so normal power cycling can resume. |
| **Clear Power Cut Fault** | Clears the stored fault indication after investigation. It does not restart a failed shutdown cycle. |
|||
<img src="Images/Controls.png" alt="App Controls" width="500">

| Home Assistant entity | Purpose |
| --- | --- |
| **SENSORS**| |
| **Ambient** | Temperature at the main device PCB. This will not be accurate if the device is on for more than a brief time, as the ESP32 and other circuitry will rapidly heat the enclosure above true ambient temperatures. |
| **Battery Percentage** / **Battery Voltage** | Battery condition reported during an awake period. Percentage is an estimate from the configured LiPo voltage curve. Consider this approximate rather than precise. |
| **Freezer Temperature** | Temperature at the end of the probe. |
| **High Temp Alert** | On while the probe sensor reports a high-temperature condition. |
| **Last Wake Reason** / **Last Wake Time** | Last RTC wake cause and time. |
| **Power Cut Fault** | Indicates that the monitor stayed powered after a shutdown attempt. The indication is saved across reboots. |
| **Threshold Status** | Reports threshold write or validation status. |
|||
<img src="Images/Sensors.png" alt="App Sensors" width="500">

| Home Assistant entity | Purpose |
| --- | --- |
| **CONFIGURATION**| |
| **Clear Temp Threshold** | Temperature the freezer must fall below before an alert can clear. Default: 9 °F. |
| **High Temp Threshold** | Temperature that triggers an Event/Alert. Default: 10 °F. |
| **Keep On for Configuration** | Keeps the monitor powered for setup, updates, and configuration. Turn it off for normal low-power operation. |
| **Wake Start Hour (UTC)** / **Wake Start Minute** / **Wake Interval Hours** | Heartbeat schedule controls. |
|  |  |
<img src="Images/Configuration.png" alt="App Configuration" width="500">

Home Assistant presents temperature sensors and threshold controls in its configured preferred temperature unit. Firmware defaults are 10 °F high and 9 °F clear; the device stores the underlying TMP102 limits in Celsius.

The clear threshold must not exceed the high threshold; a lower value provides hysteresis. Changes that reverse this order are rejected.

## Alerts and notifications

When freezer temperature rises above **High Temp Threshold**, the probe signals the RTC. The RTC creates an Event, turns on the ESP32, and Home Assistant receives the **High Temp Alert** state.

To resume normal power cycling after an alert, turn off **Keep On for Configuration** and press **Acknowledge Freezer Alarm**. The monitor will not cut power while the probe alert is active or its state is unknown. If you acknowledge the event before the freezer cools below **Clear Temp Threshold**, the monitor can retry once the alert clears.

The monitor reports alert state to Home Assistant; it does not directly send push notifications or email. Create a Home Assistant automation to deliver notifications. You can also trigger a separate notification when **Power Cut Fault** turns on; Home Assistant can only receive that state when the monitor connects.

### Create a phone push or email alert

1. In Home Assistant, open **Settings → Automations & Scenes → Create Automation**.
2. Create a new empty automation and add a **State** trigger.
3. Select this monitor **High Temp Alert** entity and set **To** to `on`.
4. For a phone notification, add the following action in the automation YAML editor. Replace `notify.mobile_app_your_phone` with your phone's Home Assistant Companion App notification service. Tapping the notification opens the triggering entity; **View Sensor** adds an explicit action button.

```yaml
- action: notify.mobile_app_your_phone
  data:
    title: "Freezer temperature alert"
    message: "Check the freezer monitor."
    data:
      # Keep only the line for your phone's OS; remove the other.
      # Android notification tap target:
      clickAction: "entityId:{{ trigger.entity_id }}"
      # iPhone/iPad notification tap target:
      url: "entityId:{{ trigger.entity_id }}"
      actions:
        - action: URI
          title: View Sensor
          uri: "entityId:{{ trigger.entity_id }}"
```

5. For email instead, add your already configured Home Assistant email notification service and a title/message such as `Freezer temperature alert` and `Check the freezer monitor.`
6. Save the automation.

Optional: create a second automation triggered when **High Temp Alert** changes to `off` to send a recovery notification.

## Updating and advanced ESPHome use

The pre-flashed firmware is intended to work without YAML edits. Advanced ESPHome users can adopt the device from the ESPHome dashboard:

1. Wait for the device to wake, then enable **Keep On for Configuration**.
2. Use ESPHome dashboard adoption. The dashboard downloads the project YAML from this repository.
3. Edit or update as needed, then compile and install firmware.
4. Turn off **Keep On for Configuration** to resume low-power operation.

Firmware **v0.2.3** requires ESPHome **2026.12.0 or newer**. It uses the built-in `tmp102` and `rx8111` components. No `external_components` entries are needed for these chips. The build may still need Internet access to fetch toolchain dependencies.

On a heartbeat wake, the RX8111 alarm output (`/INT`) keeps the ESP32 powered. ESPHome now keeps that output active while `set_alarm()` programs the next heartbeat, replacing the direct register writes in v0.2.1. The monitor still checks that programming succeeded before it clears the RTC flags to cut power.

If you maintain a customized copy of older YAML, use the [v0.2.3 YAML](YAML/Freezer_Monitor.yaml) as the migration reference:

- **TMP102:** Use `platform: tmp102` for temperature readings, threshold controls, the alert binary sensor, and the threshold status text sensor. Set the default `temperature_high` and `temperature_low` on the freezer temperature sensor, not as `initial_value` on the numbers. Link the optional entities to it with `tmp102_id: freezer_temperature`.
- **RX8111:** Use `platform: rx8111` under `time` and the `rx8111.*` action namespace. The project explicitly enables EVIN detection and reads the alarm and event flags through a separate `binary_sensor` block. The linked `text_sensor` enables timestamp capture in `overwrite` mode. Both entity blocks use `rx8111_id: freezer_rtc`.
- **Shutdown recovery:** The project uses `storage: rtc` for the retry marker so it survives a software reboot but not a full power cut. Do not remove it to work around an older build environment; update ESPHome instead.

Serial logging is controlled by the build's `logger` configuration. Set `logger.baud_rate: 0` to disable serial output in a custom build.

### Manual USB flashing

Use manual flashing only to recover a device or install the supplied precompiled firmware. This can be done with either ESPHome Web or esptool. Keep the monitor connected to USB power throughout this process. Erasing flash removes all saved Wi-Fi credentials, the API encryption key, and device settings; complete first-time setup again afterward.

#### with ESPHome Web

No local ESPHome or `esptool` installation is required. Download the desired version from the [factory firmware folder](Firmware/). In Chrome, Edge, or another browser with Web Serial support, open [ESPHome Web](https://web.esphome.io/), connect the monitor's USB serial port, select **Install**, then select the downloaded factory image.

#### with esptool via command line

Install `esptool` first. With Python installed, run:

```bash
python3 -m pip install --user esptool
```

Then erase and flash the device. Replace `/dev/ttyACM0` with its serial port, such as `COM3` on Windows, and use the filename of the factory image you downloaded or built:

```bash
esptool --chip esp32c3 --port /dev/ttyACM0 erase-flash
esptool --chip esp32c3 --port /dev/ttyACM0 write-flash 0x0 Firmware/freezer-monitor-firmware.factory.0.2.3.bin
```

## Errata

There is a silkscreen error on the back of the PCB for the probe pins. This will not affect the device use unless you wish to make your own probe.

<img src="Images/Back_Notes.jpg" alt="Back view" width="500">

## Project files

- [ESPHome YAML](YAML/Freezer_Monitor.yaml)
- [Precompiled factory firmware](Firmware/)
- Schematics: [main PCB](Schematics/Freezer%20Monitor%200.5.pdf), [flat probe cable](Schematics/Flat_NTC.pdf), and [KiCad FPC footprint](Schematics/FPC_Footprint/FPC8_1.0mm.kicad_mod)
- Datasheets: [ESP32-C3-MINI-1](Datasheets/esp32-c3-mini-1_datasheet_en.pdf), [RX8111CE RTC](Datasheets/RX8111CE_en.pdf), and [TMP102](Datasheets/TMP102_UMW.pdf)
- Enclosure models: [housing](Enclosure/Freezer%20Monitor%20v0.5%20Enclosure-Housing.3mf), [lid](Enclosure/Freezer%20Monitor%20v0.5%20Enclosure-Lid.3mf), and [complete enclosure STEP](Enclosure/Freezer%20Monitor%20v0.5%20Enclosure.step)
- PCB/probe models: [PCB STEP](PCB%20Models/Freezer%20Monitor%20PCB%20v0.5.step) and [flat probe STEP](PCB%20Models/Flat_Probe.step)

Schematics and models are supplied for reference and custom enclosure design.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Device remains on after disabling Keep On | Confirm it has received Home Assistant time synchronization and that the next RTC alarm can be programmed. Check whether a latched temperature event still needs acknowledgement or the probe alert has not cleared. |
| Power Cut Fault is on | The monitor did not power off when expected. The firmware makes one recovery reboot; if the retry also fails, the monitor stays on for diagnosis. Check the logs if available. **Clear Power Cut Fault** clears the indication only. |
| A setting does not change | The monitor was likely powered off. Wait for an awake period or enable **Keep On for Configuration**. |
| A threshold change is rejected or fails | Check **Threshold Status** for an invalid threshold value or pair, or an I²C write failure. |
| No phone/email alert | Confirm **High Temp Alert** changes to `on` and that the Home Assistant automation and notification service work. |
| Cannot use serial logs | Check whether serial logging is enabled in your build. You can also use ESPHome API logs while the device is awake and connected. |
