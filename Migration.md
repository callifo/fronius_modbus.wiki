# Migration

## Coming from 0.3.x

The integration uses the same `fronius_modbus` domain. Install it over the
earlier integration (see [[Installation and Setup]]) and restart; existing
entries are migrated on the first start. What changes is checked against
0.3.3 and 0.3.4. Breaking changes are listed in the
[CHANGELOG](https://github.com/callifo/fronius_modbus/blob/main/CHANGELOG.md).

### What stays

- Entity IDs, unique IDs, history and statistics, and existing options.
- A title you gave the entry.
- Port and inverter address of an entry set up with 0.2.x.
- The role you chose, for an entry from 0.3.2 or later. An older
  entry, or one without a stored role, takes the technician role when a
  technician token is stored, otherwise the customer role.
- Both entities where two of them shared a unique id, and the sensors of MPPT
  strings that are dark at the update.
- The module temperatures of 0.3.3 and later (`AC Module Temperature`,
  `DC Module Temperature`, `Battery Module Temperature`); they continue as
  `AC module 1 temperature`, `DC module temperature (3)` and
  `DC or battery module temperature`.
- The entities whose unique ids the 0.3.4-rc2 pre-release wrote in
  lowercase. Where that version left the earlier entity beside its own, the
  earlier one is kept with its history; the other goes.

Coming straight from 0.2.7 or older, the MPPT and storage module sensors
(`mppt1_power`, `mppt1_lfte` and the like) come back under new entity IDs, as
they did with 0.2.8.

### Enum states are keys now

Select options and sensor states are lowercase keys, shown translated in the
interface: `Auto` became `auto`, `Charge from Grid` became `charge_from_grid`,
`On grid operating` became `on_grid_operating`, `Enabled`/`Disabled` became
`enabled`/`disabled`. The rule is lowercase with every run of other
characters replaced by `_`. Update automations and templates that compare
against the old texts (`is_state(..., "Auto")`,
`option: "Charge from Grid"`).

### Connection and data

- **Minimum Home Assistant version 2026.9.0.**
- No Modbus connection of its own: the integration asks Home Assistant's
  built-in `modbus` integration for a unit on a shared connection, so it can
  run beside other integrations that talk to the same inverter.
- Registers are decoded from the SunSpec model definitions, including
  sentinel values and scale factors.
- The Web API is polled on its own interval (default 60 s) instead of once per
  Modbus poll.
- An energy total still ignores a drop and an implausible jump, but accepts a
  genuine counter reset after three readings that agree; the earlier
  integration refuses every lower value for good.
- A control set to the value the inverter already holds writes nothing.
  Selecting the storage mode that is already selected still resets its limits.
- The meter is read right after the inverter, so a load step between the two
  reads no longer shows in `Load` as a spike (see [[How Data Updates]]).
- If the inverter does not answer when Home Assistant starts, Home Assistant
  tries the setup again until it answers. The earlier integration gave up.
- A device the inverter no longer reports, such as a removed meter, can be
  deleted on its device page.
- `Load` can be negative: with other generation behind the grid meter that the
  inverter does not see, it is the household's consumption minus that
  generation. Up to 0.3.3 it stopped at 0 W.

### Setup and security

- The checkbox "Restrict Modbus to this IP" became the option **Modbus IP
  restriction** with three choices (see
  [Installation and Setup](Installation-and-Setup#modbus-ip-restriction));
  the default keeps the inverter's setting. The earlier integration lifted the
  restriction whenever the box was unchecked, and a checked box replaced the
  allowed hosts with Home Assistant's address; allowing Home Assistant now
  adds its address to the hosts already allowed while the restriction is on.
  While it is off, Home Assistant's address becomes the only allowed host. Migrated entries keep their
  choice: checked becomes "restrict and allow this Home Assistant",
  unchecked becomes "keep".
- Enabling Modbus TCP keeps the RS485 ports' roles and Modbus RTU served
  alongside TCP. The earlier integration wrote a fixed block that moved both
  RS485 ports to master and turned RTU served alongside TCP into TCP alone.
  It also switched the SunSpec model type from `float` to `int + SF` without
  asking. The setup now asks first while the inverter's Modbus is on (see
  [[Installation and Setup]]).
- The stored Web API token is readable by Home Assistant only, and deleted
  once no entry uses its host and role. The earlier integration left it
  readable for other users of the system.
- Log lines no longer name the inverter's address.
- The Web API login is optional (see [[Web API]]).
- The inverter is discovered over mDNS, and an entry set up by IPv4 address
  follows it to a new address.

### Battery

- The SoC window follows the inverter's own switch: `SoC Maximum` and the new
  `SoC Minimum (Web API)` are writable while the new `Web API SoC mode` is
  *Manual*. The earlier integration tied them to
  `Self-consumption optimisation`.
- `Grid charge power` and `Grid discharge power` convert watts with `WChaMax`
  too, and only without it with their own rate maximum; the earlier
  integration wrote each against the opposite one. If `WChaMax` and the two
  maximums are not all the same, check the values your automations set.
- `PV charge limit` and `Discharge limit` convert watts with `WChaMax`, the
  reference Fronius documents, instead of the battery's nameplate rating. If
  the two differ, check the values your automations set.
- `Target feed in` and `Export soft limit` have no fixed bound any more; the
  earlier integration stopped at ±20000 W and 15000 W. While the inverter's
  hard limit or protection limit is switched on, the soft limit goes up to that
  value, as the inverter requires.

### New names

These entities show a new name; their entity IDs stay, so automations keep
working:

| 0.3.3 | Now |
|---|---|
| Battery API mode | Self-consumption optimisation |
| Core storage control mode (inverter) | Control mode |
| Events | Event severity |
| Max charging power | Charge/discharge reference power |
| SoC Minimum | Modbus storage reserve |
| Temperature | Internal temperature |
| AC Module Temperature | AC module 1 temperature |
| DC Module Temperature | DC module temperature (3) |
| Battery Module Temperature | DC or battery module temperature |

### New entities

- Component sensors from the inverter's web interface: module temperatures,
  fans, per-phase AC power, output power limit, grid validity, feed-in point
  voltages, operating time, power stage firmware, battery state of health and
  more. Some of them are off by default.
- The per-phase import and export energy of the smart meter, off by default.
- The state of the energy management outputs, off by default.
- `Throttle reason`, `Web API SoC mode`, `SoC Minimum (Web API)`, and the
  inverter's events (see [[Events and Throttling]]).
- A diagnostics download with the raw SunSpec register map.

## Coming from redpomodoro/fronius_modbus

The last release of [redpomodoro/fronius_modbus](https://github.com/redpomodoro/fronius_modbus)
is 0.1.9. Since November 2026 the HACS catalog lists this integration in its
place. The domain is the same, so the entry is taken over and its entities
move along: they keep their entity ids and history, and the devices keep their
area, name and automations.

- The four MPPT sensors get new entity ids (`mppt_module_0_dc_power`,
  `mppt_module_0_lifetime_energy` and the same for module 1). If you renamed
  the inverter device, the four storage charging and discharging sensors get
  new ids too. Their statistics move with them, but automations and dashboards
  that use the old ids need updating.
- These new ids are made from the sensor names in Home Assistant's language.
  On a German system, for example, they read
  `mppt_modul_0_dc_leistung`, and the four storage sensors get new ids as well
  (`speicher_ladeleistung` and the like).
- `storage_power` has no successor and is removed. Use the separate charging
  and discharging power sensors instead.
- An entry from 0.1.9 has no web login. Home Assistant asks for one after the
  update; the entities that need it appear once you have logged in.
- Update straight to this version. Going through 0.3.x removes most of the old
  entities, and they cannot be brought back afterwards. Only their history can
  be copied, see below.

### Switch to this repository

Home Assistant 2026.11 and later shows the repair *Repository removed from the
catalog* and asks you to uninstall redpomodoro/fronius_modbus. **Do not
uninstall it, and do not delete the integration under Devices & services.**
Deleting it can lose entities and history. Do this instead:

1. Take a backup.
2. Delete only the folder `config/custom_components/fronius_modbus`, for
   example with a file editor, Samba or SSH. Home Assistant can keep running.
3. Restart Home Assistant. The repair is gone. The integration does not load
   yet. Leave it as it is.
4. In the Marketplace, search for *Fronius Modbus* (callifo/fronius_modbus) and
   download it.
5. Restart Home Assistant. The entry is updated, and updates come from the
   Marketplace from now on.

If you replaced the folder by hand earlier, the Marketplace still counts it as
redpomodoro's and offers no updates. The same five steps fix that.

With HACS on Home Assistant 2026.9 or 2026.10, remove the old repository in
HACS first, then download this one, then restart. HACS deletes the shared
folder when it removes a repository, so the other order deletes the new files.

### If you already deleted 0.1.9

From 1.4.0b3, setting the inverter up again takes over what the deleted 0.1.9
entry left behind. This works only for the first setup, only while there is
no other entry of this integration, and only if one deleted entry left
entities behind: with two, nothing is taken over. An entry that is already set up takes
nothing over later, even after an update. Do it within 30 days: Home Assistant
may remove what was left behind after that.

- The entities keep their entity ids, names, areas and history. As in the
  update above, the MPPT sensors get new entity ids, in Home Assistant's
  language, and `storage_power` is removed.
- The devices can start new: where 0.1.9 could not be loaded any more, as on
  Home Assistant 2026.7 and later, deleting it does not finish cleanly. Set
  their names and areas again, and update automations that use them.
- If it is unclear which smart meter 0.1.9 read, for example with two meters,
  the meter's entities are not taken over.
- After a restart Home Assistant may bring the deleted 0.1.9 entry back, and
  setting the inverter up again stops with *already configured*. If you
  uninstalled the old repository in between, its entities are gone. From 1.4.2
  they come back with their history, also beside another entry, unless the
  entry was already set up with an earlier 1.x version.

### If you already went through 0.3.x

Many entities then have new entity ids, and their history stays under the old
ones. [HA Merge Sensor History](https://github.com/mayerwin/HA-Merge-Sensor-History)
copies it from an old id to a new one, so you do not have to edit the database
yourself. Take a backup first, and run **Preview** before the import.

The first part of an id comes from the device name and can differ between old
and new, for example `battery_storage_` and `byd_battery_box_premium_hv_`. The
tool's **Show deleted/disabled entities** lists your old ids. For sensors with
statistics the rest of the id stays, with these exceptions:

| Old id ends in | New id ends in |
|---|---|
| `primary_meter_1_...` | `meter_1_...` |
| `mppt1_power` | `mppt_module_0_dc_power` |
| `mppt1_lifetime_energy` | `mppt_module_0_lifetime_energy` |
| `mppt2_power` | `mppt_module_1_dc_power` |
| `mppt2_lifetime_energy` | `mppt_module_1_lifetime_energy` |
| `temperature` | `inverter_temperature`, needs the web login |
| `storage_power` | None, use `storage_charging_power` and `storage_discharging_power` |

## Entries without a valid login

Entries created with older Modbus-only versions are migrated with safe
defaults and keep working. If an entry has no valid stored Web API token for
its host and role, Home Assistant asks for a new login on the integration
(*Reauthentication required*): choose the role and enter its password, or
choose *Without the web API*. Host, intervals and the Modbus IP restriction
stay as they are; change them with *Reconfigure*. Logging in again with a role
also writes the inverter's Modbus settings, as the setup does (see [[Web API]]),
including the Modbus IP restriction the entry has.

Until then such an entry does not poll the inverter's web interface at all:
the component sensors and events are missing too, and only the first smart
meter is read.
