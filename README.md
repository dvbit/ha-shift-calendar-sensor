# Shift Calendar Sensor

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz)
![Version](https://img.shields.io/badge/version-1.0-blue.svg)

A Home Assistant **trigger-based template sensor** that always reports today's
shift read from a calendar, or `none` when there is no shift.

🇮🇹 [Versione italiana](README.it.md)

## What it does

- Source: `calendar.turnibea` (at most **one event per day**).
- The event `summary` is the **shift name**; `start`/`end` are the **times**.
- Sensor state:
  - With a shift today → `"<Name> HH:MM-HH:MM"` (e.g. `Mattina 08:00-16:00`).
  - No shift → `none`.
- Refers to the **current day** (00:00–24:00 local), regardless of the current
  time — the shift is shown even after it has ended.

## Attributes

| Attribute     | Description                    | Example  |
|---------------|--------------------------------|----------|
| `shift_name`  | Event summary (shift name)     | `Mattina`|
| `start_time`  | Start time (local, `HH:MM`)    | `08:00`  |
| `end_time`    | End time (local, `HH:MM`)      | `16:00`  |

## Installation

1. Copy `packages/shift_calendar_sensor.yaml` into your HA `packages` folder.
2. Enable packages in `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. Adjust the calendar `entity_id` if yours differs from `calendar.turnibea`.
4. Restart Home Assistant.

## Usage examples

**Lovelace entity card**

```yaml
type: entity
entity: sensor.shift_today
name: Today's shift
```

**Automation — notify when a shift exists**

```yaml
automation:
  - alias: Notify shift of the day
    trigger:
      - platform: state
        entity_id: sensor.shift_today
    condition:
      - condition: template
        value_template: "{{ states('sensor.shift_today') != 'none' }}"
    action:
      - service: notify.mobile_app_phone
        data:
          message: "Today: {{ states('sensor.shift_today') }}"
```

**Use attributes directly**

```yaml
{{ state_attr('sensor.shift_today', 'start_time') }}   # e.g. 08:00
{{ state_attr('sensor.shift_today', 'shift_name') }}   # e.g. Mattina
```

## Localization

The sensor state is data (shift name + time) and needs no translation. Only the
**friendly name** and attribute labels are user-facing. Set the friendly name in
your language via the entity settings or by editing `name:` in the package:

| Lang | Friendly name        |
|------|----------------------|
| EN   | Today's shift        |
| IT   | Turno di oggi        |
| FR   | Service du jour      |
| ES   | Turno de hoy         |
| DE   | Heutige Schicht      |

## How it works

A trigger-based template sensor calls `calendar.get_events` for today's window
and reads the first (only) event. It refreshes on HA start, at midnight, and
every 30 minutes to pick up calendar changes. Logs go to the
`shift_calendar_sensor` logger (`info` when a shift exists, `debug` otherwise).

## License

MIT
