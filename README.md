# Sunshine Scooter Home Assistant Integration

<!-- ha-marketplace:exclude-start -->
[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=librescoot&repository=sunshine-homeassistant&category=integration)
<!-- ha-marketplace:exclude-end -->

Part of the [Librescoot](https://librescoot.org/) open-source platform.

This custom component integrates Sunshine scooters with Home Assistant, providing full control and monitoring capabilities.

## Features

Each scooter is added as a device using its name as the friendly name (falls back to VIN if unnamed). The odometer is tracked as a long-term statistic.

### Entities Created per Scooter

#### Device Tracker
- **Location**: GPS tracking with map visualization

#### Sensors
- **Battery Level**: Current battery percentage
- **Speed**: Current speed in km/h
- **Odometer**: Total distance traveled in km (long-term statistic)
- **Status**: Current scooter state
- **Alarm State**: Current alarm state
- **Kickstand**: Kickstand position
- **Seatbox**: Seatbox state
- **Last Seen**: Timestamp of last communication
- **Battery Voltage**: Main battery voltage
- **Battery Health**: Main battery state of health
- **Battery Cycle Count**: Main battery charge cycles
- **Battery State**: Main battery state
- **Battery 1 Level/Voltage/Health/Cycle Count/State**: Second battery (if present)
- **Aux Battery Level/Voltage**: Auxiliary battery
- **CBB Battery Level/Health/Cycle Count**: CBB battery
- **Engine Temperature**: Motor temperature
- **Motor RPM**: Motor speed
- **Signal Quality**: Cellular signal quality as a percentage (`%`, 0-100; unavailable when the modem reports the unknown sentinel)
- **Estimated Range**: Estimated remaining range in km
- **Firmware Version**: Radio-gaga firmware version
- **License Plate**: Registered license plate (if set)
- **Temperature**: Current scooter temperature
- **Internet Status / Cloud Status / Access Technology**: Connectivity details
- **Engine State / KERS State / Throttle State**: Engine status details
- **Handlebar Position / Dashboard Mode**: Handlebar & dashboard state

#### Binary Sensors
- **Online**: Scooter connectivity status
- **Alarm Triggered**: Whether the alarm is currently triggered

#### Switches
- **Lock**: Lock/unlock the scooter
- **Alarm Armed**: Arm/disarm the alarm system

#### Select Controls
- **Blinkers**: Control turn signals (off, left, right, both)
- **Play Sound**: Play various sounds (alarm, chirp, find_me)

#### Buttons
- **Honk**: Activate horn
- **Locate**: Find your scooter
- **Ping**: Check connectivity
- **Open Seatbox**: Open storage compartment
- **Request State**: Get fresh telemetry data
- **Alarm (5s)**: Quick 5-second alarm
- **Arm Alarm**: Arm the alarm system
- **Disarm Alarm**: Disarm the alarm system
- **Stop Alarm**: Stop an active alarm
- **Hibernate**: Put scooter into hibernation mode

### Actions

- `sunshine.trigger_alarm`: Trigger alarm with custom duration
- `sunshine.get_state`: Request fresh telemetry data
- `sunshine.set_destination`: Set a navigation destination (latitude, longitude, optional address)
- `sunshine.clear_destination`: Clear the current navigation destination

<!-- ha-marketplace:exclude-start -->
## Installation

### Marketplace (Home Assistant 2026.11+)

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=librescoot&repository=sunshine-homeassistant&category=integration)

1. Click the button above to open this repository in the Marketplace. If it is not in the catalog yet, add it as a custom repository when prompted.
2. Install **Sunshine Scooter**.
3. Go to **Settings** → **Devices & services** → **Add integration**, then search for **Sunshine Scooter**.
4. Enter your API token (get one from https://rescoot.org/account#new_token_form).

### HACS (Home Assistant 2026.10 and earlier)

1. Open HACS in Home Assistant, go to **Integrations**, and click the three dots menu → **Custom repositories**.
2. Add `https://github.com/librescoot/sunshine-homeassistant` as an Integration.
3. Search for **Sunshine Scooter**, click **Download**, and restart Home Assistant.
4. Go to **Settings** → **Devices & services** → **Add integration**, then search for **Sunshine Scooter**.
5. Enter your API token.

### Manual Installation

1. Copy the `custom_components/sunshine` folder to your Home Assistant `custom_components` directory.
2. Restart Home Assistant.
3. Go to **Settings** → **Devices & services** → **Add integration**, then search for **Sunshine Scooter**.
4. Enter your API token.
<!-- ha-marketplace:exclude-end -->

## Configuration

The integration is configured through the UI. You'll need:
- **API Token**: Your Sunshine API bearer token
- **Base URL** (optional): Default is https://sunshine.rescoot.org

## Example Automations

### Zone-based Locking
```yaml
automation:
  - alias: "Auto-lock scooter when leaving home"
    triggers:
      - trigger: zone
        entity_id: device_tracker.YOUR_SCOOTER_location
        zone: zone.home
        event: leave
    actions:
      - action: switch.turn_on
        target:
          entity_id: switch.YOUR_SCOOTER_lock
```

### Low Battery Alert
```yaml
automation:
  - alias: "Low battery notification"
    triggers:
      - trigger: numeric_state
        entity_id: sensor.YOUR_SCOOTER_battery_level
        below: 20
    actions:
      - action: notify.mobile_app
        data:
          message: "Scooter battery is low: {{ states('sensor.YOUR_SCOOTER_battery_level') }}%"
```

## License

This project is dual-licensed. The source code is available under the
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].
The maintainers reserve the right to grant separate licenses for commercial distribution; please contact the maintainers to discuss commercial licensing.

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
