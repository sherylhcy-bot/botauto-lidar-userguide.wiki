# API Command Reference

Both the QT128C2X and OT128 support two control protocols:

- **HTTP(S) REST API** — human-readable, JSON responses, suitable for configuration tools and dashboards
- **TCP Binary Protocol (PTC)** — binary, low-latency, used for production control loops

---

## HTTP(S) API

### Request Format

```
https://<sensor_ip>/pandar.cgi?action=<action>&key1=value1&key2=value2
```

- **Sensor IP:** `192.168.1.201` (default)
- **HTTP Port:** 80 · **HTTPS Port:** 443
- **Actions:** `get` · `set` · `post`
- **CGI name:** always `pandar`
- **Response format:** JSON `{ "Head": { "ErrorCode": 0, "Message": "success" }, "Body": { ... } }`
- **Authentication (HTTPS):** Cookie `pandar_control` obtained via `action=post&cmd=login`

### Example Requests

```bash
# Get current spin rate
curl "http://192.168.1.201/pandar.cgi?action=get&key=spin_rate"

# Set spin rate to 10 Hz
curl "http://192.168.1.201/pandar.cgi?action=set&key=spin_rate&value=10"

# Get lidar operational status
curl "http://192.168.1.201/pandar.cgi?action=get&key=lidar_status"
```

---

## TCP Binary Protocol (PTC)

### Connection

```
Host: 192.168.1.201 (default)
Port: 9347 (default)
Max connections: 5 (QT128C2X) / 1 (OT128) ⚠️
Nagle algorithm: Disabled
```

### Message Frame Structure

```
Byte 0-1:  0x47 0x74          (protocol header, fixed)
Byte 2:    CMD                 (command code, 1 byte)
Byte 3:    RETURN_CODE         (fault code in response; 0x00 in request)
Byte 4-7:  PAYLOAD_LENGTH      (4 bytes, big-endian)
Byte 8+:   PAYLOAD             (variable length)
```

### Payload Data Types

| Type | Size | Byte Order |
|---|---|---|
| `unsigned char` | 1 byte | N/A |
| `char` | 1 byte | N/A |
| `string` | ≥2 bytes | ASCII, null-terminated |
| `unsigned short` | 2 bytes | **Little-endian** |
| `short` | 2 bytes | **Little-endian** |
| `unsigned int` | 4 bytes | **Little-endian** |
| `int` | 4 bytes | **Little-endian** |
| `long long` | 8 bytes | **Little-endian** |

> ⚠️ Note: While the outer message header uses **big-endian** byte order, all multi-byte integers within the payload use **little-endian** (host order).

---

## GET Commands

Query the current state or configuration of the sensor. No changes are made.

### Device Information & Status

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x09` | `lidar_status` | Operational state: temperature, voltage, power, rotation | Both |
| `0x27` | `lidar_monitor` | Real-time sensor diagnostics and health monitoring | Both |
| `0x07` | `inventory_info` | Hardware component details (serial numbers, part IDs) | Both |
| `0x08` | `config_info` | Complete current configuration snapshot | Both |
| — | `device_info` | Model name, serial number, firmware version | Both (HTTP) |

### Network Settings

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x20` | `destination_ip` | Current data receiver UDP destination IP | Both |
| `0x21` | `control_port` | Current TCP command port number | Both |
| `0x4D` | `http_mode` | Current HTTP / HTTPS / Mixed mode setting | Both |

### Scan Configuration

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x17` | `spin_rate` | Current rotation speed (Hz) | Both |
| `0x1E` | `return_mode` | Current return mode (single/dual and type) | Both |
| `0x2A` | `rotation_direction` | Current CW or CCW direction | Both |
| `0x1C` | `standby_mode` | Standby (1) or active (0) state | Both |
| `0x23` | `azimuth_fov` | Current horizontal FOV start/stop limits | Both |
| `0x35` | `freeze_frame_mode` | Single-frame capture mode status | Both |

### Filtering

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x48` | `retro_multi_reflection_filtering` | Retro-reflector ghost filter status | Both |
| `0x59` | `up_close_blockage_detection` | Near-field blockage detection filter status | Both |

### Synchronization

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x06` | `ptp_diagnostics` | PTP diagnostics: offset, delay, master identity | Both |
| `0x26` | `ptp_config` | Current PTP domain and configuration | Both |
| `0x3A` | `ptp_lock_offset` | Current PTP timing lock offset (μs) | Both |

### Calibration

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x05` | `angle_correction_file` | Elevation and azimuth angle offsets for all 128 channels | Both |
| `0xA9` | `firetime_correction` | Laser firing time calibration data | Both |
| `0xA8` | `channel_config` | Channel configuration parameters | Both |

