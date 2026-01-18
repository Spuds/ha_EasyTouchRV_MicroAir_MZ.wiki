# MicroAir EasyZone RV - Status Array Documentation

## Overview
The **PRM (Parameters)** array is a data structure included in the device get status response. It contains 4 elements that identify zone information, system state flags, and temperature readings. This is reversed engineered and maybe incomplete or just plain wrong.

## PRM Array Structure

```json
"PRM": [DisplayedZone, FlagsRegister, WeatherTemp, FaceplateTemp]
```

| Index | Field Name | Type | Description |
|-------|-----------|------|-------------|
| [0] | DisplayedZone | Integer | Currently displayed zone on the thermostat (0-3) |
| [1] | FlagsRegister | Bitmask | System state and connectivity flags (8 bits) |
| [2] | WeatherTemp | Integer | Outdoor/Weather temperature (°F or °C) |
| [3] | FaceplateTemp | Integer | Indoor/Faceplate temperature (°F or °C) |

## PRM[0] - DisplayedZone
**Purpose:** Indicates which zone is currently being displayed on the device's faceplate.

**Values:** 0-3 (corresponding to zones 0-3)

## PRM[1] - Flags Bitmask

The second element is a **bitmask** where each bit represents a system state or connectivity flag:

| Bit | Value | Flag | Description |
|-----|-------|------|-------------|
| 0 | 1 | WiFi Connected | Device is connected to WiFi network |
| 1 | 2 | AWS Connected | Device is connected to AWS IoT |
| 2 | 4 | Push Notifications | Push notifications are enabled |
| 3 | 8 | System Power | System is powered on (0=off, 1=on) |
| 4 | 16 | Schedule Enabled | Temperature schedule is active |
| 5 | 32 | Aqua Mode | Using water heater icon vs furnace |
| 6 | 64 | Away Settings | Away/Home mode settings are active |
| 7 | 128 | Reserved | (unused) |

### PRM[1] Examples

#### Example 1: Basic Operation
```
Binary:     00011001
Decimal:    25
Flags:      Power + Aqua + AWS (no WiFi, no schedule, no push)
Meaning:    Device powered on, using AWS IoT (no local WiFi), aqua mode
```

#### Example 2: System Off
```
Binary:     00000000
Decimal:    0
Flags:      None
Meaning:    System completely powered off, offline
```

#### Example 3: WiFi + Power Only
```
Binary:     00001001
Decimal:    9
Flags:      WiFi + Power
Meaning:    Connected via WiFi, system powered on, no cloud connection
```

## PRM[2] - Weather Temperature
**Purpose:** Outdoor/weather temperature reading

**Values:** Integer temperature in device's configured unit (°F or °C)

## PRM[3] - Faceplate Temperature
**Purpose:** Indoor/ambient temperature reading from the device's faceplate sensor

**Values:** Integer temperature in device's configured unit (°F or °C)

## Complete Example

### Real Device Response with PRM Array
```json
{
  "Type": "Response",
  "RT": "Status",
  "TT": "EasyTouch",
  "SN": "357XXXXX",
  "REV": "1.0.7.0",
  "alertLL": 40,
  "alertUL": 90,
  "CI": 128,
  "Z_sts": {
    "0": [68, 72, 72, 72, 72, 45, 1, 128, 128, 128, 0, 1, 61, 255, 0, 0],
    "1": [68, 72, 72, 68, 72, 45, 1, 128, 128, 128, 0, 0, 61, 255, 0, 0]
  },
  "PRM": [0, 11, 44, 61],
  "hA": 0
}
```

### Parsed Values
```
Device Type (TT):       EasyTouch
Serial Number (SN):     357xxxxxx (357 Dometic CCC1 variant)
Firmware (REV):         1.0.7.0

DisplayedZone:          0         (Zone 0 showing on faceplate)
WiFi Connected:         Yes       (Bit 0 = 1)
AWS Connected:          Yes       (Bit 1 = 2)
Push Enabled:           No        (Bit 2 = 0)
System Power:           On        (Bit 3 = 8)
Schedule Enabled:       No        (Bit 4 = 0)
Aqua Mode:              No        (Bit 5 = 0)
Away Settings:          No        (Bit 6 = 0)

Weather Temp:           44°F
Faceplate Temp:         61°F

Alert Limits:           40-90°F
Configuration Index:    128
Home/Away Support:      No (hA = 0)
```

## Temperature Unit Handling

Both temperature fields reflect the device's configured unit:
- **Fahrenheit devices**: Values like 32-104 (freezing to 40°C equivalent)
- **Celsius devices**: Values like 0-40 (freezing to 104°F equivalent)

## Response Header Fields

### TT - Device Type
**Format:** String

**Values:** "EasyTouch"

### SN - Serial Number
**Format:** String (numeric)

**Example:** "357XXXXXX"

**Purpose:** Unique device identifier. Used for:
- Device lookup and pairing
- First 3 digits indicate variant:
  - 350: Dometic CCC2
  - 351: Dometic SZ
  - 354: Coleman 8000ZC
  - 355: Coleman 9000ZC
  - 356: Coleman Two-Stage
  - 357: Dometic CCC1
  - 358: Atwood
  - 359: Dometic multi-zone variant

