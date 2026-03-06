# Quick Reference

Fast-access cheat sheets for field engineers and integration developers.

---

## Network Defaults

| Setting | QT128C2X | OT128 |
|---|---|---|
| Default IP | `192.168.1.201` | `192.168.1.201` |
| TCP Control Port | `9347` | `9347` |
| HTTP Port | `80` | `80` |
| HTTPS Port | `443` | `443` |
| Max TCP Connections | **5** | **1** ⚠️ |
| PTC Protocol Header | `0x47 0x74` | `0x47 0x74` |
| PTP Ports | 319, 320 (UDP) | 319, 320 (UDP) |
| Web Interface | `http://192.168.1.201` | `http://192.168.1.201` |

---

## Essential Diagnostic Commands

Run these first when diagnosing any sensor issue:

| Command | TCP Code | HTTP Key | What It Tells You |
|---|---|---|---|
| Get Lidar Status | `0x09` | `lidar_status` | Temperature, voltage, rotation state |
| Get Lidar Monitor | `0x27` | `lidar_monitor` | Real-time health diagnostics |
| Get Config Info | `0x08` | `config_info` | Full current configuration |
| Get PTP Diagnostics | `0x06` | `ptp_diagnostics` | Clock sync state, offset, master |
| Get PTP Lock Offset | `0x3A` | `ptp_lock_offset` | Timing quality (should be <1 μs) |
| Get Inventory Info | `0x07` | `inventory_info` | Hardware serial numbers / part IDs |
| Get Angle Calibration | `0x05` | `angle_correction_file` | Per-channel angle calibration |

---

## Scan Configuration Quick Commands

| Parameter | TCP Code | HTTP Key | Valid Values |
|---|---|---|---|
| Spin Rate | `0x17` | `spin_rate` | 5–20 Hz |
| Return Mode | `0x1E` | `return_mode` | See table below |
| Rotation Direction | `0x2A` | `rotation_direction` | CW / CCW |
| Standby Mode | `0x1C` | `standby_mode` | 0 (active) / 1 (standby) |
| Azimuth FOV | `0x22` | `azimuth_fov` | Start°, Stop° (0–360) |
| Sync Angle | `0x18` | `sync_angle` | 0°–360° |
| Freeze Frame | `0x34` | `freeze_frame_mode` | 0 / 1 |
| Destination IP | `0x20` | `destination_ip` | IPv4 address |
| Control Port | `0x21` | `control_port` | 1024–65535 |

---

## Return Mode Reference

| Mode | Type | Data Rate Impact | Best For |
|---|---|---|---|
| First Return | Single | Baseline | Leading edge of objects |
| Last Return | Single | Baseline | Most robust — reflective surfaces |
| Strongest Return | Single | Baseline | Highest SNR |
| Second Return | Single | Baseline | QT128C2X only |
| First + Last | Dual | **2×** | Vegetation penetration |
| First + Strongest | Dual | **2×** | Mixed environments |
| Last + Strongest | Dual | **2×** | General dual-return use |
| Last + Last | Dual | **2×** | QT128C2X only |
| Strongest + Strongest | Dual | **2×** | QT128C2X only |

---

## OT128 Horizontal Resolution Modes

| Mode | TCP `0x28` Value | Resolution | Frame Rate | Data Rate | Best Use |
|---|---|---|---|---|---|
| High Resolution | `0` | **0.1°** | 10 Hz only | Maximum | Close-range precision |
| Balanced | `1` | 0.2° | 10 Hz | Medium | General operation |
| Extended Range | `2` | 0.4° | 20 Hz | Moderate | Highway / long range |

---

## OT128-Exclusive Commands

| Function | TCP Code | HTTP Key |
|---|---|---|
| Blooming Filter | `0xF2` | `blooming_filter` |
| Horizontal Resolution Mode | `0x28` | `horiz_resolution_mode` |
| Detection Threshold & UDP Type | `0xFF` | `detect_threshold` |

---

## Filtering Commands (Both Models)

