# Greywater Diversion System (Garden / Sewer)

This document describes a Home Assistant–controlled system that diverts household greywater to outdoor
irrigation by default, with the ability to divert to sewer on demand (tank
overflow, freeze protection, maintenance, or simply "send it away tonight").

Control works from three independent paths that stay in sync: a Home
Assistant dashboard toggle, a physical wall switch (Wattstopper), and a
Shelly local app.

This system exists to reuse household greywater for
outdoor irrigation instead of routing it straight to sewer, while retaining
an easy manual/automatic override to sewer when needed (e.g. using bleach in the laundry or cleaning products in the sink or shower ). 

## How it works

A 2-position motorized actuator (Intermatic PE24VA) physically routes the
greywater line to either an Aqua2use GWDD Home Greywater Filtration System or the sewer. The actuator
is powered by a 24VAC transformer and latched into position by a DPDT
latching relay (Omron PMY2K-US) — the relay holds its position with no
continuous power draw, and only needs a brief pulse on its Set or Reset coil
to flip. That pulse is supplied by a Shelly 2PM Gen4 smart relay
(`shelly2pmg4-48f6eeda7984`), which is configured with a 1-second auto-off
on each of its two outputs — so each output is a momentary trigger, not a
sustained on/off switch.

```
Wattstopper switch ──┐
                      ├──> Shelly 2PM Gen4 (output_0 = Garden, output_1 = Sewer)
HA input_boolean ─────┘         │  (1-second pulse, auto-off)
                                 ▼
                     Omron PMY2K-US latching relay (24VDC coil side)
                                 │
                                 ▼
                 Intermatic PE24VA actuator (24VAC side, self-cuts at travel end)
                                 │
                                 ▼
                      Garden irrigation  <——>  Sewer
```

Home Assistant tracks "declared intent" (which direction *should* be active)
in a single helper, `input_boolean.greywater_direction` — `on` = Garden,
`off` = Sewer. Two automations translate changes in that helper into a pulse
on the correct Shelly output. Two more automations sync the helper back to
match reality when the Wattstopper or the Shelly app is used directly,
bypassing the helper (see **Gotchas** below for why this part needed its own
fix).

## Parts list

**Documented / core:**
| Component | Model | Role |
|---|---|---|
| Aqua2use GWDD Home Greywater Diversion & Filtration - Grey Water Recycling System | GWDD | Filters greywater from house to remove contaminants such as hair, soap, fats, debris |
| Hi-Lo Sump Pump Switch | Ortis Electronic Adjustable Float Switch Controller with Stainless Steel Anti-Corrosion Dual Sensors | Replaces Aqua2Use internal electronics to give more control of pumping |
| Yolink Water Leak Sensor | Water Leak Sensor 2 | Prevents spills by allowing greywater output to be switched to sewer if greywater tank starts to overflow; exposed to HA as `binary_sensor.graywater_leak_sensor_moisture`, used in the Overflow Protection automation below |
| Smart relay | Shelly 2PM Gen4 (device `48f6eeda7984`) | Fires momentary pulses to the Omron relay's Set/Reset coils; configured with 1-second auto-off on each output |
| Latching relay | Omron PMY2K-US, 24VDC coil / DPDT contacts | Latches direction on a momentary pulse; holds position with no continuous power |
| Diverter actuator | Intermatic PE24VA, 24VAC | Physically moves the valve; has internal end-of-travel cutoff switches |
| Physical switch | Wattstopper LVSW-012 (momentary, 2-button w/ LED) | Manual wall control, wired directly to the Shelly's local inputs (not through HA) |
| (Doorbell) Transformer | 24VAC transformer | Powers the actuator side of the circuit |

**Supporting / typical for this install (not explicitly itemized in build notes — verify before ordering):**
- 24VDC power supply for the Shelly + Omron coil side
- 18–22 AWG low-voltage wire, length per your run
- Wire nuts or terminal blocks for Omron pin connections
- Junction box/enclosure for the Omron relay
- Wall plate/mounting bracket for the Wattstopper switch
- DIN rail, if panel-mounting the Shelly/relay

