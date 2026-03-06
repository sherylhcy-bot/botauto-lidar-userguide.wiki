# Troubleshooting Guide

This guide covers the 8 most common field issues with the QT128C2X and OT128 sensors. Each section includes symptoms, numbered diagnostic steps, and verified resolutions.

**Severity key:** 🔴 High · 🟡 Medium · 🟢 Low

---

## Table of Contents

1. [No Point Cloud Data Received](#1-no-point-cloud-data-received) 🔴
2. [PTP Clock Not Synchronizing](#2-ptp-clock-not-synchronizing) 🔴
3. [Temperature Warning / Thermal Shutdown](#3-temperature-warning--thermal-shutdown) 🔴
4. [Network Saturation / High Data Rate](#4-network-saturation--high-data-rate) 🟡
5. [Noisy / Invalid Range Measurements](#5-noisy--invalid-range-measurements) 🟡
6. [Sensor Not Responding to Commands](#6-sensor-not-responding-to-commands) 🔴
7. [Rotation Direction Not Changing](#7-rotation-direction-not-changing) 🟢
8. [OT128 Limited Detection at Extended Range](#8-ot128-limited-detection-at-extended-range) 🟡

---

## 1. No Point Cloud Data Received

**Affects:** Both models 🔴 High severity

### Symptoms
- Network interface shows no UDP traffic from sensor
- Host application receives no frames or receives corrupted/incomplete packets
- No scan data visible in point cloud viewer

### Diagnostic Steps

1. Verify physical Ethernet link is established — check link activity LEDs on both the sensor and the host NIC
2. Ping the sensor: `ping 192.168.1.201` — if no response, check IP configuration and subnet match
3. Query config info via TCP command `0x08` — verify the `Destination IP` field points to your receiver host
4. Confirm the sensor is NOT in Standby Mode:
   - TCP: send `0x1C` (Get Standby Mode)
   - HTTP: `http://192.168.1.201/pandar.cgi?action=get&key=standby_mode`
5. Check firewall rules: the UDP data port and TCP port 9347 must both be open on the host
6. Capture traffic with Wireshark or `tcpdump` — verify UDP packets are originating from the sensor IP
7. Check Point Cloud Signature state via TCP command `0x2D`

### Resolution

- **Fix 1:** Reconfigure Destination IP — TCP command `0x20` or HTTP `action=set&key=destination_ip&value=<host_ip>`
- **Fix 2:** Disable Standby Mode — HTTP `action=set&key=standby_mode&value=0`
- **Fix 3:** If ping fails, restore factory network defaults via web interface at `http://192.168.1.201`
- **Fix 4:** Upgrade firmware if all above steps fail to restore data transmission

---

## 2. PTP Clock Not Synchronizing

**Affects:** Both models 🔴 High severity

### Symptoms
- PTP status reports "Unsynchronized" or "Waiting for master"
- Timestamps in point cloud packets are unreliable
- Data from multiple sensors cannot be aligned in time

### Diagnostic Steps

1. Verify a PTP grandmaster clock is reachable on the network — PTP uses UDP ports **319** and **320**
2. Retrieve PTP diagnostics via TCP command `0x06` — check offset, delay, and master clock identity
3. Query the PTP lock offset: TCP command `0x3A` — values consistently >10 μs indicate poor sync
4. Verify that your network switch is **not blocking** PTP multicast traffic (224.0.1.129)
5. Check for PTP-unaware switches in the path — they add jitter and disrupt synchronization

### Resolution

- **Fix 1:** Re-apply PTP configuration: TCP command `0x24` (Set PTP Config)
- **Fix 2:** Adjust the PTP lock offset manually: TCP command `0x39` if consistent drift is observed
- **Fix 3:** Replace standard switches with IEEE 1588 boundary-clock-aware managed switches
- **Fix 4:** For multi-sensor deployments, ensure all sensors reference the same PTP domain (default: `0`) and the same sync angle reference (`0x18`)

---

## 3. Temperature Warning / Thermal Shutdown

**Affects:** Both models 🔴 High severity

### Symptoms
- `Get Lidar Status` (TCP `0x09`) returns temperature in warning range
- Sensor automatically stops transmitting data (thermal shutdown)
- Power-cycle restores operation temporarily but issue recurs

### Temperature Thresholds

| Range | State |
|---|---|
| -40°C to +70°C | ✅ Normal |
| +70°C to +80°C | ⚠️ Warning — monitor closely |
| >+80°C | 🛑 Critical — shutdown imminent |

### Diagnostic Steps

1. Query current temperature via TCP `0x09` (Get Lidar Status) or `0x27` (Lidar Monitor)
2. Measure ambient temperature at the physical sensor mounting location
3. Inspect housing exterior for dirt, grease, or contamination blocking heat dissipation
4. Verify power supply voltage is within 12–24 VDC — overvoltage increases heat
5. Check for any obstructions blocking airflow around the sensor body

> **OT128 Note:** Extended-range operation (200 m) generates more heat than close-range operation. Ensure additional cooling clearance for OT128 in high-ambient-temperature deployments.

### Resolution

- **Fix 1:** Improve ventilation at the mounting location — add airflow or relocate if possible
- **Fix 2:** Reduce spin rate (e.g., from 20 Hz → 10 Hz) to lower power dissipation: TCP `0x17`
- **Fix 3:** Clean lens cover and housing exterior with a dry microfiber cloth
- **Fix 4:** Add a thermal interface pad or heat sink bracket to the sensor housing
- **Fix 5:** Contact Hesai support if thermal shutdown occurs within the specified temperature range

---

## 4. Network Saturation / High Data Rate

**Affects:** Both models (especially OT128) 🟡 Medium severity

### Symptoms
- Packet loss detected at host receiver
- Incomplete or dropped point cloud frames
- Network utilization exceeds 80–100% on the receiving NIC

### Data Rate Reference

| Configuration | Approximate Data Rate |
|---|---|
| QT128C2X — Single return, 10 Hz | ~42 Mbps |
| QT128C2X — Dual return, 20 Hz | ~84 Mbps |
| OT128 — Max throughput | ~163 Mbps |

### Diagnostic Steps

1. Query current spin rate: TCP `0x17` — high Hz = higher data rate
2. Check return mode: TCP `0x1E` — dual return doubles throughput vs. single
3. For OT128: check horizontal resolution mode (`0x28`) — 0.1° mode generates maximum data
4. Verify network MTU is 1500 bytes and no fragmentation is occurring
5. Monitor host NIC utilization with `iftop`, `nethogs`, or equivalent tool

### Resolution

- **Fix 1:** Reduce spin rate from 20 Hz → 10 Hz — halves data rate: TCP `0x17`
- **Fix 2:** Switch from Dual Return to Single Return: TCP `0x1E`
- **Fix 3 (OT128):** Switch to 0.4° horizontal resolution: TCP `0x28`
- **Fix 4:** Limit azimuth FOV to your region of interest: TCP `0x22`
- **Fix 5:** Enable retro/blockage filtering to reduce valid point count

---

## 5. Noisy / Invalid Range Measurements

**Affects:** Both models 🟡 Medium severity

### Symptoms
- Random distance spikes in otherwise clean regions of the point cloud
- Missing data points in areas where obstacles are known to exist
- Reflectivity values inconsistent for the same surface material
- Ghost points clustered around retro-reflective targets (road signs, bollards)

### Diagnostic Steps

1. Visually inspect the sensor lens cover — clean gently with a dry microfiber cloth if contaminated
2. Identify retro-reflective surfaces in the FOV (signs, safety tape, license plates) — these cause multi-return artifacts
3. Assess ambient lighting — direct sunlight toward the sensor at 940 nm (QT128C2X) or 905 nm (OT128) increases noise floor
4. Verify target reflectivity exceeds 10% for measurements at rated range distances
5. Retrieve angle correction calibration: TCP `0x05` — verify calibration values are non-zero and valid

### Resolution

- **Fix 1:** Enable Retro Multi-Reflection Filtering: TCP `0x48` = 1 (HTTP: `retro_multi_reflection_filtering=1`)
- **Fix 2:** Enable Up Close Blockage Detection: TCP `0x59` = 1 for near-field noise
- **Fix 3 (OT128):** Enable Blooming Filter: TCP `0xF2` = 1 for artifacts at long range
- **Fix 4:** Switch to Last Return mode — most robust for highly reflective surfaces: TCP `0x1E`
- **Fix 5:** Add a sunshade or repositioning if direct sunlight is consistently entering the aperture

---

## 6. Sensor Not Responding to Commands

**Affects:** Both models 🔴 High severity

### Symptoms
- HTTP requests to `http://192.168.1.201` time out
- TCP commands return fault code `0x07` (Internal Fault)
- Web interface is unreachable
- No response to ping

### Diagnostic Steps

1. Ping sensor IP `192.168.1.201` — confirm basic L3 connectivity
2. Verify power supply voltage is within 12–24 VDC — brownout causes lockup
3. **For OT128:** Check that only **1 TCP connection** is active — additional connections cause lockout
4. **For QT128C2X:** Verify fewer than 5 TCP connections are open concurrently
5. Verify TCP port 9347 is reachable (`telnet 192.168.1.201 9347` or `nc -z`)
6. Try HTTP interface if TCP is unresponsive — they use separate internal servers

### Resolution

- **Fix 1:** Power-cycle the sensor — disconnect power for 10 seconds, then reconnect
- **Fix 2:** Close all existing TCP connections to the sensor, then retry
- **Fix 3:** Reset network configuration to factory defaults via web interface
- **Fix 4:** Perform firmware update if sensor responds intermittently
- **Fix 5:** If the sensor remains unresponsive after power-cycle, contact Hesai technical support

---

## 7. Rotation Direction Not Changing

**Affects:** Both models 🟢 Low severity

### Symptoms
- `Set Rotation Direction` command (TCP `0x2A`) returns `0x00` (success) but direction is unchanged
- Point cloud azimuth values increment in the wrong direction
- Observation: CW/CCW setting in web interface shows the new value but sensor still rotates the original direction

### Diagnostic Steps

1. Verify current direction via HTTP: `action=get&key=rotation_direction`
2. Confirm command payload byte encoding is correct (big-endian header, little-endian payload value)
3. Check whether active streaming is running during the direction change attempt

### Resolution

- **Fix 1:** Enter Standby Mode first (`0x1C` = 1), send the direction change command (`0x2A`), then resume (`0x1C` = 0)
- **Fix 2:** Wait 2–3 seconds after issuing the direction command for the mechanical transition to complete
- **Fix 3:** Verify the change in raw data — CW rotation increments azimuth from 0° to 360°; CCW decrements

---

## 8. OT128 Limited Detection at Extended Range

**Affects:** OT128 only 🟡 Medium severity

### Symptoms
- OT128 not achieving the rated 200 m detection range at 10% reflectivity
- Objects at >100 m appear as sparse, noisy, or missing data in the point cloud
- Near-field detection is normal; degradation only at distance

### Diagnostic Steps

1. Check horizontal resolution mode: TCP `0x28` — the 0.1° high-resolution mode reduces effective range for low-reflectivity targets
2. Verify Blooming Filter is enabled: TCP `0xF2` — should be `1` for long-range use
3. Check detection threshold configuration: TCP `0xFF` — thresholds may be too conservative
4. Verify Return Mode is set to Last Return: TCP `0x1E` — most reliable for extended range
5. Assess environmental conditions: rain, fog, and dust dramatically reduce effective LiDAR range

### Resolution

- **Fix 1:** Switch to 0.4° horizontal resolution mode: TCP `0x28` = 2 — improves range at cost of lateral detail
- **Fix 2:** Enable Blooming Filter: TCP `0xF2` = 1
- **Fix 3:** Reduce spin rate to 10 Hz — longer integration per point improves SNR at range: TCP `0x17`
- **Fix 4:** Set Return Mode to Last Return: TCP `0x1E`
- **Fix 5:** Verify test target meets ≥10% reflectivity at the rated range distance

---

## Performance Tuning Summary

| Goal | Steps |
|---|---|
| **Maximum range (OT128)** | Enable `0xF2` · Set `0x28` to 0.4° · Last Return · 10 Hz |
| **Maximum resolution (QT128C2X)** | 20 Hz · First Return · Disable unnecessary filters |
| **Minimum power** | Standby when idle · 5 Hz · Single return · Limit FOV |
| **Minimum network bandwidth** | 5–10 Hz · Single return · Limit azimuth FOV · Enable filters |
| **Multi-sensor time sync** | PTP on all sensors · Same domain · Same sync angle |

---

*← [OT128 Specifications](OT128-Specifications) | [API Command Reference](API-Command-Reference) →*
