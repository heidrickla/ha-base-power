# Base Power for Home Assistant

Monitor a Base Power home battery in Home Assistant with power flow, stored energy, backup estimates, outage alerts, bills and hourly Energy dashboard statistics.

![Base Power device page with power flow, battery state, backup time and stored energy](docs/images/device.png)

The Home Assistant device page shows example readings.

## Install

[![Open this repository in Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=heidrickla&repository=ha-base-power&category=integration)

Add the repository, download Base Power, then restart Home Assistant. To add it manually in HACS or Marketplace, use `https://github.com/heidrickla/ha-base-power` as the repository URL and choose Integration.

## Requirements

- Home Assistant 2026.3 or later.
- A Base Power battery installation and access to its Base account.
- Home Assistant can reach Base's cloud.
- Recorder is enabled to retain long-term Energy dashboard statistics.

## Connect Base Power

[![Start setting up Base Power](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=base_power)

Enter the address on your Base account, then enter the six-digit code Base emails you. Home Assistant finds the site and creates its device. Accounts with multiple sites can add a config entry for each site.

If Base offers a different sign-in method, select Sign in another way in the setup flow and follow the [sign-in instructions](docs/guide.md#installation). Accounts that use Google, Apple or two-factor authentication can use that flow.

Open the device in Settings > Devices & services and check Power to home. The integration polls every 30 seconds by default. Change the interval under Configure, from 15 seconds to one hour.

![Base Power setup screen asking for the account email address](docs/images/setup.png)

## What you get

| Area | Readings |
|---|---|
| Power | Home draw, grid import, signed battery power, and solar power when available |
| Battery | Battery state, estimated backup time at current load, and estimated stored energy from Base's backup estimate at 750 W |
| Off-grid operation | State of charge when Base reports it, Grid outage, and Running off grid |
| Billing | Most recent energy and battery membership bills, for sites with billing accounts |
| Diagnostics | Battery Wi-Fi status, disabled by default, and redacted entry diagnostics |
| Hourly statistics | Home consumption, grid cost, and solar consumption and export for sites with solar |

Base supplies the readings for the installed battery pack. The integration uses the same estimates for original units and Base Core, including two-unit systems. During a telemetry gap, Battery state can report `telemetry_unavailable`. If it persists for 30 minutes, Home Assistant raises a repair. For recurring gaps, enable the Battery Wi-Fi network diagnostic and check the access point.

The Energy dashboard reads hourly statistics from Recorder. Open Settings > Dashboards > Energy to add the Base Power series for your site. If Base revises a recent hour, the next statistics update applies the correction.

## Entity IDs

Home Assistant uses the name Base supplies for the site. An unnamed site uses the Base Power prefix.

| Entity | Unnamed site | Site named Home |
|---|---|---|
| Grid outage | `binary_sensor.base_power_grid_outage` | `binary_sensor.home_grid_outage` |
| Running off grid | `binary_sensor.base_power_running_off_grid` | `binary_sensor.home_running_off_grid` |
| Battery state | `sensor.base_power_battery_state` | `sensor.home_battery_state` |
| Estimated backup time | `sensor.base_power_estimated_backup_time` | `sensor.home_estimated_backup_time` |
| Power to home | `sensor.base_power_power_to_home` | `sensor.home_power_to_home` |
| Power from grid | `sensor.base_power_power_from_grid` | `sensor.home_power_from_grid` |
| Power from storage | `sensor.base_power_power_from_storage` | `sensor.home_power_from_storage` |
| State of charge | `sensor.base_power_state_of_charge` | `sensor.home_state_of_charge` |
| Stored energy | `sensor.base_power_stored_energy` | `sensor.home_stored_energy` |
| Battery Wi-Fi network | `sensor.base_power_battery_wi_fi_network` | `sensor.home_battery_wi_fi_network` |

## Example

Send a phone notification when Base reports a grid outage. Copy the exact outage entity ID from the device page and substitute your Companion App notification action.

```yaml
automation:
  - alias: "Base Power grid outage"
    triggers:
      - trigger: state
        entity_id: binary_sensor.base_power_grid_outage
        to: "on"
    actions:
      - action: notify.mobile_app_your_phone
        data:
          message: "Grid power is out. Base Power is supplying the house."
```

## Documentation

- [Setup, sensors, Energy dashboard and troubleshooting](docs/guide.md)
- [Base Power API reference](docs/API.md)
- [Development and checks](docs/development.md)
- [Changelog](CHANGELOG.md)
- [MIT license](LICENSE)
