# EasyTouch-RV (Micro-Air) Reverse Engineering Notes

This wiki documents a community reverse-engineering effort of the **Micro-Air EasyTouch RV thermostat**, focused on enabling deeper integration with **Home Assistant** and other home automation systems.

The information here is **not official**, **not supported by Micro-Air**, and is based on observation, experimentation, and best-effort interpretation of thermostat behavior.

---

## ⚙️ What This Is

This repository contains notes, tables, and explanations derived from reverse engineering a **Micro-Air EasyTouch RV Model 357 thermostat** configured for:

- Dometic **CCC1** system
- **Two zones**
- Per-zone support for:
  - Fan
  - Cooling
  - Heat pump
  - Furnace / Aqua-Hot

The goal of this work is to:
- Understand the EasyTouch RV internal protocol and data structures
- Enable **full control and monitoring** via Home Assistant
- Document findings so others don’t have to start from scratch

While this setup works reliably for *my* RV and configuration, **other thermostat models, firmware versions, and HVAC configurations may differ**. Mode values, PRM layouts, and command behavior may not be universal.

---

## 📚 Documentation Index

Start here, then dive deeper:

### 🔹 Core Protocol & Behavior
- **[Commands](Commands)**  
  Known command IDs, payload formats, and observed behavior.

- **[Configuration & System](Configuration-System)**  
  System-level configuration values, flags, and feature detection.

- **[PRM Array](PRM-Array)**  
  Breakdown of the PRM data structure, offsets, and inferred meanings.

---

## ⚠️ Important Warnings & Disclaimers

- This information is **reverse engineered** and in some cases **best-guess**.
- You are interacting with the thermostat in ways **not supported or endorsed** by the manufacturer.
- Sending incorrect commands or values **may**:
  - Freeze the thermostat
  - Put it into an unrecoverable state
  - Cause unexpected HVAC behavior
  - Potentially damage the unit

> **If you choose to use this information, you do so entirely at your own risk.**

Always:
- Test incrementally
- Log changes carefully
- Be prepared to power-cycle or physically intervene if something goes wrong

---

## 🧪 Methodology (High-Level)

The data here was gathered by:
- Observing communication between the thermostat and HVAC system
- Capturing and replaying messages
- Changing settings on the thermostat and correlating internal values
- Iteratively testing behavior via Home Assistant integration

This is a living document and may evolve as new discoveries are made.

---

## 🤝 Contributions

If you:
- Have a different EasyTouch model
- See different PRM layouts or mode values
- Discover additional commands or behaviors

Contributions, corrections, and confirmations are welcome. Even partial data from other configurations is valuable.
