# Shift Calendar Sensor

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz)
![Versione](https://img.shields.io/badge/version-1.0-blue.svg)

Un **template sensor trigger-based** per Home Assistant che riporta sempre il
turno di oggi letto da un calendario, oppure `none` quando non c'è alcun turno.

🇬🇧 [English version](README.md)

## Cosa fa

- Sorgente: `calendar.turnibea` (al massimo **un evento al giorno**).
- Il `summary` dell'evento è il **nome del turno**; `start`/`end` sono l'**orario**.
- Stato del sensore:
  - Con turno oggi → `"<Nome> HH:MM-HH:MM"` (es. `Mattina 08:00-16:00`).
  - Nessun turno → `none`.
- Si riferisce al **giorno corrente** (00:00–24:00 locale), indipendentemente
  dall'ora attuale — il turno è mostrato anche dopo la sua conclusione.

## Attributi

| Attributo     | Descrizione                     | Esempio  |
|---------------|---------------------------------|----------|
| `shift_name`  | Summary evento (nome turno)     | `Mattina`|
| `start_time`  | Orario inizio (locale, `HH:MM`) | `08:00`  |
| `end_time`    | Orario fine (locale, `HH:MM`)   | `16:00`  |

## Installazione

1. Copia `packages/shift_calendar_sensor.yaml` nella cartella `packages` di HA.
2. Abilita i packages in `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. Modifica l'`entity_id` del calendario se diverso da `calendar.turnibea`.
4. Riavvia Home Assistant.

## Esempi di utilizzo

**Card entità Lovelace**

```yaml
type: entity
entity: sensor.shift_today
name: Turno di oggi
```

**Automazione — notifica se c'è un turno**

```yaml
automation:
  - alias: Notifica turno del giorno
    trigger:
      - platform: state
        entity_id: sensor.shift_today
    condition:
      - condition: template
        value_template: "{{ states('sensor.shift_today') != 'none' }}"
    action:
      - service: notify.mobile_app_phone
        data:
          message: "Oggi: {{ states('sensor.shift_today') }}"
```

**Uso diretto degli attributi**

```yaml
{{ state_attr('sensor.shift_today', 'start_time') }}   # es. 08:00
{{ state_attr('sensor.shift_today', 'shift_name') }}   # es. Mattina
```

## Localizzazione

Lo stato del sensore è un dato (nome turno + orario) e non richiede traduzione.
Sono user-facing solo il **friendly name** e le label degli attributi. Imposta il
friendly name nella tua lingua dalle impostazioni entità o modificando `name:`
nel package:

| Lingua | Friendly name        |
|--------|----------------------|
| EN     | Today's shift        |
| IT     | Turno di oggi        |
| FR     | Service du jour      |
| ES     | Turno de hoy         |
| DE     | Heutige Schicht      |

## Come funziona

Un template sensor trigger-based chiama `calendar.get_events` sulla finestra di
oggi e legge il primo (unico) evento. Si aggiorna all'avvio di HA, a mezzanotte e
ogni 30 minuti per intercettare le modifiche al calendario. I log usano il logger
`shift_calendar_sensor` (`info` con turno presente, `debug` altrimenti).

## Licenza

MIT
