# MicroAir EasyZone RV - Configuration System Documentation

## Overview
This document explains how the MicroAir EasyZone RV thermostat configuration system works, specifically focusing on how "Available Modes" determines which operating modes are available for each zone.  This is reversed engineered and maybe incomplete or just plain wrong.

## Configuration Request Flow

### 1. Initial Configuration Request
When the app starts or connects to a thermostat, it automatically requests configuration for each zone (0-3):

**JSON Request Example:**
```json
{"Type":"Get Config","Zone":0}
```

### 2. Device Configuration Response
The thermostat responds with zone configuration data:

```json
{
  "Type": "Response",
  "RT": "Config", 
  "CFG": "{
    "Zone": 0,
    "MAV": 1023,
    "SPL": [60, 85, 60, 85],
    "MA": [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15],
    "FA": [0,3,3,3,3,3,3,3,3,3,3,3,3,0,0,0]
  }"
}
```

### 3. Configuration Fields Explained

| Field | Description | Purpose |
|-------|-------------|---------|
| `Zone` | Zone number (0-3) | Identifies which zone this config applies to |
| `MAV` | Mode Available bitmask | Defines which modes are supported |
| `SPL` | Setpoint Limits array | `[minCool, maxCool, minHeat, maxHeat]` |
| `MA` | Mode Array | Mode-specific settings for each of 16 modes (appears to be unused) |
| `FA` | Fan Array | Fan speed limits and configuration for each of 16 modes |

## Available Modes Bitmask System (`MAV`)

### Bitmask Structure
The `MAV` field is an integer where each bit position represents a specific operating mode:

```
Bit Position:  15 14 13 12 11 10  9  8  7  6  5  4  3  2  1  0
Mode Number:   15 14 13 12 11 10  9  8  7  6  5  4  3  2  1  0
```

### Mode Bit Mapping

| Bit # | Mode # | Mode Name | Bit Value | Description |
|-------|--------|-----------|-----------|-------------|
| 0 | 0 | Off | 1 | Zone off |
| 1 | 1 | Fan Only | 2 | Fan circulation only |
| 2 | 2 | Cool | 4 | Air conditioning cooling |
| 3 | 3 | Heat | 8 | Generic heating |
| 4 | 4 | Furnace | 16 | Gas furnace heating |
| 5 | 5 | Heat Pump | 32 | Heat pump heating |
| 6 | 6 | Dry | 64 | Dehumidification mode |
| 7 | 7 | Heat Strip | 128 | Electric heating strip |
| 8 | 8 | Auto | 256 | Automatic heating/cooling |
| 9 | 9 | Auto + HS | 512 | Auto with heat strip backup |
| 10 | 10 | Auto + HP | 1024 | Auto with heat pump backup |
| 11 | 11 | Auto + Furnace | 2048 | Auto with gas furnace backup |
| 12 | 12 | Electric Heat | 4096 | Direct electric heating |
| 13 | 13 | Undefined | 8192 | Reserved/unused |
| 14 | 14 | Undefined | 16384 | Reserved/unused |
| 15 | 15 | Undefined | 32768 | Reserved/unused |

### Bitmask Examples

#### Example 1: Cool Only Zone  
```
MAV = 6 (decimal) = 0000000000000110 (binary)
Available modes: 1,2
Supports: Fan Only, Cool
```

#### Example 2: Heat Pump Zone
```
MAV = 55(decimal) = 0000000000110111 (binary)  
Available modes: 1,2,4,5
Supports: Fan Only, Cool, Furnace, Heat Pump
```

## Fan Array (FA) Usage Details

### How FA Values Control Fan Speed

The **FA (Fan Array)** contains 16 values (one for each operating mode) that define **maximum fan speed limits and configuration flags** for that mode. 

### FA Value Structure (Per Mode)

Each FA value is a bit-encoded integer that defines fan capabilities for that specific mode:

```
Bits:  7 6 5 4 3 2 1 0
       │ │ │ │ └─┴─┴─┴── Max Fan Speed (0-15)
       │ │ │ └────────── Fixed Speed Flag (16)
       │ │ └──────────── Allow Off Flag (32) 
       │ └────────────── Allow Manual/Auto Flag (64)
       └──────────────── Allow Full Auto Flag (128)
```

### FA Configuration Flags