| Filter | TCP Code | HTTP Key | Enable Value |
|---|---|---|---|
| Retro Multi-Reflection | `0x48` | `retro_multi_reflection_filtering` | `1` |
| Up Close Blockage Detection | `0x59` | `up_close_blockage_detection` | `1` |

---

## TCP Payload Data Types

| Type | Size | Byte Order | Range |
|---|---|---|---|
| `unsigned char` | 1 byte | N/A | 0–255 |
| `char` | 1 byte | N/A | -128 to 127 |
| `string` | ≥2 bytes | ASCII | Null-terminated |
| `unsigned short` | 2 bytes | **Little-endian** | 0–65535 |
| `short` | 2 bytes | **Little-endian** | -32768 to 32767 |
| `unsigned int` | 4 bytes | **Little-endian** | 0–4294967295 |
| `int` | 4 bytes | **Little-endian** | Signed 32-bit |
| `long long` | 8 bytes | **Little-endian** | Signed 64-bit |

⚠️ Message **header** uses **big-endian**. Payload integers use **little-endian**.

---

## Performance Tuning Cheat Sheet

| Goal | Configuration Steps |
|---|---|
| **Max range (OT128)** | Blooming `0xF2`=1 · Resolution `0x28`=0.4° · Last Return · 10 Hz |
| **Max vertical coverage** | Use QT128C2X (105.2° FOV) at 20 Hz · First Return |
| **Max point density** | 20 Hz · Dual return · No FOV limits · OT128 (2.56M pts/s) |
| **Min power** | Standby when idle · 5 Hz · Single return · Limit azimuth FOV |
| **Min bandwidth** | 5–10 Hz · Single return · Restrict azimuth FOV · Enable filtering |
| **Multi-sensor sync** | PTP on all · Same domain · Same sync angle · Matching spin rates |

---

## Environmental Limits (Both Models)

| Parameter | Value |
|---|---|
| Operating Temperature | -40°C to +85°C |
| Storage Temperature | -40°C to +95°C |
| Humidity | 10%–90% non-condensing |
| Supply Voltage | DC 12–24 V |
| Laser Safety | Class 1 Eye Safe |
| IP Rating (QT128C2X) | IP6K7 & IP6K9K |
| PTP Accuracy | <1 μs typical |

---

## Thermal Status Reference

| Temperature | Status |
|---|---|
| < 70°C | ✅ Normal |
| 70°C – 80°C | ⚠️ Warning — check cooling |
| > 80°C | 🛑 Critical — thermal shutdown risk |

---

## Common TCP Command Sequences

### Quick Health Check
```
0x09 → Lidar Status (temp / voltage / state)
0x06 → PTP Diagnostics
0x08 → Config Info
```

### Reset to Safe Defaults
```
0x17 → Set Spin Rate = 10
0x1E → Set Return Mode = Last Return
0x1C → Set Standby = 0
0x24 → Set PTP Config
```

### OT128 Long-Range Mode
```
0xF2 → Set Blooming Filter = 1
0x28 → Set Horiz Resolution = 0.4°
0x1E → Set Return Mode = Last
0x17 → Set Spin Rate = 10
```

---

## Glossary

| Term | Definition |
|---|---|
| **PTP** | Precision Time Protocol (IEEE 1588) — network clock synchronization standard, <1 μs accuracy |
| **ToF** | Time of Flight — distance measurement by timing laser pulse round-trip travel |
| **FOV** | Field of View — angular coverage area of the sensor |
| **Dual Return** | Ability to detect and report two reflections per transmitted laser pulse |
| **Retro-reflector** | Optical element that reflects light back to its source with high efficiency (road signs, safety tape) |
| **Blooming** | Optical artifact where a bright reflection creates a halo of spurious points (OT128 extended range) |
| **AE** | Automotive Ethernet — 1000BASE-T1 single-pair Ethernet for in-vehicle networks |
| **PTC** | Pandar TCP Commands — Hesai's proprietary binary protocol for sensor control |
| **SPE** | Single-Pair Ethernet — underlying physical layer for 1000BASE-T1 |
| **SNR** | Signal-to-Noise Ratio — ratio of valid return signal to background noise |

---

*← [Error Codes](Error-Codes) | [Home](Home) →*
