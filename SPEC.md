# Specifica consolidata — Shift Calendar Sensor

**Versione:** 1.0

## Obiettivo
Fornire un sensore Home Assistant che riporti in ogni momento il turno del
giorno corrente letto da un calendario, oppure `none` se non c'è alcun turno.

## Requisiti
- **Entità sorgente:** `calendar.turnibea`.
- **Struttura eventi:** al massimo **un evento per giorno** (o nessuno).
  Il `summary` dell'evento è il **nome del turno**; `start`/`end` sono l'**orario**.
- **Stato del sensore:**
  - Con turno oggi: `"<Nome> HH:MM-HH:MM"` (es. `Mattina 08:00-16:00`).
  - Senza turno: `none`.
- **Riferimento temporale:** turno del **giorno corrente** (00:00–24:00 locale),
  indipendentemente dall'ora attuale; il turno resta mostrato anche se concluso.
- **Attributi:** `shift_name`, `start_time` (HH:MM), `end_time` (HH:MM).
- **Aggiornamento:** all'avvio di HA, a mezzanotte, e ogni 30 minuti
  (per intercettare modifiche del calendario).
- **Tecnica:** trigger-based template sensor con `calendar.get_events`.
- **Log:** `system_log.write`, livello `info` con turno presente, `debug` se assente.
- **Localizzazione:** stringhe user-facing (nome entità, label attributi) fornite
  in EN/IT/FR/ES/DE nel README.
- **Consegna:** package YAML per `configuration.yaml`, repo HACS-compatibile,
  README EN + IT con esempi d'uso, questa specifica inclusa.

## Note tecniche
- `calendar.get_events` restituisce `response['calendar.turnibea'].events`,
  lista di oggetti con `start`, `end`, `summary`.
- Per eventi con orario, `start`/`end` sono datetime ISO: convertiti con
  `as_datetime` + `as_local` prima della formattazione `%H:%M`.
- `end_date_time` è esclusivo: si usa `today_at('00:00') + timedelta(days=1)`.
