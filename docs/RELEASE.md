# v0.1.0 — Hybrid Smart Home Demonstrator

Use the [integration rules](INTEGRATION_RULES.md) and distinguish [module assessment](STUDENT_PROJECT_GUIDELINES.md) from platform release gates.

Proposed release gate. No implementation or lab validation has occurred.

## Saved scenario

Use one logical temperature node, a virtual motion sensor, virtual light and virtual cooling fan. Connect through an access point model to a shared MQTT broker. A read-only adapter maps the selected temperature source to the same observation topic. Keep the broker outside the modeled radio segment. Monitor source age, quality, event IDs, rule decisions and confirmed virtual states.

```json
{
  "scenario":"home-01",
  "nodes":["room.temp","room.motion","room.light","room.fan","net.ap"],
  "links":[["room.temp","net.ap"],["room.motion","net.ap"],["room.light","net.ap"],["room.fan","net.ap"]],
  "topic":"home/room/temp",
  "rules":["cooling-v1","motion-light-v1"],
  "seed":42
}
```

This excerpt omits layout, plugin pins and port details. Save those with the full fixture. Cooling starts off. For fresh good readings turn on at or above 28 °C and off at or below 26 °C. Hold between thresholds. Motion drives the light. Mark temperature stale after three seconds without an update and turn virtual cooling off.

## Paired trial

1. Save and reload the scenario. Record graph and rule digests. With simulated input 25, 29, 27, 25 °C expect fan demands 0, 100, 100, 0 percent. Verify both motion transitions. Repeat with the same seed.
2. Stop the virtual publisher. Bind only the temperature source to an authorized ESP32 with a compatible external sensor and read-only access. Check topic, units, one-second sampling target and freshness. Disable retained stale input.
3. Collect at least 30 fresh physical samples. Verify identical graph and rule digests, one active source, and correct decisions against the same rule oracle using actual readings. Replay recorded values offline to compare decisions. A live threshold crossing is optional.
4. Disconnect the board. Verify stale indication and safe virtual output at timeout. Record zero physical writes, release the binding and restore the virtual source.

Retain the saved scenario, separate overlays, sanitized traces and signed review of deviations. A fixture-only rehearsal cannot pass the physical gate. Automated discovery, full twin services and general orchestration are deferred.

## Optional supervised output

Use only authorized low-voltage hardware after a risk review. Document voltage, current, duty and duration limits, an independent cutoff, emergency stop and measured watchdog timeout. Prove safe disconnect on a dummy load first. Default to disarmed on startup, fault and reconnection. Exclude the extension if any control is unavailable.
