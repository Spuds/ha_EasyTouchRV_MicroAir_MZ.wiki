# MicroAir EasyZone RV - Thermostat Controls Documentation

## System Overview
This document describes the primary control settings for the MicroAir EasyZone RV thermostat system without device-specific overrides.  This is reverse engineered and may have inacurices or be just wrong.  The testing has only been done with a 357 thermostat on a (2) two zone system with Dometic AC/Heat pump units and a Aqua-Hot furnace.

## Mode Constants and Definitions

### Operating Modes
| Mode # | Constant | Name | Description | JSON Command |
|--------|----------|------|-------------|--------------|
| 0 | `ModeOff` | Off | Zone Off | `"mode":0` |
| 1 | `ModeFanOnly` | Fan Only | Fan circulation without heating/cooling | `"mode":1` |
| 2 | `ModeCool` | Cool | Air conditioning cooling | `"mode":2` |
| 3 | `ModeHeat` | Heat | Generic heating mode | `"mode":3` |
| 4 | `ModeFurnace` | Furnace/Gas | Gas furnace heating | `"mode":4` |
| 5 | `ModeHeatPump` | Heat Pump | Heat pump heating | `"mode":5` |
| 6 | `ModeDry` | Dry | Dehumidification mode | `"mode":6` |
| 7 | `ModeHeatStrip` | Heat Strip | Electric heating strip | `"mode":7` |
| 8 | `ModeAuto` | Auto | Automatic heating/cooling | `"mode":8` |
| 9 | `ModeAutoHS` | Auto + Heat Strip | Auto with heat strip backup | `"mode":9` |
| 10 | `ModeAutoHP` | Auto + Heat Pump | Auto with heat pump backup | `"mode":10` |
| 11 | `ModeAutoFurnace` | Auto + Furnace | Auto with gas furnace backup | `"mode":11` |
| 12 | `ModeElectricHeat` | Electric Heat | Direct electric heating | `"mode":12` |
| 13-15 | `ModeUndefined` | Undefined | Reserved/unused modes | `"mode":13-15` |

## Fan Control System

### Fan Configuration Constants
| Constant | Value | Description |
|----------|-------|-------------|
| `FanConfigFixedSpeed` | 16 | Fixed fan speed (no user control) |
| `FanConfigAllowOff` | 32 | Allows fan off setting |
| `FanConfigAllowManualAuto` | 64 | Allows manual/auto fan switching |
| `FanConfigAllowFullAuto` | 128 | Allows full auto fan control |

### Fan Speed Values
| Value | Description | Thermostat Display |
|-------|-------------|--------------------|
| 0 | Off | "Fan Off" |
| 1-15 | Manual speeds (1=Low, 2=Med, 3=High, etc.) | "Manual" + speed indicator |
| 64 | Manual Auto | "Auto" |
| 128 | Full Auto | "Full Auto" |

### Fan Control by Mode
| Mode # | Mode Name | Fan Property | JSON Command | Available Levels, Actual based on unit |
|--------|-----------|--------------|--------------|----------------------------------------|
| 1 | Fan Only | `fanOnlySpeed` | `"fanOnly":X` | 0,1,2,3,64,128 |
| 2 | Cool | `coolFanSpeed` | `"coolFan":X` | 0,1,2,3,64,128 |
| 3 | Heat | `heatFanSpeed` | `"heatFan":X` | 1,2,3,64,128 |
| 4 | Furnace/Gas | `gasFanSpeed` | `"gasFan":X` | 1,2,3,64,128 |
| 5 | Heat Pump | `electricFanSpeed` | `"eleFan":X` | 0,1,2,3,64,128 |
| 6 | Dry | `coolFanSpeed` | `"coolFan":X` | 1,2,3,64,128 |
| 7 | Heat Strip | `electricFanSpeed` | `"eleFan":X` | 1,2,3,64,128 |
| 8 | Auto | `autoFanSpeed` | `"autoFan":X` | 1,2,3,64,128 |
| 9 | Auto + HS | `autoFanSpeed` | `"autoFan":X` | 1,2,3,64,128 |
| 10 | Auto + HP | `autoFanSpeed` | `"autoFan":X` | 1,2,3,64,128 |
| 11 | Auto + Furnace | `autoFanSpeed` | `"autoFan":X` | 1,2,3,64,128 |
| 12 | Electric Heat | `electricFanSpeed` | `"eleFan":X` | 1,2,3,64,128 |

