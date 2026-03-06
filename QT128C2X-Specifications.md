

**Full name:** Hesai QT128C2X 128-Channel Mechanical LiDAR
**Operating Principle:** Time of Flight (ToF) — Mechanical rotation scanning
**Laser Safety:** Class 1 Eye Safe (IEC 60825-1:2014, EN 60825-1:2014+A11:2021)
**Grade:** Automotive-grade | IP6K7 & IP6K9K

---

## Core Sensing Specifications

| Parameter | Value |
|---|---|
| Number of Channels | 128 |
| Instrumented Range | 0.05 m to 50 m |
| Ranging Capability (10% reflectivity) | 20 m (channels 9–120); 15 m (channels 1–8, 121–128) |
| Ranging Accuracy (typical) | ±3 cm |
| Ranging Precision (typical) | 2 cm |
| Horizontal FOV | 360° |
| Vertical FOV | 105.2° (-52.6° to +52.6°) |
| Vertical Resolution | 0.4°–0.5° (channels 78–115); 0.8°–1.6° (other channels) |
| Wavelength | 940 nm (Near-infrared) |

---

## Performance

| Parameter | Value |
|---|---|
| Frame Rate | 10 Hz, 20 Hz |
| Valid Point Rate — Single Return | 864,000 pts/sec |
| Valid Point Rate — Dual Return | 1,728,000 pts/sec |
| Point Cloud Data Rate — Single Return | 42.23 Mbps |
| Point Cloud Data Rate — Dual Return | 84.46 Mbps |

---

## Channel Distribution

- 128 channels distributed unevenly from bottom (channel 1) to top (channel 128)
- Vertical resolution varies by channel group:
  - Channels 78–115: 0.4°–0.5° (highest density region)
  - Other channels: 0.8°–1.6°
- Each channel has individual angle correction calibration (retrievable via TCP command `0x05`)

---

## Return Modes

**Single Return (one point per laser pulse):**
- First Return
- Second Return
- Last Return
- Strongest Return

**Dual Return (two points per laser pulse — doubles data rate):**
- First + Last
- First + Strongest
- Last + Strongest
- Last + Last
- Strongest + Strongest

---

## Physical Specifications

| Parameter | Value |
|---|---|
| Height | 83.9 mm |
| Top Diameter | 85.9 mm |
| Bottom Diameter | 87.0 mm |
| Weight | 700 g |

---

## Electrical Specifications

| Parameter | Value |
|---|---|
| Rated Voltage | DC 12 to 24 V |
| Power Consumption (typical) | 12 W |
| Data Interface | Automotive Ethernet 1000BASE-T1 (slave mode) |
| Current Draw (typical) | ~0.5 A at 24 V |

---

## Environmental Specifications

| Parameter | Value |
|---|---|
| Operating Temperature | -40°C to +85°C |
| Storage Temperature | -40°C to +95°C |
| Humidity (Operating) | 10%–90% (non-condensing) |
| IP Rating | IP6K7 & IP6K9K |

---

## Synchronization

| Parameter | Value |
|---|---|
| Clock Source | PTP (IEEE 1588 Precision Time Protocol) |
| PTP Mode | Slave (external PTP master required) |
| PTP Clock Accuracy | <1 μs (typical) |
| PTP Clock Drift | <1 μs/s |
| PTP Ports (UDP) | 319, 320 |

---

## Communication Interface

### Automotive Ethernet
- Standard: 1000BASE-T1 (Single-pair Ethernet, SPE)
- Mode: Slave (sensor) ↔ Master (host)
- Max Cable Length: 40 m recommended
- Characteristic Impedance: 100 Ω
- Point cloud transmitted via UDP

### HTTP(S) REST API
- Default HTTP Port: **80**
- Default HTTPS Port: **443**
- Format: `https://<IP>/pandar.cgi?action=<get|set|post>&key=value`
- Authentication: Cookie-based (`pandar_control` token) for HTTPS
- Response Format: JSON with `Head` (ErrorCode, Message) and `Body`

### TCP Binary Protocol (PTC — Pandar TCP Commands)
- Default Port: **9347**
- Max Simultaneous Connections: **5**
- Header Bytes: `0x47 0x74`
- Byte Order: Big-endian (header); Little-endian (payload integers)
- Nagle's algorithm: Disabled
- Execution frequency: 1–10 ms per command

---

## Key Configuration Parameters

| Parameter | TCP Command | HTTP Key | Range / Options |
|---|---|---|---|
| Spin Rate | `0x17` | `spin_rate` | 5–20 Hz |
| Return Mode | `0x1E` | `return_mode` | See return modes above |
| Rotation Direction | `0x2A` | `rotation_direction` | CW / CCW |
| Standby Mode | `0x1C` | `standby_mode` | 0 (off) / 1 (on) |
| Azimuth FOV | `0x22` | `azimuth_fov` | 0°–360° |
| Destination IP | `0x20` | `destination_ip` | IPv4 address |
| Control Port | `0x21` | `control_port` | 1024–65535 (default 9347) |
| PTP Config | `0x24` | `ptp_config` | Domain, mode |
| PTP Lock Offset | `0x39` | `ptp_lock_offset` | Offset value (μs) |
| HTTP Mode | `0x4E` | `http_mode` | HTTP / HTTPS / Mixed |
| Retro Filter | `0x48` | `retro_multi_reflection_filtering` | 0 / 1 |
| Blockage Detection | `0x59` | `up_close_blockage_detection` | 0 / 1 |
| Freeze Frame | `0x34` | `freeze_frame_mode` | 0 / 1 |

---

## Filtering Features

**Retro Multi-Reflection Filtering** (`0x48`)
Removes spurious ghost points caused by retro-reflective surfaces (road signs, safety markings). Recommended when operating in environments with high-visibility retroreflectors.

**Up Close Blockage Detection** (`0x59`)
Detects and removes points caused by near-field obstructions (contamination on lens cover, mounting hardware in FOV).

**Noise Filtering**
General noise point removal for low-reflectivity and boundary regions.

**Nonlinear Reflectivity Mapping**
Optional mapping to linearize reflectivity intensity values for more consistent surface characterization.

---

## Installation Notes

1. Mount on vibration-isolated bracket aligned with desired scan plane
2. Power: Use 24 V automotive supply with 1–2 A fuse
3. Cable: 1000BASE-T1 single-pair, max 40 m
4. Assign host IP in same subnet as sensor (default: 192.168.1.x)
5. Configure Destination IP to point to your data receiver
6. Enable PTP clock sync with an IEEE 1588 master on network
7. Verify data reception with a packet capture tool before deployment

---

*← [Home](Home) | [Sensor Comparison](Sensor-Comparison) | [OT128 Specifications](OT128-Specifications) →*
