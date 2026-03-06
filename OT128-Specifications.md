

**Full name:** Hesai OT128 128-Channel Mechanical LiDAR (Extended Range)
**Operating Principle:** Time of Flight (ToF) — Mechanical rotation scanning
**Laser Safety:** Class 1 Eye Safe (IEC 60825-1:2014)
**Grade:** Automotive-grade

---

## Core Sensing Specifications

| Parameter | Value |
|---|---|
| Number of Channels | 128 |
| Instrumented Range | 0.3 m to 230 m |
| Ranging Capability (10% reflectivity) | 1 m to 200 m |
| Ranging Accuracy (3–200 m, typical) | ±3 cm |
| Horizontal FOV | 360° |
| Vertical FOV | 40° (-25° to +15°) |
| Best Vertical Resolution | 0.125° (channels 24–89) |
| Vertical Resolution (mid zone) | 0.36° (channels 8–24, 89–121) |
| Vertical Resolution (outer) | 0.67° (channels 4–8, 121–125) |
| Vertical Resolution (extremes) | 1.2°–1.72° (channels 1–4, 125–128) |
| Wavelength | 905 nm (Near-infrared) |

---

## Performance

| Parameter | Value |
|---|---|
| Frame Rate | 10 Hz, 20 Hz (configurable) |
| Maximum Point Rate | Up to 2,560,000 pts/sec |
| Horizontal Resolution Modes | 0.1° / 0.2° (10 Hz); 0.2° / 0.4° (20 Hz) |

---

## Horizontal Resolution Modes

The OT128 supports dynamic horizontal resolution adjustment — a key differentiator from the QT128C2X.

| Mode | Frame Rate | Angular Resolution | Best Use Case |
|---|---|---|---|
| High Resolution | 10 Hz | **0.1°** | Close-range high-detail scanning |
| Balanced | 10 Hz | 0.2° | General-purpose operation |
| Extended Range | 20 Hz | 0.4° | Highway long-range detection |

Configure via TCP command `0x28`.

---

## Channel Distribution

- 128 channels distributed across a 40° vertical span (-25° to +15°)
- Dense central region (channels 24–89): **0.125°** vertical spacing
- Optimized for forward-facing road-plane coverage at highway distances
- Each channel has individual angle correction calibration (TCP command `0x05`)

---

## Return Modes

**Single Return:**
- Last Return
- Strongest Return
- First Return

**Dual Return (two points per laser pulse):**
- Last + Strongest
- Last + First
- First + Strongest

---

## Physical Specifications

| Parameter | Value |
|---|---|
| Housing | Cylindrical, same form factor as QT128C2X |
| Diameter (approx.) | ~85–87 mm |
| Weight | ~700 g |

---

## Electrical Specifications

| Parameter | Value |
|---|---|
| Rated Voltage | DC 12 to 24 V |
| Power Consumption | 12–15 W |
| Data Interface | Automotive Ethernet 1000BASE-T1 (slave mode) |

---

## Environmental Specifications

| Parameter | Value |
|---|---|
| Operating Temperature | -40°C to +85°C |
| Storage Temperature | -40°C to +95°C |
| Humidity (Operating) | 10%–90% (non-condensing) |
| Grade | Automotive-grade |

---

## Synchronization

| Parameter | Value |
|---|---|
| Clock Source | PTP (IEEE 1588) |
| Mode | Slave (external PTP master required) |
| PTP Accuracy | <1 μs (typical) |
| PTP Drift | <1 μs/s |

---

## Communication Interface

### Automotive Ethernet
- Standard: 1000BASE-T1 (Single-pair Ethernet, SPE)
- Mode: Slave (sensor) ↔ Master (host)
- Max Cable Length: 40 m recommended
- Point cloud transmitted via UDP

### HTTP(S) REST API
- Default HTTP Port: **80**
- Default HTTPS Port: **443**
- Format: `https://<IP>/pandar.cgi?action=<get|set|post>&key=value`
- Authentication: Cookie-based (`pandar_control` token) for HTTPS