See the FA array values in the config documentation.  It defines what fan modes are available based on the attached unit.

## Temperature Setpoint Control

### Setpoint Properties by Mode
| Mode # | Mode Name | Cool Setpoint | Heat Setpoint | JSON Properties |
|--------|-----------|---------------|---------------|-----------------|
| 0 | Off | Hidden | Hidden | N/A |
| 1 | Fan Only | Hidden | Hidden | N/A |
| 2 | Cool | `coolSP` | Hidden | `"cool_sp":X` |
| 3 | Heat | Hidden | `heatSP` | `"heat_sp":X` |
| 4 | Furnace | Hidden | `heatSP` | `"heat_sp":X` |
| 5 | Heat Pump | Hidden | `heatSP` | `"heat_sp":X` |
| 6 | Dry | `drySP` | Hidden | `"dry_sp":X` |
| 7 | Heat Strip | Hidden | `heatSP` | `"heat_sp":X` |
| 8 | Auto | `autoCoolSP` | `autoHeatSP` | `"autoCool_sp":X, "autoHeat_sp":Y` |
| 9 | Auto + HS | `autoCoolSP` | `autoHeatSP` | `"autoCool_sp":X, "autoHeat_sp":Y` |
| 10 | Auto + HP | `autoCoolSP` | `autoHeatSP` | `"autoCool_sp":X, "autoHeat_sp":Y` |
| 11 | Auto + Furnace | `autoCoolSP` | `autoHeatSP` | `"autoCool_sp":X, "autoHeat_sp":Y` |
| 12 | Electric Heat | Hidden | `heatSP` | `"heat_sp":X` |

### Complete Setpoint JSON Command
```json
{
  "Type": "Change",
  "Changes": {
    "zone": 0,
    "cool_sp": 72,
    "heat_sp": 68,
    "dry_sp": 74,
    "autoHeat_sp": 68,
    "autoCool_sp": 76
  }
}
```

## Power Control

### Power Commands
| Action | Value | JSON Command | Description |
|--------|-------|--------------|-------------|
| Power On | 1 | `"power":1` | Enables system operation, use with `"zone":0` |
| Power Off | 0 | `"power":0` | Disables system operation, use with `"zone":0` |

### Power State Effects
- **Power Off**: All mode and fan controls disabled, only power button active
- **Power On**: Mode controls enabled, fan controls enabled based on selected mode

## Mode Control

### Mode Change Command
```json
{
  "Type": "Change",
  "Changes": {
    "zone": 0,
    "mode": X
  }
}
```

## Fan Control Algorithms

### Fan Speed Masking
- Speed value is masked with `& 207` (removes bits 4 and 6) before sending
- This preserves the lower 4 bits (speed) and bit 7 (full auto flag) while clearing configuration bits

## Status Request Protocol

### Standard Status Request
```json
{
  "Type": "Get Status",
  "Zone": 0,
  "TM": 1640995200
}
```

### Status Request with Location
```json
{
  "Type": "Get Status", 
  "Zone": 0,
  "TZ": "EST+5",
  "LAT": "40.12345",
  "LON": "-74.12345", 
  "DST": 360,
  "TM": 1640995200
}
```

## Command Batching System

### Change Command Structure
All control changes can be batched and sent as a single JSON message:
```json
{
  "Type": "Change",
  "Changes": {
    "zone": 0,
    "power": 1,
    "mode": 2,
    "coolFan": 2,
    "cool_sp": 72
  }
}
```