# MicroAir EasyZone RV – Status Array Documentation

## Overview

This document describes the **Get Status** response returned by the MicroAir EasyZone RV thermostat, with a focus on the **PRM (Parameters) array** and related status fields.

> ⚠️ **Note:** This information is reverse-engineered and may be incomplete or inaccurate.

---

## Get Status Response (Full Example)

The following is a real device response to a **Get Status** request:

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

---

## Fully Parsed Summary

```
Device Type (TT):       EasyTouch
Serial Number (SN):     357xxxxxx (357 = Dometic CCC1)
Firmware (REV):         1.0.7.0

Displayed Zone:         0
Weather Temperature:    44°F
Faceplate Temperature:  61°F

WiFi Connected:         Yes
AWS Connected:          Yes
Push Enabled:           No
System Power:           On
Schedule Enabled:       No
Aqua Mode:              No
Away Settings Active:   No

Alert Limits:           40–90°F
Configuration Index:    128
Home/Away Support:      No (hA = 0)

Zone 0 Status           [0-15] 
Zone 1 Status           [0-15]
```

---

## Core Response Header Fields

### Type
**Value:** `"Response"`  
Indicates a response message.

### RT – Response Type
**Value:** `"Status"`  
Distinguishes status responses from OK or Config responses.

### TT – Device Type
**Format:** String  
**Value:** `"EasyTouch"`

### SN – Serial Number
**Format:** Numeric string  
**Example:** `"357XXXXXX"`

The first three digits indicate device variant:

| Prefix | Variant |
| ------ | ------- |
| 350 | Dometic CCC2 |
| 351 | Dometic SZ |
| 354 | Coleman 8000ZC |
| 355 | Coleman 9000ZC |
| 356 | Coleman Two-Stage |
| 357 | Dometic CCC1 |
| 358 | Atwood |
| 359 | Dometic multi-zone |

### REV – Firmware Revision
**Format:** `X.Y.Z.W`  
**Example:** `1.0.7.0`

---

## PRM Array (Parameters)

The **PRM array** is a compact structure included in the status response that encodes zone display state, connectivity flags, and temperature readings.

```json
"PRM": [DisplayedZone, FlagsRegister, WeatherTemp, FaceplateTemp]
```

### PRM Array Structure

| Index | Field Name | Type | Description |
| ----- | ---------- | ---- | ----------- |
| [0] | DisplayedZone | Integer | Zone currently shown on the faceplate (0–3) |
| [1] | FlagsRegister | Bitmask | System state and connectivity flags |
| [2] | WeatherTemp | Integer | Outdoor / weather temperature |
| [3] | FaceplateTemp | Integer | Indoor / ambient temperature |

---

## PRM[0] – Displayed Zone

**Purpose:** Indicates which zone is currently displayed on the thermostat.

**Values:**  
`0–3` (corresponding to zones 0–3)

---

## PRM[1] – Flags Register (Bitmask)

The second PRM element is an **8-bit bitmask** describing system and connectivity state.

### Flag Definitions

| Bit | Value | Flag | Description |
| --- | ----- | ---- | ----------- |
| 0 | 1 | WiFi Connected | Connected to local WiFi |
| 1 | 2 | AWS Connected | Connected to AWS IoT |
| 2 | 4 | Push Notifications | Push notifications enabled |
| 3 | 8 | System Power | System powered on |
| 4 | 16 | Schedule Enabled | Temperature schedule active |
| 5 | 32 | Aqua Mode | Water heater mode vs furnace |
| 6 | 64 | Away Settings | Away/Home mode active |
| 7 | 128 | Reserved | Unused |

### Flags Examples

#### Example: Basic Operation
```
Binary:  00011001
Decimal: 25
Meaning: Power on, AWS connected, Aqua mode
```

#### Example: System Off
```
Binary:  00000000
Decimal: 0
Meaning: Powered off and offline
```

#### Example: WiFi + Power Only
```
Binary:  00001001
Decimal: 9
Meaning: WiFi connected, powered on, no cloud
```

---

## PRM[2] – Weather Temperature

**Purpose:** Outdoor or weather temperature reading.

**Format:** Integer  
**Units:** °F or °C (based on device configuration)

---

## PRM[3] – Faceplate Temperature

**Purpose:** Indoor ambient temperature measured at the thermostat.

**Format:** Integer  
**Units:** °F or °C

---

## Temperature Unit Handling

Both temperature values follow the device’s configured unit:

- **Fahrenheit devices:** ~32–104  
- **Celsius devices:** ~0–40

---

## Additional Status Fields

### alertLL / alertUL
Lower and upper temperature alert limits.

### CI – Configuration Index
**Format:** Integer  
**Example:** `128`  
**Purpose:** Unknown.

---

## hA – Home/Away Support

| Value | Meaning |
| ---- | ------- |
| 0 / false | Not supported |
| 1 / true | Supported |
| `{}` | Possibly not supported |

Indicates whether the thermostat supports Home/Away temperature profiles.

---

## Z_sts – Zone Status Arrays

`Z_sts` contains a **16-element array per zone**, encoding setpoints, fan speeds, modes, and operational state.

```json
"Z_sts": {
  "0": [16 elements],
  "1": [16 elements]
}
```

| Index | Field Name | Type | Description |
|-------|-----------|------|-------------|
| [0] | autoHeatSP | Integer | Auto mode heat setpoint |
| [1] | autoCoolSP | Integer | Auto mode cool setpoint |
| [2] | coolSP | Integer | Cool mode setpoint |
| [3] | heatSP | Integer | Heat mode setpoint |
| [4] | drySP | Integer | Dry mode setpoint |
| [5] | rhSP | Integer | Relative humidity setpoint (%) or reserved |
| [6] | fanOnlySpeed | Integer | Fan-only mode fan speed (0-3 or bitmask) |
| [7] | coolFanSpeed | Integer | Cool mode fan speed (0-3 or bitmask) |
| [8] | electricFanSpeed | Integer | Electric/heat pump/heat strip fan speed (0-3 or bitmask) |
| [9] | autoFanSpeed | Integer | Auto mode fan speed (0-3 or bitmask) |
| [10] | mode | Integer | Current operating mode (0-15, see mode constants) |
| [11] | gasFanSpeed | Integer | Gas/furnace mode fan speed (0-3 or bitmask) |
| [12] | ambient | Integer | Current zone ambient temperature |
| [13] | outsideAirTemp | Integer | Zone outside air temperature reading (255 if not available) |
| [14] | status/error | Bitmask/Integer | Always 0 in tests |
| [15] | Active state | Bitmask/Integer | 0=idle, 2=cooling, 4=heating, etc. |

### Z_sts[15] Active State
Most likely a bitmask, known values are 0,2,4 based on 357 data
| Bit | Value | Mask | Flag | Meaning |
|-----|-------|----|------|---------|
| 0 | 1 | status & 1 | Cycle Active | HVAC cycle currently running |
| 1 | 2 | status & 2 | Cooling | Zone is actively cooling |
| 2 | 4 | status & 4 | Heating | Zone is actively heating |
| 3 | 8 | status & 8 | ??? | ??? |
| 4 | 16 | status & 16 | ??? | ??? |
| 5 | 32 | status & 32 | Auto Heat? | Auto-heat mode active? |

---

## State Flag Usage in the App

- **WiFi / AWS:** Determines local vs cloud control paths  
- **System Power:** Controls UI availability  
- **Schedule Enabled:** Enables scheduling UI  
- **Aqua Mode:** Changes icons and naming  
- **Away Settings:** Enables Home/Away controls  