### TCP Binary Protocol (PTC)
- Default Port: **9347**
- Max Simultaneous Connections: ⚠️ **1 only**
- Header Bytes: `0x47 0x74`
- Byte Order: Big-endian (header); Little-endian (payload integers)

---

## OT128-Exclusive Commands

These commands are only available on the OT128 and are not present on QT128C2X:

| TCP Code | Function | Description |
|---|---|---|
| `0xF2` | Blooming Filter | Remove optical bloom artifacts at long range |
| `0x28` | Horizontal Resolution Mode | Select 0.1° / 0.2° / 0.4° horizontal resolution |
| `0xFF` | Detection Threshold & UDP Type | Configure min/max detection range thresholds and UDP payload format |

---

## Key Configuration Parameters

All QT128C2X parameters apply, plus OT128-specific additions:

| Parameter | TCP Command | HTTP Key | Range / Options |
|---|---|---|---|
| Spin Rate | `0x17` | `spin_rate` | 5–20 Hz |
| Return Mode | `0x1E` | `return_mode` | Last / Strongest / First / Dual combos |
| **Horizontal Resolution** | **`0x28`** | `horiz_resolution_mode` | 0.1° / 0.2° / 0.4° |
| **Blooming Filter** | **`0xF2`** | `blooming_filter` | 0 (off) / 1 (on) |
| **Detection Threshold** | **`0xFF`** | `detect_threshold` | Min/Max range, signal level |
| Azimuth FOV | `0x22` | `azimuth_fov` | 0°–360° |
| Rotation Direction | `0x2A` | `rotation_direction` | CW / CCW |
| Standby Mode | `0x1C` | `standby_mode` | 0 / 1 |
| Destination IP | `0x20` | `destination_ip` | IPv4 |
| Control Port | `0x21` | `control_port` | 1024–65535 |
| PTP Config | `0x24` | `ptp_config` | Domain, mode |

---

## Filtering Features

**Blooming Filter** (`0xF2`) — *OT128 exclusive*
At extended ranges (>100 m), bright reflective targets can produce optical "bloom" — a halo of spurious points around the true reflection. This filter removes those artifacts. **Should be enabled for all highway-speed operation.**

**Retro Multi-Reflection Filtering** (`0x48`)
Same as QT128C2X — removes ghost points from retro-reflective targets.

**Up Close Blockage Detection** (`0x59`)
Detects near-field obstructions in the beam path.

**Distance & Detection Threshold** (`0xFF`)
Configure minimum and maximum distance gates and signal strength acceptance thresholds. Useful for suppressing ground returns at high speed or adjusting for varying ambient conditions.

---

## Installation Notes

1. Mount on solid, vibration-isolated bracket
2. Ensure adequate airflow around sensor body — extended-range operation generates more heat than QT128C2X
3. Power: DC 12–24 V, fused at 2 A
4. Cable: 1000BASE-T1 single-pair, max 40 m
5. **Note:** Only 1 TCP connection can be open at a time — ensure only one client connects
6. Enable Blooming Filter before testing at distances >100 m
7. Set horizontal resolution mode based on application speed/range requirements
8. Configure PTP master on network for timestamp accuracy <1 μs

---

## Extended Range Setup Checklist

- [ ] Enable Blooming Filter: TCP `0xF2` = 1
- [ ] Set horizontal resolution to 0.4° (20 Hz) or 0.2° (10 Hz): TCP `0x28`
- [ ] Set Return Mode to Last Return: TCP `0x1E`
- [ ] Set spin rate to 10 Hz for best SNR at range
- [ ] Verify PTP clock is synchronized
- [ ] Confirm Destination IP is reachable with gigabit link
- [ ] Validate point cloud at 200 m with a high-reflectivity target (truck, barrier)

---

*← [QT128C2X Specifications](QT128C2X-Specifications) | [Troubleshooting Guide](Troubleshooting-Guide) →*