## Wiring diagram

![Wiring diagram](./wiring-diagram.png)

**⚠️ Known caveat:** during troubleshooting, the Omron relay pin labels on an
earlier version of this diagram (coil polarity on pins 13/14/10/11) were
found to not match the physical wiring that was actually working. The
diagram above has not been independently re-verified against the Omron
PMY2K-US datasheet since that finding — cross-check pin assignments against
the datasheet before wiring from this diagram alone.

## Shelly configuration

- `output_0` → wired to the Omron's **Set coil** (Garden)
- `output_1` → wired to the Omron's **Reset coil** (Sewer)
- Both outputs: **Auto-off after 1 second** (configured in the Shelly app,
  not in Home Assistant) — this is what makes each output a momentary pulse
  rather than a sustained switch. This setting is load-bearing: see Gotchas.
- Wattstopper LVSW-012 is wired directly to the Shelly's local switch
  inputs (SW1/SW2), **not** through Home Assistant — it operates the Shelly
  (and therefore the actuator) even if HA is down.

## Home Assistant configuration

### Helper
- `input_boolean.greywater_direction` — `on` = Garden, `off` = Sewer

### Automations

**Direction control** — fires the correct pulse when the helper changes:

```yaml
- id: '1782333782935'
  alias: Greywater Direction — Garden
  description: When greywater direction boolean turns on (Garden), pulse output_0
  triggers:
    - trigger: state
      entity_id: input_boolean.greywater_direction
      to: 'on'
  actions:
    - action: switch.turn_on
      target:
        entity_id: switch.greywater_shelly2pmg4_48f6eeda7984_output_0
  mode: single

- id: '1782333787849'
  alias: Greywater Direction — Sewer
  description: When greywater direction boolean turns off (Sewer), pulse output_1
  triggers:
    - trigger: state
      entity_id: input_boolean.greywater_direction
      to: 'off'
  actions:
    - action: switch.turn_on
      target:
        entity_id: switch.greywater_shelly2pmg4_48f6eeda7984_output_1
  mode: single
```

**Sync back** — keeps the helper (and dashboard card) honest when the
Wattstopper or the Shelly app changes the actuator directly, without going
through the helper first:

```yaml
- id: 'greywater_sync_garden'
  alias: Greywater Sync — Garden Detected
  description: Sync input_boolean when output_0 turns on (Wattstopper or otherwise)
  triggers:
    - trigger: state
      entity_id: switch.greywater_shelly2pmg4_48f6eeda7984_output_0
      to: 'on'
  condition:
    - condition: state
      entity_id: input_boolean.greywater_direction
      state: 'off'
  actions:
    - action: input_boolean.turn_on
      target:
        entity_id: input_boolean.greywater_direction
  mode: single

- id: 'greywater_sync_sewer'
  alias: Greywater Sync — Sewer Detected
  description: Sync input_boolean when output_1 turns on (Wattstopper or otherwise)
  triggers:
    - trigger: state
      entity_id: switch.greywater_shelly2pmg4_48f6eeda7984_output_1
      to: 'on'
  condition:
    - condition: state
      entity_id: input_boolean.greywater_direction
      state: 'on'
  actions:
    - action: input_boolean.turn_off
      target:
        entity_id: input_boolean.greywater_direction
  mode: single
```

The `condition` block on each sync automation is the important part — it
stops the automation from firing (and re-pulsing the relay) when the state
already matches, which is exactly what happens during a normal
card-triggered direction change. Without it, you get a feedback loop.

**Overflow protection** — forces Sewer regardless of current direction when a leak/overflow sensor trips:

