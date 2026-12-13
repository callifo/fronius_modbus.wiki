# Examples

## Use cases

- **Dynamic electricity prices:** charge the battery from the grid in the
  cheap hours (`Charge from Grid` with `Grid charge power`) and keep it from
  discharging while the price is low (`Block Discharging`).
- **Negative prices or an export cap:** limit the inverter's output with
  `AC limit enable` and `AC limit rate`, or, with the technician role, only
  the feed-in with the export soft limit. Setting the export soft limit also
  switches it on; switch it off in the inverter's web interface. On a GEN24
  it needs export limitation switched on in the inverter (*Power Control* on
  its Export Limitation page). On a Datamanager without a meter it limits what
  the system generates, not only the feed-in (see
  [On a Datamanager](Installation-and-Setup#on-a-datamanager-snapinverter)).
- **Keeping energy for later:** hold the battery for the evening or for backup
  power with `Block Discharging`, the `Modbus storage reserve` (it applies in a
  Modbus storage mode, not in `Auto`), or the `Backup reserve` of the
  inverter's own battery management.
- **Monitoring:** household load, grid power per phase, battery state of
  charge and state of health, module temperatures and fans, and why the
  inverter throttles, all without a cloud connection.
- **Modbus only:** read the inverter and steer the battery over Modbus without
  handing Home Assistant a web password (see [[Web API]]).

## Automations

The automations below go into `automations.yaml`, as items of its list. The
entity IDs are examples; take yours from *Settings → Devices & services →
Entities*. The storage mode is set first, then the value it uses: a mode
change resets its rate (see [[Battery Control]]). Each automation sets the
storage mode or the AC limit on its own; used together, the last one to run
wins, so combine them into one automation that decides which comes first.

### Charge from the grid at night

Charge the battery from the grid at night, and hand it back to the inverter
in the morning:

```yaml
- id: fronius_battery_grid_charge_night
  alias: "Battery: charge from the grid at night"
  triggers:
    - trigger: time
      at: "02:00:00"
  actions:
    - action: select.select_option
      target:
        entity_id: select.fronius_storage_control_mode
      data:
        option: charge_from_grid
    - action: number.set_value
      target:
        entity_id: number.fronius_grid_charge_power
      data:
        value: 3000
- id: fronius_battery_back_to_auto
  alias: "Battery: back to automatic"
  triggers:
    - trigger: time
      at: "05:00:00"
    # Home Assistant or the select was down at 05:00.
    - trigger: homeassistant
      event: start
    - trigger: state
      entity_id: select.fronius_storage_control_mode
      from: unavailable
  conditions:
    - condition: time
      after: "05:00:00"
      before: "02:00:00"
    - condition: state
      entity_id: select.fronius_storage_control_mode
      state: charge_from_grid
  actions:
    - action: select.select_option
      target:
        entity_id: select.fronius_storage_control_mode
      data:
        option: auto
```

Set the grid charge power to a multiple of 10 W (see
[Battery Control](Battery-Control#charging-from-the-grid)).

### Hold the battery while the car charges

Keep the battery from discharging into the car while it charges:

```yaml
- id: fronius_battery_hold_for_car
  alias: "Battery: hold while the car charges"
  triggers:
    - trigger: state
      entity_id: binary_sensor.car_charging
      to: ["on", "off"]
      # A sensor coming back after a restart is no end of charging.
      not_from: ["unavailable", "unknown"]
  actions:
    - action: select.select_option
      target:
        entity_id: select.fronius_storage_control_mode
      data:
        option: "{{ 'block_discharging' if trigger.to_state.state == 'on' else 'auto' }}"
```

### Output off at negative prices

Switch the inverter's output off while the price is negative. `AC limit rate`
limits everything the inverter puts out, not only the feed-in, so the house
then draws from the grid, which a negative price pays for. The automation
compares the price whenever it changes and again after a restart, a reload of
the automations or of the integration, so it never waits for the next
crossing of zero; an unavailable price restores the output. It owns the AC
limit: whenever the price is not negative it switches off an AC limit set by
other means.

```yaml
- id: fronius_inverter_negative_price
  alias: "Inverter: off at negative prices"
  mode: restart
  triggers:
    # "to: null" leaves out changes of the price's attributes only.
    - trigger: state
      entity_id: sensor.electricity_price
      to: null
    - trigger: homeassistant
      event: start
    - trigger: event
      event_type: automation_reloaded
    - trigger: state
      entity_id:
        - select.fronius_ac_limit_enable
        - number.fronius_ac_limit_rate
      from: unavailable
  actions:
    - choose:
        - conditions:
            - condition: numeric_state
              entity_id: sensor.electricity_price
              below: 0
          sequence:
            # The rate first: enabling first would apply the old limit for a moment.
            - action: number.set_value
              target:
                entity_id: number.fronius_ac_limit_rate
              data:
                value: 0
            - action: select.select_option
              target:
                entity_id: select.fronius_ac_limit_enable
              data:
                option: enabled
        - conditions:
            - condition: state
              entity_id: select.fronius_ac_limit_enable
              state: enabled
          sequence:
            - action: select.select_option
              target:
                entity_id: select.fronius_ac_limit_enable
              data:
                option: disabled
```

### Notify on inverter errors and warnings

Send a notification for every error or warning the inverter logs at the
customer level. For the technician and service levels, enable `Service event`
and add it to the target (see [[Events and Throttling]]).

```yaml
- id: fronius_inverter_event_notify
  alias: "Inverter: notify on errors and warnings"
  # Several events can come at once; the default mode would drop all but one.
  mode: queued
  max: 10
  triggers:
    - trigger: event.received
      target:
        entity_id: event.fronius_inverter_event
      options:
        event_type:
          - error
          - warning
  actions:
    - action: notify.notify
      data:
        title: "Inverter {{ trigger.to_state.attributes.event_type }}"
        message: >-
          {{ trigger.to_state.attributes.code }}:
          {{ trigger.to_state.attributes.text }}
```
