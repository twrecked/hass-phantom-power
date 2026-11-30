# AI Agent Instructions for Phantom Power Configuration

This document instructs AI coding agents on how to generate, update, and maintain a `phantom_power.yaml` configuration file for the [Phantom Power](https://github.com/twrecked/hass-phantom-power) Home Assistant custom component.

---

## 1. Role & Objective

Your task is to inspect a user's Home Assistant configuration and synthesize realistic power (Watts) and energy (kWh) tracking for devices that do not report their own power metrics (such as virtual entities, dumb switches, dimmers, fans, or multi-stage climate equipment).

---

## 2. Discovery Workflow

When tasked with generating or updating Phantom Power entries:
1. **Locate Target Entities:**
   - Scan entity definitions across configuration files (e.g. `lights.yaml`, `switches.yaml`, `fans.yaml`, `virtual-*.yaml`) or query the Home Assistant state machine.
   - Filter for domains: `light.*`, `switch.*`, `fan.*`, `climate.*`, `media_player.*`.
2. **Exclude Native Power Reporting Devices:**
   - Do not generate duplicate phantom power sensors for smart devices that already report hardware power or energy (e.g. smart plugs with integrated energy monitoring).
3. **Identify Dimmers & Speed Controls:**
   - Note if a light supports `brightness` or a fan supports `percentage` speed so appropriate scaling can be applied.

---

## 3. Entity Naming Standards

To ensure clean presentation in Home Assistant's UI and avoid repetitive stuttering:

- **Power Sensor Name:** `<Entity Name> Power`
  - Example: `Office Light` $\rightarrow$ `name: Office Light Power`
  - Default Entity ID: `sensor.office_light_power`
- **Energy Sensor Name:** `<Entity Name> Energy`
  - Example: `Office Light` $\rightarrow$ `name: Office Light Energy`
  - Target Power Sensor: `power_sensor: sensor.office_light_power`
  - Default Entity ID: `sensor.office_light_energy`
- **Device Linking:**
  - Both `PhantomPowerSensor` and `PhantomEnergySensor` automatically link to the parent device in the Home Assistant Device Registry by default (`link_device: true`). Do not disable this unless explicitly requested.

---

## 4. Typical Power Scaling Rules of Thumb

When specific wattage ratings are unknown, use these standard electrical defaults:

| Device Type | Example Entity | `power` (W) | `min_power` (W) | `standby_power` (W) | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dimmable LED Bulb** | `light.bedroom_light` | `9.0` | `1.0` | `0.0` | Scales linearly with `brightness` (0–255). |
| **Multi-Bulb Fixture / Pot Lights** | `light.kitchen_pot_lights` | `40.0`–`60.0` | `4.0`–`6.0` | `0.0` | Sum total load of all bulbs on the dimmer. |
| **Non-Dimmable Light / Accent LED** | `light.counter_led_lights` | `10.0`–`15.0` | — | `0.0` | Fixed wattage when on. |
| **Ceiling Fan** | `fan.living_room_fan` | `65.0` | `12.0` | `0.5` | Scales linearly with `percentage` (0–100%). |
| **Smart Plug / Dumb Appliance** | `switch.coffee_maker` | `1200.0` | — | `1.5` | Idle standby draw when switch is off. |
| **TV / Media Setup** | `switch.tv_outlet` | `135.0` | — | `2.5` | Optional `variance: 2.0` for natural jitter. |

---

## 5. Multi-Stage Devices & Climate (`states`)

For complex loads (heat pumps, multi-stage HVAC, thermostats, vacuums), use sequential `states:` rules evaluated top-to-bottom:

```yaml
phantom_power:
  power_sensors:
    - name: Main Heat Pump Power
      entity_id: climate.main_thermostat
      standby_power: 0.0
      variance: 20.0       # Realistic random uniform jitter (±W) on active load
      states:
        - attribute: aux_heat
          value: "on"
          power: 11000.0
        - attribute: equipment_running
          contains: "auxHeat"
          power: 16000.0
        - attribute: equipment_running
          contains: "compCool2"
          power: 2500.0
        - attribute: fan
          value: "on"
          power: 50.0
```

---

## 6. Energy Dashboard Grouping Pattern

When monitoring an entire room, circuit, or category (e.g. all kitchen lights):
1. Combine member power sensors into a `group_sensors` power group.
2. Direct a single `energy_sensors` entry at the group power sensor.

```yaml
phantom_power:
  group_sensors:
    - name: Kitchen Lights Power Group
      entities:
        - sensor.kitchen_island_lights_power
        - sensor.kitchen_pot_lights_power
        - sensor.kitchen_counter_lights_power

  energy_sensors:
    - name: Kitchen Lights Energy Group
      power_sensor: sensor.kitchen_lights_power_group
```
*Why?* Integrating the summed power ($\int \sum P(t)\,dt$) avoids Riemann sum drift between multiple discrete integrators and provides a single clean entity for the Home Assistant Energy tab.

---

## 7. Verification Checklist

Before finalizing any changes to `phantom_power.yaml`:
- [ ] Every `power_sensors` entry references a valid, existing `entity_id`.
- [ ] Every `energy_sensors` entry references a matching `power_sensor` entity ID (`sensor.<slug>_power`).
- [ ] YAML syntax is valid and maintains proper indentation under `phantom_power:`.
- [ ] Notify the user to reload the integration via `phantom_power.reload` service or Home Assistant restart.