```yaml
alias: Greywater | Overflow Prevention
description: Detects overflow and forces greywater to sewer.
triggers:
  - entity_id: binary_sensor.graywater_leak_sensor_moisture
    from: "off"
    to: "on"
    trigger: state
actions:
  - action: input_boolean.turn_off
    target:
      entity_id: input_boolean.greywater_direction
  - action: persistent_notification.create
    data:
      title: "⚠️ Greywater Overflow Alert"
      message: >-
        Overflow detected. Greywater diverted to sewer. Manual intervention
        required.
      notification_id: greywater_overflow_active
mode: single
```

**Nightly purge** — prevents contents of greywater filter from going septic by draining any residual greywater on a schedule if the pump has run since the last purge:

```yaml
alias: 💧 Nightly Greywater Purge
description: >-
  Drains residual greywater at 10:30 PM only if the pump has run since the
  last purge.
triggers:
  - trigger: time
    at: "22:30:00"
conditions:
  - condition: numeric_state
    entity_id: counter.counter_greywater_runs_since_dump
    above: 0
actions:
  - action: select.select_option
    target:
      entity_id: select.pump_control_mode
    data:
      option: "On"
  - delay: "00:01:00"
  - action: select.select_option
    target:
      entity_id: select.pump_control_mode
    data:
      option: "Off"
  - delay: "00:00:30"
  - action: counter.reset
    target:
      entity_id: counter.counter_greywater_runs_since_dump
  - action: select.select_option
    target:
      entity_id: select.pump_control_mode
    data:
      option: Auto
  - action: notify.mobile_app_pixel_9_pro
    data:
      title: Greywater System Update
      message: Nightly purge complete. Tank now empty.
mode: single
```

(Replace `notify.mobile_app_pixel_9_pro` with your own notify target.)

### Dashboard card

```yaml
type: custom:stack-in-card
title: Greywater System
mode: vertical
card_mod:
  style:
    ha-card $: >
      .card-header { font-weight: 300 !important; font-size: 20px !important;
      padding-bottom: 5px !important; }
    .: >
      ha-card { border: 2px solid #BDBDBD; border-radius: 12px; background:
      rgba(96, 125, 139, 0.02); --ha-card-header-color: #BDBDBD !important; }
cards:
  - type: entities
    state_color: true
    show_header_toggle: false
    card_mod:
      style: >
        ha-card { border: none; box-shadow: none; background: none; }
        #states > * { margin-top: -4px !important; margin-bottom: -4px !important; }
    entities:
      - type: custom:template-entity-row
        entity: binary_sensor.greywater_pump_active_filtered
        name: Greywater Pump Status
        state: "{{ 'On' if is_state(config.entity, 'on') else 'Off' }}"
        secondary: >-
          {% set last_run = states('sensor.greywater_pump_last_run') |
          as_datetime %} {{ relative_time(last_run) ~ ' ago' if last_run else
          'Never' }}
      - entity: sensor.graywater_leak_sensor_temperature
        name: Greywater Temperature
        card_mod:
          style: |
            :host {
              {% set temp = states(config.entity) | float(0) %}
              {% if temp < 40 %} --card-mod-icon-color: #2196F3;
              {% elif temp <= 75 %} --card-mod-icon-color: #4CAF50;
              {% elif temp <= 85 %} --card-mod-icon-color: #FFC107;
              {% else %} --card-mod-icon-color: #F44336;
              {% endif %}
            }
      - type: custom:template-entity-row
        entity: binary_sensor.graywater_leak_sensor_moisture
        name: Overflow
        state: "{{ 'OVERFLOWING' if is_state(config.entity, 'on') else 'Normal' }}"
        card_mod:
          style: >
            :host {
              --paper-item-icon-color: {{ '#f44336' if is_state(config.entity, 'on') else '#4caf50' }};
              {{ 'animation: blink 1s linear infinite;' if is_state(config.entity, 'on') }}
            } @keyframes blink { 0% { opacity: 1; } 50% { opacity: 0.3; } 100% {
            opacity: 1; } }
      - entity: select.pump_control_mode
        name: Pump Control Mode
      - entity: counter.counter_greywater_runs_since_dump
        name: Pump Cycles Since Last Purge
        icon: mdi:sync
      - type: custom:template-entity-row
        entity: input_boolean.greywater_direction
        name: Greywater | Garden
        icon: mdi:valve
        state: "{{ 'Garden' if is_state(config.entity, 'on') else 'Sewer' }}"
        card_mod:
          style: >
            :host {
              --card-mod-icon-color: {{ '#4CAF50' if is_state('input_boolean.greywater_direction', 'on') else '#F44336' }};
            }
```