### Security & Identity

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x72` | `customer_mac` | Custom MAC address (if registered) | Both |
| `0x2D` | `point_cloud_signature_state` | Point cloud data integrity signature state | Both |

---

## SET Commands

Modify sensor configuration. Changes typically take effect immediately; some require a sensor restart.

### Network

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x20` | `destination_ip` | Set UDP data receiver IP address | Both |
| `0x21` | `control_port` | Set TCP command port (default: 9347) | Both |
| `0x4E` | `http_mode` | Set HTTP / HTTPS / Mixed mode | Both |

### Scan Configuration

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x17` | `spin_rate` | Set rotation speed: 5–20 Hz | Both |
| `0x18` | `sync_angle` | Set frame sync reference angle (0°–360°) | Both |
| `0x1B` | `trigger_method` | Configure scan trigger mode | Both |
| `0x1C` | `standby_mode` | Enable (1) or disable (0) standby mode | Both |
| `0x1E` | `return_mode` | Set return mode: Single or Dual variants | Both |
| `0x2A` | `rotation_direction` | Set CW or CCW rotation direction | Both |
| `0x22` | `azimuth_fov` | Set horizontal FOV limits | Both |
| `0x34` | `freeze_frame_mode` | Enable/disable single-frame capture mode | Both |

### Filtering

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x48` | `retro_multi_reflection_filtering` | Enable (1) / disable (0) retro filter | Both |
| `0x59` | `up_close_blockage_detection` | Enable (1) / disable (0) blockage detection | Both |

### Synchronization

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x24` | `ptp_config` | Configure PTP domain and sync parameters | Both |
| `0x39` | `ptp_lock_offset` | Set PTP lock timing offset adjustment | Both |

### Security

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x42` | `login_password` | Set web interface authentication password | Both |
| `0x50` | `shared_secret_key` | Configure shared secret for authenticated access | Both |
| `0x3F` | `web_control_access` | Configure web interface access permissions | Both |

### Identity

| TCP Code | HTTP Key | Function | Models |
|---|---|---|---|
| `0x72` | `customer_mac` | Set custom MAC address identifier | Both |

---

## POST Commands (HTTP Only)

Actions that create or upload data — available via HTTP(S) only.

| HTTP Key / Endpoint | Function | Models |
|---|---|---|
| `cmd=login` | Establish authenticated HTTPS session; returns `pandar_control` cookie | Both |
| `customer_mac` | Register a custom MAC address | Both |
| `login_password` | Authenticate user with current password | Both |
| `change_login_password` | Change the web interface login password | Both |
| `azimuth_fov` | Apply pending FOV configuration changes | Both |
| `upgrade` | Initiate firmware / software upgrade | Both |
| `upload_client_ca_cert` | Upload client CA certificate for mutual TLS | Both |

---

## OT128-Exclusive Commands

These commands are **only available on the OT128** and have no equivalent on the QT128C2X.

| TCP Code | HTTP Key | Function |
|---|---|---|
| `0xF2` | `blooming_filter` | Enable/disable blooming artifact filter (critical for >100 m detection) |
| `0x28` | `horiz_resolution_mode` | Select horizontal angular resolution: 0.1° / 0.2° / 0.4° |
| `0xFF` | `detect_threshold` | Configure min/max detection thresholds and UDP payload type |

---

## Common Command Sequences

### Initial Setup

```
1. 0x08 — Get Config Info (verify defaults)
2. 0x20 — Set Destination IP (your receiver)
3. 0x17 — Set Spin Rate (10 Hz recommended)
4. 0x1E — Set Return Mode (Last Return for general use)
5. 0x24 — Set PTP Config (enable, domain 0)
6. 0x06 — Get PTP Diagnostics (verify sync)
```

### Health Check Sequence

```
1. 0x09 — Get Lidar Status (temp, voltage, state)
2. 0x27 — Get Lidar Monitor (real-time diagnostics)
3. 0x06 — Get PTP Diagnostics (clock sync state)
4. 0x3A — Get PTP Lock Offset (timing quality)
5. 0x08 — Get Config Info (verify configuration)
```

### OT128 Extended Range Setup

```
1. 0xF2 — Set Blooming Filter = 1
2. 0x28 — Set Horizontal Resolution = 0.4°
3. 0x1E — Set Return Mode = Last Return
4. 0x17 — Set Spin Rate = 10 Hz
5. 0x24 — Set PTP Config (ensure sync)
```

---

*← [Troubleshooting Guide](Troubleshooting-Guide) | [Error Codes](Error-Codes) →*
