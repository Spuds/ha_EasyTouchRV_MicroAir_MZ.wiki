# Set Location Service
The `micro_air_easytouch_mz.set_location` service can be called in Home Assistant automation to send GPS coordinates to your MicroAir device.  Setting the GPS coordinates will update the weather icon on the thermostats faceplate. Although the coordinates update quickly, it can take some time (up to 30min in testing) to see the faceplate change, mostly likely due to the refresh interval set in the cloud service.

## Basic Usage examples

### Dynamic Location (Mobile Device Tracking)
```
- alias: "Update Thermostat When RV Moves"
  trigger:
    - platform: state
      entity_id: device_tracker.my_phone
  condition:
    - condition: template
      value_template: "{{ trigger.to_state.attributes.latitude is defined }}"
  action:
    - service: micro_air_easytouch_mz.set_location
      data:
        address: "AA:BB:CC:DD:EE:FF"
        latitude: "{{ trigger.to_state.attributes.latitude }}"
        longitude: "{{ trigger.to_state.attributes.longitude }}"
```
### Using Home Assistants Location
```
- alias: "Sync Thermostat Location with RV"
  trigger:
    - platform: time
      at: "06:00:00"  # Update daily at 6 AM
  action:
    - service: micro_air_easytouch_mz.set_location
      data:
        address: "AA:BB:CC:DD:EE:FF"
        latitude: "{{ state_attr('zone.home', 'latitude') }}"
        longitude: "{{ state_attr('zone.home', 'longitude') }}"
```
---
# Debug Services / Developer Console
The integration provides several developer services for debugging and testing the device protocol. These services allow direct manipulation of device settings and inspection of protocol responses. Use at your own risk.

## Send raw mode and fan speed commands (test_set_mode)
Send raw mode integers and fan speed values directly to a zone, bypassing normal climate entity logic. Useful for testing mode availability, fan speed configurations, and device behavior.

### Test Specific Mode by MAC Address
```yaml
service: micro_air_easytouch_mz.test_set_mode
data:
  address: "AA:BB:CC:DD:EE:FF"
  zone: 0
  mode: 2  # Cool mode
  power: 1
```
### Test Mode via Entity ID
```yaml
service: micro_air_easytouch_mz.test_set_mode
data:
  entity_id: climate.easytouch_zone_0
  zone: 0
  mode: 8  # Auto mode
```
### Test Fan Speeds
```yaml
service: micro_air_easytouch_mz.test_set_mode
data:
  address: "AA:BB:CC:DD:EE:FF"
  zone: 1
  mode: 2  # Cool mode
  coolFan: 2  # High speed
```
### Power Off Zone
```yaml
service: micro_air_easytouch_mz.test_set_mode
data:
  address: "AA:BB:CC:DD:EE:FF"
  zone: 0
  power: 0  # Power off without changing mode
```

## Request and inspect device status responses (test_get_status)
Request device status and log the raw protocol response. Useful for inspecting device state, verifying zone configurations, and debugging protocol parsing.
When not provided `type` defaults to `Get Status`

### Get Device Status
```yaml
service: micro_air_easytouch_mz.test_get_status
data:
  address: "AA:BB:CC:DD:EE:FF"
  zone: 0
```
### Custom Command Type
```yaml
service: micro_air_easytouch_mz.test_get_status
data:
  address: "AA:BB:CC:DD:EE:FF"
  zone: 0
  type: "Get Config"  # Custom command type
```
### Debug Log Output Example
```
INFO: Parsed response for 'Get Status' zone 0 from device AA:BB:CC:DD:EE:FF:
INFO:   Available zones: [0, 1, 2]
INFO:   Zone 0 data: {'mode': 2, 'temp': 72, 'target': 68, 'fan': 128}
DEBUG: Raw bytes: b'{"Z_sts": [...], "PRM": [0, 8, 75, 72], ...}'
```
---
## Send arbitrary Change commands (test_send_changes)
Send arbitrary Change commands with custom key-value pairs. Most flexible service for protocol exploration and testing undocumented features.

### Test Custom Temperature Setpoint
```yaml
service: micro_air_easytouch_mz.test_send_changes
data:
  address: "AA:BB:CC:DD:EE:FF"
  zone: 0
  changes:
    cool_sp: 68
    heat_sp: 72
```
### Test Multiple Parameters
```yaml
service: micro_air_easytouch_mz.test_send_changes
data:
  entity_id: climate.easytouch_zone_1
  zone: 1
  changes:
    mode: 2
    coolFan: 128
    cool_sp: 70
    power: 1
```
### Zone Configuration Test
```yaml
service: micro_air_easytouch_mz.test_send_changes
data:
  entity_id: climate.easytouch_zone_0
  zone: 0
  changes:
    zone: 0
    mode: 8
    autoFan: 64
    autoCoolSP: 68
    autoHeatSP: 72
```
### Command Structure
The service constructs JSON commands like:

```json
{
  "Type": "Change",
  "Changes": {
    "zone": 0,
    "mode": 2,
    "coolFan": 128,
    "cool_sp": 68
  }
}
```

# Logging

Enable debug logging to see detailed protocol information:

```yaml
# configuration.yaml
logger:
  logs:
    custom_components.micro_air_easytouch_mz: debug
```

## Best Practices

1. **Test One Parameter at a Time**: Isolate changes to identify issues
2. **Verify with test_get_status**: Always check actual device state after commands
3. **Monitor Logs**: Watch for connection errors or protocol issues
4. **Respect Device Limits**: Check MAV/FA/SPL configurations before testing modes/speeds

## Common Debugging Workflow

```yaml
# 1. Get current status
service: micro_air_easytouch_mz.test_get_status
data:
  entity_id: climate.easytouch_zone_0
  zone: 0

# 2. Send test command
service: micro_air_easytouch_mz.test_set_mode
data:
  entity_id: climate.easytouch_zone_0
  zone: 0
  mode: 2
  coolFan: 2

# 3. Verify change applied
service: micro_air_easytouch_mz.test_get_status
data:
  entity_id: climate.easytouch_zone_0
  zone: 0
```