| Flag | Bit Value | Purpose |
|------|-----------|---------|
| Max Speed | `& 15` | Maximum manual fan speed (1-15) for this mode |
| Fixed Speed | `& 16` | Fan speed is fixed, no user control allowed |
| Allow Off | `& 32` | Fan can be turned off in this mode |
| Manual/Auto | `& 64` | Fan supports manual/auto switching |
| Full Auto | `& 128` | Fan supports full automatic mode |

### FA Usage Examples

#### Example 1: Cool Mode FA Value = 67 (binary: 01000011)
```
Max Speed: 67 & 15 = 3     (speeds 1,2,3 allowed)
Fixed Speed: 67 & 16 = 0   (user can control)  
Allow Off: 67 & 32 = 32    (fan off allowed)
Manual/Auto: 67 & 64 = 64  (manual/auto allowed)
Full Auto: 67 & 128 = 0    (full auto not allowed)

Result: Fan speeds 0,1,2,3,64 available (Off, Low, Med, High, Auto)
```

#### Example 2: Heat Pump Mode FA Value = 131 (binary: 10000011)  
```
Max Speed: 131 & 15 = 3    (speeds 1,2,3 allowed)
Fixed Speed: 131 & 16 = 0  (user can control)
Allow Off: 131 & 32 = 0    (fan off not allowed) 
Manual/Auto: 131 & 64 = 0  (no manual/auto)
Full Auto: 131 & 128 = 128 (full auto allowed)

Result: Fan speeds 1,2,3,128 available (Low, Med, High, Full Auto)
```

### Real-World FA Configuration Example

**Actual device FA array:** `[16, 2, 130, 99, 32, 130, 17, 129, 131, 131, 131, 131, 131, 16, 16, 16]`

| Mode | Mode Name | FA Value | Binary | Max Speed | Flags | Available Speeds |
|------|-----------|----------|---------|-----------|--------|------------------|
| 0 | Off | 16 | 00010000 | 0 | Fixed | 0 (fixed off) |
| 1 | Fan Only | 2 | 00000010 | 2 | None | 1,2 |
| 2 | Cool | 130 | 10000010 | 2 | Full Auto | 1,2,128 |
| 3 | Heat | 99 | 01100011 | 3 | Off+Manual/Auto | 0,1,2,3,64 |
| 4 | Furnace | 32 | 00100000 | 0 | Allow Off | 0 (off only) |
| 5 | Heat Pump | 130 | 10000010 | 2 | Full Auto | 1,2,128 |
| 6 | Dry | 17 | 00010001 | 1 | Fixed | 1 (fixed low) |
| 7 | Heat Strip | 129 | 10000001 | 1 | Full Auto | 1,128 |
| 8 | Auto | 131 | 10000011 | 3 | Full Auto | 1,2,3,128 |
| 9 | Auto+HS | 131 | 10000011 | 3 | Full Auto | 1,2,3,128 |
| 10 | Auto+HP | 131 | 10000011 | 3 | Full Auto | 1,2,3,128 |
| 11 | Auto+Furnace | 131 | 10000011 | 3 | Full Auto | 1,2,3,128 |
| 12 | Electric Heat | 131 | 10000011 | 3 | Full Auto | 1,2,3,128 |
| 13-15 | Undefined | 16 | 00010000 | 0 | Fixed | 0 (fixed off) |

**Key Observations from this device:**

1. **Off Mode (0)**: Fixed at speed 0 - cannot be changed
2. **Fan Only (1)**: Limited to speeds 1-2, no auto modes, no off option
3. **Cool (2)**: Speeds 1-2 or full auto (128), cannot turn fan off during cooling
4. **Heat (3)**: Most flexible - supports off, manual speeds 1-3, and manual/auto (64)
5. **Furnace (4)**: Unusual - only allows fan off (safety feature?)
6. **Heat Pump (5)**: Same as Cool mode - speeds 1-2 or full auto
7. **Dry (6)**: Fixed at low speed (1) for dehumidification
8. **Heat Strip (7)**: Low speed (1) or full auto (128) only
9. **All Auto modes (8-12)**: Support speeds 1-3 and full auto
10. **Undefined modes**: Fixed off

**Device-Specific Behaviors:**
- **Cooling modes** never allow fan off (prevents coil freezing)
- **Heating modes** generally allow fan off except Heat Strip
- **Furnace mode** only allows off (not controlled by tstat/saftey?)
- **Auto modes** are most capable with full speed range

