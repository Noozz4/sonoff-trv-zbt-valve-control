# SONOFF TRV-ZBT valve position control with Zigbee2MQTT and Home Assistant

On one SONOFF TRV-ZBT running firmware **1.1.6**, we changed the reported valve opening from **50% → 25% → 75% → 40% → 60% → 80% → 90%**. No intermediate 0% reading appeared between these steps.

The trick was to set the position for the **next** thermostat state, then change the temperature setpoint to make the thermostat enter that state. This worked even when the idle position was higher than the heating position.

## Set an opening from Home Assistant

[**Import the script blueprint**](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FNoozz4%2Fsonoff-trv-zbt-valve-control%2Fblob%2Fmain%2Ftrv_zbt_position.yaml) · [Review the YAML](trv_zbt_position.yaml)

**Experimental.** The switching method was tested on one physical TRV. We validated the actions in Home Assistant, simulated both modes locally and ran the Battery Saver sequence with real entity bindings on one TRV-ZBT using raw feedback. Supervise the first run. A nonzero idle position can keep heating the room. A zero command can leave both positions at zero. Settings persist if Home Assistant stops.

### Setup

1. Use a SONOFF TRV-ZBT with firmware 1.1.6, Zigbee2MQTT, the Home Assistant MQTT integration and Celsius units. Record your original settings. Disable adaptive control, select manual **Heat** and pause any conflicting automations. Leave the room temperature sensor active.
2. Enable the **Valve opening** diagnostic sensor if Zigbee2MQTT exposes it. Otherwise create the raw MQTT sensor below. Check that the sensor reports a number from 0 to 100. Do not select either of the two configurable position numbers as feedback.
3. Import the blueprint and create one script per valve under **Settings → Automations & scenes → Blueprints**. For a manual install, save the YAML as `config/blueprints/script/Noozz4/trv_zbt_position.yaml` and reload scripts.
4. Select the thermostat, heating position, idle position, smart temperature control and opening sensor for **the same device**. Enter the exact MQTT state topic, for example `zigbee2mqtt/Radiator`. Enable the native option only for the native sensor. A standalone raw sensor cannot be matched to the device automatically.
5. Choose low and high setpoints comfortably below and above the current room temperature. Allow for thermostat hysteresis. Choose a normal manual setpoint for Release. Save the script and replace the example entity ID below with yours.

### Battery Saver

Enable **Battery Saver** when creating or editing the script. It defaults to off for compatibility. Re-import the blueprint to update an existing installation. The public action still accepts a whole percentage from 0 to 100.

- **Minimum interval** defaults to 60 seconds after the opening sensor last changed. Requests above zero inside that interval are skipped, with a reason in the script trace. They are not retried automatically. Use 0 seconds to disable this limit. A sensor update after startup can also start the interval.
- **Zero and Release** bypass the interval. They still require the normal safety checks and can take time to complete. Zero is a control request, not an emergency shutoff.
- **Fewer writes.** A matching opening and active setting need no new command. If the inactive setting already matches, the script only switches the setpoint.
- **Fewer reads.** With valid feedback the script uses the current sensor value, then waits up to 25 seconds for the expected state, setpoint and opening. If needed, it sends one read per transition and waits up to nine more seconds. Missing initial feedback can trigger one initial read. Release includes a final check. Independent polling automations can still generate Zigbee traffic.

Use reliable, up-to-date feedback. A stale numeric sensor can suppress a needed command. Monitor the first run, especially if using a standalone MQTT sensor. This mode aims to reduce redundant traffic and motion. We have not measured power consumption or battery lifetime.

#### Physical test with the 60-second interval

These are service calls recorded in the script traces. The installation already polled the opening about 15 seconds after a change of heating state. Independent automation traffic is excluded.

| Request | Reported result | Position writes | Setpoint writes | Script MQTT reads |
|---|---:|---:|---:|---:|
| 10% from closed | 10% | 1 | 1 | 0 |
| 10% again inside interval | 10% | 0 | 0 | 0 |
| 11% inside interval | 10% | 0 | 0 | 0 |
| 11% after interval | 11% | 1 | 1 | 0 |
| 10% after interval | 10% | 0 | 1 | 0 |
| 0% immediately afterwards | 0% | 2 | 1 | 0 |

The return to 10% reused the stored heating position. Closure was confirmed about 22 seconds after the zero request. These timings include feedback latency. The trial used the blueprint sequence expanded with test inputs and manual Heat mode. The device was restored to its previous settings afterwards.

### Run

In **Developer Tools → Actions**, run one call at a time. Wait for the script to finish and check the reported opening before the next request. Home Assistant runs calls in order, with up to 10 running and queued combined. Avoid bursts. A queued close must wait for earlier calls.

```yaml
action: script.radiator_valve
data:
  position: 35
```

Use a whole percentage from **0 to 100**. A request changes the inactive position and switches the thermostat state using the configured low or high setpoint. For zero from an already open idle state, the script first requests heating at the current opening, then switches to idle at zero. After closure it sets both positions to zero. This special sequence is simulation-tested only.

**Release** returns to manual Heat with 100% heating, 0% idle and the configured normal setpoint. It may close the valve first. It does not restore an earlier schedule, custom limits or adaptive mode. Restore those separately if needed.

```yaml
action: script.radiator_valve
data:
  release: true
```

This is a one-shot command. It does not continuously maintain the requested percentage. A room temperature change can switch the thermostat back to the other position. In particular, a high idle position may deliver heat above the target temperature. Do not use this as unattended temperature control.

### Feedback and recovery