Requires the `card-mod`, `stack-in-card`, and `template-entity-row` HACS frontend components.

## Gotchas (lessons learned the hard way)

These are the real bugs hit while building this — worth reading before you
wire your own copy, since several of them look like hardware faults but
aren't.

1. **"The automation looks symmetric but only works one direction" is
   usually not a wiring fault.** Before assuming hardware, check the
   automation trace timeline (Settings → Automations → trace) to confirm
   the action actually fired and for how long.

2. **Multiple independent control paths need an explicit sync step.** This
   system has three ways to change direction (HA helper, Wattstopper,
   Shelly app). Only the two sync automations above keep the HA helper
   honest when a non-HA path is used. Without them, the dashboard card will
   silently show the wrong direction after a manual switch — and the *next*
   card-driven command may appear to fail, when actually it's just
   re-confirming a state that was already correct.

3. **A latching relay fed by a momentary pulse should never be driven by a
   sustained "on" switch logic in HA.** Early iterations here tried mutual
   exclusion / failsafe automations that fought the Shelly's own 1-second
   auto-off, causing feedback loops that crashed the Shelly repeatedly.
   Once it was understood that the Omron only needs a brief pulse (and the
   Intermatic self-cuts at end of travel), those automations were deleted
   entirely — the Shelly's built-in auto-off is the only safeguard needed.

4. **Tracking actuator position via MQTT output state is unreliable across
   reboots.** An early design tracked position by listening for which
   Shelly MQTT output last reported "on." This breaks because the Shelly
   republishes its last known output state on reconnect/boot — which can
   silently flip the tracked position with no physical movement at all.
   The `input_boolean` + explicit sync-automation approach above avoids
   this because it only reacts to real `off → on` transitions.

5. **A Home Assistant `input_select` with options as a single combined
   string** (e.g. `"open, closed"` as one option instead of two separate
   options `open` and `closed`) will silently break every automation that
   checks against those values — watch for this if porting/adapting
   automations from an older install.

6. **MCP/Claude tool access to Home Assistant can drop mid-session** on
   long troubleshooting sessions; if debugging stalls because tool calls
   stop working, that's a known failure mode, not a sign the underlying fix
   is wrong.

## Photos

**Controller enclosure** — Shelly 2PM Gen4 and Omron PMY2K-US relay, in a
weatherproof box in the crawlspace:

![Greywater controller electronics](./images/greywater-controller-electronics.jpg)

**Wattstopper switch** — custom Garden/Sewer wall plate (custom panel from an
Etsy vendor), wired directly to the Shelly's local inputs:

![Wattstopper switch with custom Garden/Sewer panel](./images/wattstopper-switch.jpg)

**Home Assistant dashboard card** — the Greywater System card described
above, as it actually looks in the HA frontend:

![Home Assistant Greywater System dashboard card](./images/ha-dashboard-card.jpg)

**Aqua2use GWDD unit** — the greywater filtration unit, above ground before
burial:

![Aqua2use GWDD greywater filtration unit](./images/aqua2use-unit.jpg)

**Aqua2use GWDD, installed** — buried in place next to the foundation, with
the "Nonpotable reclaimed water" warning label and inlet/outlet plumbing
visible:

![Aqua2use GWDD installed in the ground](./images/aqua2use-installed.jpg)

**Ortis Water Level Controller** — Hi-Lo float switch controller, used in
place of the Aqua2use's internal electronics for finer control over pump
cycling:

![Ortis Water Level Controller](./images/ortis-water-level-controller.jpg)

## License

MIT License 2026
