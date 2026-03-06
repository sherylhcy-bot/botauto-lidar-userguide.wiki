# Hesai LiDAR Sensor Support Center

> **Sensor models covered:** QT128C2X · OT128
> **Document sources:** User Manuals (Q03, O01) · HTTP API (ARQ03) · TCP API (ARQ03, ARO01)
> **Last updated:** March 2026

---

## 📌 What Is This Wiki?

This wiki is a consolidated technical support reference for Hesai's **QT128C2X** and **OT128** 128-channel mechanical LiDAR sensors. It is compiled from official Hesai documentation and designed to help engineers rapidly:

- Compare sensor capabilities side-by-side
- Diagnose and resolve field issues
- Look up API commands and error codes
- Reference configuration parameters and defaults

---

## 🗺️ Wiki Navigation

| Section | Description |
|---|---|
| [Sensor Comparison](Sensor-Comparison) | Full spec comparison: QT128C2X vs OT128 |
| [QT128C2X Specifications](QT128C2X-Specifications) | Complete specs, features, and configuration for QT128C2X |
| [OT128 Specifications](OT128-Specifications) | Complete specs, features, and configuration for OT128 |
| [Troubleshooting Guide](Troubleshooting-Guide) | Step-by-step diagnostics for 8 common issues |
| [API Command Reference](API-Command-Reference) | Full HTTP and TCP/PTC command listing |
| [Error Codes](Error-Codes) | HTTP fault codes, TCP return codes, status values |
| [Quick Reference](Quick-Reference) | Cheat sheets: defaults, tuning, data types |

---

## ⚡ At a Glance

| | 🔵 QT128C2X | 🟣 OT128 |
|---|---|---|
| **Max Range** | 50 m | **230 m** |
| **Vertical FOV** | **105.2°** | 40° |
| **Best For** | Urban / close-range 3D | Highway / ADAS / long-range |
| **Channels** | 128 | 128 |
| **Frame Rate** | 10 / 20 Hz | 10 / 20 Hz |
| **Default IP** | 192.168.1.201 | 192.168.1.201 |
| **TCP Port** | 9347 | 9347 |
| **Max TCP Connections** | 5 | **1 only** |

---

## 🚀 Quick Start

### 1. Connect

Both sensors use **Automotive Ethernet (1000BASE-T1, single-pair)**. The sensor operates as the **slave** and your host as the master.

```
Default IP:   192.168.1.201
TCP Port:     9347  (command control)
HTTP Port:    80    (web interface)
HTTPS Port:   443   (secure web interface)
```

### 2. Verify Connectivity

```bash
# Ping the sensor
ping 192.168.1.201

# Open web interface
http://192.168.1.201
```

### 3. First TCP Command

Send a `Get Config Info` request (command `0x08`) to verify the sensor is responding:

```
Header:   0x47 0x74
CMD:      0x08
Payload:  (none)
```

---

## 📡 Communication Protocols

The sensors support three communication interfaces:

**Automotive Ethernet (1000BASE-T1)**
Point cloud data is transmitted over UDP via 1000BASE-T1 (single-pair Ethernet). Up to 40 m cable length, 100 Ω characteristic impedance.

**HTTP(S) REST API**
Human-readable JSON-based configuration API. Use `GET`, `SET`, and `POST` actions via `https://<IP>/pandar.cgi?action=<action>&key=value`.

**TCP Binary Protocol (PTC — Pandar TCP Commands)**
Binary protocol for high-performance command/response cycles. Header bytes `0x47 0x74`, big-endian framing, payload in little-endian. 1–2 ms per command execution.

---

## ⚠️ Critical Notes

> **OT128 TCP connections:** The OT128 supports only **1 simultaneous TCP connection**. Always close existing connections before opening new ones.

> **PTP synchronization:** Both sensors require an external PTP (IEEE 1588) master on the network for accurate timestamping. PTP uses UDP ports 319 and 320.

> **Eye safety:** Both sensors are **Class 1 Eye Safe** per IEC 60825-1:2014. No special laser safety precautions are required during normal operation.

---

*Sources: QT128C2X User Manual Q03-en-260110 · OT128 User Manual O01-en-260110 · QT128C2X HTTP API ARQ03-en-260210 · QT128C2X TCP API ARQ03-en-260210 · OT128 TCP API ARO01-en-250910*