### REV - Firmware Revision
**Format:** "X.Y.Z.W" (major.minor.patch.build)

**Example:** "1.0.7.0"

### CI - Configuration Index
**Format:** Integer

**Example:** 128

**Purpose:** No idea!

## hA - Home/Away Support

**Format:** Boolean or Integer (0/1)

**Values:**
- `0` or `false`: Home/Away mode not supported
- `1` or `true`: Home/Away mode supported
- `{}` (empty object): May indicate not supported

**Purpose:** Indicates whether the device supports home/away temperature settings.

## State Flags Usage in App

### WiFi Connected (`& 1`)
- Indicates local WiFi connectivity
- Affects connection strategy (WiFi vs BLE)

### AWS Connected (`& 2`)
- Indicates AWS IoT cloud connectivity
- Used for remote control capability

### Push Notifications (`& 4`)
- Indicates push notification capability
- Used by settings UI to enable/disable push features

### System Power (`& 8`)
- Indicates system on/off state
- Controls UI visibility of mode and fan controls
- Reflected in power button state

### Schedule Enabled (`& 16`)
- Indicates temperature schedule is active
- Related to scheduling feature availability

### Aqua Mode (`& 32`)
- Indicates water heating mode vs furnace mode
- Changes icon display in mode selection
- Affects mode naming in UI (e.g., "Aqua" instead of "Gas")

### Away Settings (`& 64`)
- Indicates away/home mode feature is active

## Complete Status Response Structure

### Core Response Fields
```
"Type": "Response"             Response message type
"RT": "Status"                 Response type (Status vs OK vs Config)
"TT": "EasyTouch"              Device type identifier
"SN": "357XXXXXX"              Serial number
"REV": "1.0.7.0"               Firmware version
```

### PRM Array
```
PRM Array (Parameters):        [Zone, Flags, OutdoorTemp, IndoorTemp]
   ↓
Compact encoding of zone info, connectivity state, and temperatures
```

### Configuration Fields
```
"CI": 128                      Configuration Index (Unknown)
"alertUL": 90                  Upper alert temperature limit
"alertLL": 40                  Lower alert temperature limit
```

### Capability Flags
```
"hA": 0                        Home/Away mode support (0=not supported, 1=supported)
                               Note: Can be false/0 or true/1, not just empty object
```

### Zone Data
Z_sts is a 16-element integer array, per zone, encoding setpoints, modes, temperatures, and active state
```
"Z_sts": {                     Zone status arrays with detailed state
  "0": [16 elements],          Zone 0 state
  "1": [16 elements]           Zone 1 state
  ...
}
```
Each zone contains a 16-element array with complete zone state, setpoints, fan speeds, and mode information.

### Z_sts[n] Array Index Reference

| Index | Field Name | Type | Description |
|-------|-----------|------|-------------|
| [0] | autoHeatSP | Integer | Auto mode heat setpoint (°F or °C) |
| [1] | autoCoolSP | Integer | Auto mode cool setpoint (°F or °C) |
| [2] | coolSP | Integer | Cool mode setpoint (°F or °C) |
| [3] | heatSP | Integer | Heat mode setpoint (°F or °C) |
| [4] | drySP | Integer | Dry mode setpoint (°F or °C) |
| [5] | rhSP | Integer | Relative humidity setpoint (%) or reserved |
| [6] | fanOnlySpeed | Integer | Fan-only mode fan speed (0-3 or bitmask) |
| [7] | coolFanSpeed | Integer | Cool mode fan speed (0-3 or bitmask) |
| [8] | electricFanSpeed | Integer | Electric/heat strip fan speed (0-3 or bitmask) |
| [9] | autoFanSpeed | Integer | Auto mode fan speed (0-3 or bitmask) |
| [10] | mode | Integer | Current operating mode (0-15, see mode constants) |
| [11] | gasFanSpeed | Integer | Gas/furnace mode fan speed (0-3 or bitmask) |
| [12] | ambient | Integer | Current zone ambient temperature (°F or °C) |
| [13] | outsideAirTemp | Integer | Zone outside air temperature reading (255 if not available) |
| [14] | status | Bitmask | Zone operational status flags (see below) |
| [15] | Active state | Integer | 0=idle, 2=cooling, 4=heating, etc. |

### Z_sts[n][14] - Status Bitmask

The 14th element contains zone operational status flags:

| Bit | Value | Flag | Meaning |
|-----|-------|------|---------|
| 0 | 1 | Cycle Active | HVAC cycle currently running |
| 1 | 2 | Cooling | Zone is actively cooling |
| 2 | 4 | Heating | Zone is actively heating |
| 3 | 8 | Electric Heat Override | Electric heat override active |
| 4 | 16 | Electric Heat Lockout | Electric heat is locked out |
| 5 | 32 | Auto Heat | Auto-heat mode active |
| 6-7 | 64-128 | Reserved | Unused |
 