The script checks the number setting, thermostat action, setpoint and opening sensor. With Battery Saver off, it requests up to eight position reads per transition. MQTT state can be cached. A matching value alone cannot prove a fresh response or physical movement.

If a transition fails, the script attempts to restore 100/0 and the normal setpoint, then signals an error. Check the script trace and the actual device. A disconnected device, stopped script or Home Assistant restart can prevent recovery. If necessary, manually restore both position numbers and the normal temperature, then verify the opening after a state transition. A setting change alone may leave the old position active.

### Optional raw MQTT sensor

Skip this section for native feedback. Otherwise merge this entry into the existing `mqtt.sensor` list in `configuration.yaml`, change the topic to match the valve and give each sensor a distinct unique ID. Reload MQTT YAML or restart Home Assistant. The sensor may initially be unknown. The script requests a reading before the first change. To test it independently, publish the read payload in [Reading the valve opening](#reading-the-valve-opening).

```yaml
mqtt:
  sensor:
    - name: Radiator valve opening
      unique_id: radiator_trv_zbt_opening
      state_topic: "zigbee2mqtt/Radiator"
      unit_of_measurement: "%"
      state_class: measurement
      value_template: >-
        {% set raw = value_json.get('trv_position_raw') %}
        {% set x = raw.get('24640') if raw is mapping else none %}
        {{ x if x is number and 0 <= x <= 100 else none }}
```

## What we measured

- SONOFF **TRV-ZBT**, firmware 1.1.6 (OTA file version 4358), Zigbee2MQTT 2.14.4, Home Assistant, external temperature sensor.
- Manual heat mode, adaptive control (`smart_temperature_control`) off. The room sensor reported 19.6 °C throughout the alternating test.
- We read the valve opening reported by the TRV independently of the two position settings. We sampled roughly every 1.4 seconds during transitions and confirmed each target in three consecutive readings.
- The reported percentage describes valve position. We did not independently measure stem travel, water flow or heat output. A brief movement between samples could go undetected.

## Reproduction

**Supervise the test.** A nonzero idle position can keep a radiator hot even when Home Assistant says `idle`. Record the original mode, setpoint, both valve positions and adaptive control setting first. Keep a way to restore control if communication fails. Avoid running this test unattended or in a rapid loop.

1. With adaptive control disabled, start in manual heat mode with the thermostat idle and the valve closed. Leave the external sensor active.
2. While idle, write the desired next opening to `heating_valve_position`. Confirm the setting, then raise the temperature target enough to start heating.
3. While heating, write the next opening to `idle_valve_position`. Confirm the setting, then lower the temperature target enough to enter idle.
4. Repeat steps 2 and 3. Wait for the reported opening to settle each time. The thermostat state sometimes changed before the opening did. Stop on a timeout or device fault.
5. Restore the original position settings, setpoint, mode and adaptive control setting. Verify the readings directly. If restoring a closed idle position, check that the valve actually closes.

The setpoints below were temporary test values for this room. Choose values appropriate to your own room and thermostat hysteresis.

| Step | Heating % | Idle % | Target °C | Observed state | Reported opening |
|---:|---:|---:|---:|---|---:|
| 1 | **50** | 0 | 22 | Heating | 50% |
| 2 | 50 | **25** | 15 | Idle | 25% |
| 3 | **75** | 25 | 22 | Heating | 75% |
| 4 | 75 | **40** | 15 | Idle | 40% |
| 5 | **60** | 40 | 22 | Heating | 60% |
| 6 | 60 | **80** | 15 | Idle | 80% |
| 7 | **90** | 80 | 22 | Heating | 90% |

The bold value is the setting written before each transition. Step 6 is particularly useful. The thermostat switched to idle and the reported opening **increased** from 60% to 80%. Zigbee2MQTT recommends keeping the heating position higher than the idle position. We tested the reverse briefly to characterize the device.

## Reading the valve opening

Check for `valve_opening` in your device exposes. [Zigbee2MQTT converter change #14235](https://github.com/Koenkk/zigbee-herdsman-converters/pull/14235) documents the firmware gate and attribute. Our installed converter lacked that expose, so we used a read request on the MQTT topic `zigbee2mqtt/<friendly_name>/set` with this payload.

```json
{
  "read": {
    "cluster": "customSonoffTrvzbt",
    "attributes": [24640],
    "state_property": "trv_position_raw"
  }
}
```

Read `trv_position_raw["24640"]` from the device state topic after a fresh response. Decimal 24640 is attribute `0x6040`. Accept only numeric values from 0 to 100. Treat missing or invalid values as unknown. Cached MQTT values can be stale. Use short polling intervals only for supervised diagnostics.

## Comparison tests

- **Changing the active setting alone.** During continuous heating, we wrote 10%, 25%, 50%, 75%, 100% and 0%. The reported opening stayed at 100% during each observation window of roughly 13–24 seconds. Even a confirmed 0% setting did not immediately close the valve. Longer delays remain untested.
- **Returning to closed idle between steps.** With idle set to 0%, separate heating cycles reached 10%, 25%, 50%, 75% and 100%. With the heating position set to 0%, the valve stayed closed and the thermostat remained idle.
- **Built-in adaptive mode.** In a separate test at 17.8 °C, temperature targets of 18, 19, 21 and 18 °C produced 8%, 49%, 63% and 8% respectively. These are observations from one short run, not a calibration curve.

This is a single-device experiment. It does not establish a guaranteed positioning API, long-term reliability, battery impact or suitability for unattended control. If replicating, please include the exact model, firmware, converter version and the observed transition sequence.

[Zigbee2MQTT device reference for SONOFF TRV-ZBT](https://www.zigbee2mqtt.io/devices/TRV-ZBT.html)
