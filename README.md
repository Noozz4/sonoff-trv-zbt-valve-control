# SONOFF TRV-ZBT valve position control with Zigbee2MQTT and Home Assistant

On one SONOFF TRV-ZBT running firmware **1.1.6**, we changed the reported valve opening from **50% → 25% → 75% → 40% → 60% → 80% → 90%**. No intermediate 0% reading appeared between these steps.

The trick was to set the position for the **next** thermostat state, then change the temperature setpoint to make the thermostat enter that state. This worked even when the idle position was higher than the heating position.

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
