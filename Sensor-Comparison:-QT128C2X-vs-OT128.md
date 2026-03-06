
## Core Specification Comparison

| Parameter | 🔵 QT128C2X | 🟣 OT128 | Winner |
|---|---|---|---|
| **Instrumented Range** | 0.05 – 50 m | 0.3 – 230 m | OT128 |
| **Range at 10% Reflectivity** | 20 m (ch 9–120) / 15 m (ch 1–8, 121–128) | 1 – 200 m | OT128 |
| **Ranging Accuracy** | ±3 cm (typical) | ±3 cm (3–200 m, typical) | Equal |
| **Ranging Precision** | 2 cm (typical) | ±3 cm | QT128C2X |
| **Channels** | 128 | 128 | Equal |
| **Wavelength** | 940 nm | 905 nm | Context-dependent |
| **Laser Class** | Class 1 Eye Safe | Class 1 Eye Safe | Equal |

---

## Field of View

| Parameter | 🔵 QT128C2X | 🟣 OT128 |
|---|---|---|
| **Horizontal FOV** | 360° | 360° |
| **Vertical FOV** | **105.2°** (-52.6° to +52.6°) | 40° (-25° to +15°) |
| **Best Vertical Resolution** | 0.4°–0.5° (channels 78–115) | **0.125°** (channels 24–89) |
| **Vertical Resolution (mid)** | 0.8°–1.6° (other channels) | 0.36° (channels 8–24, 89–121) |
| **Horizontal Resolution** | Fixed (spin rate dependent) | **Configurable:** 0.1° / 0.2° / 0.4° |

> **Key insight:** QT128C2X has a far wider vertical FOV (105.2°) — ideal for close-range urban scanning where tall structures and pedestrians need to be seen above/below. OT128 has a narrower but more finely resolved vertical FOV focused on the road plane — optimized for highway-speed ADAS.

---

## Performance

| Parameter | 🔵 QT128C2X | 🟣 OT128 |
|---|---|---|
| **Frame Rate** | 10 Hz, 20 Hz | 10 Hz, 20 Hz |
| **Point Rate (single return)** | 864,000 pts/s | — |
| **Point Rate (dual return)** | 1,728,000 pts/s | — |
| **Point Rate (maximum)** | 1,728,000 pts/s | **2,560,000 pts/s** |
| **Data Rate (single return)** | 42.23 Mbps | — |
| **Data Rate (dual return)** | 84.46 Mbps | ~163 Mbps |

---

## Return Modes

| Mode | 🔵 QT128C2X | 🟣 OT128 |
|---|---|---|
| **Single — First** | ✅ | ✅ |
| **Single — Last** | ✅ | ✅ |
| **Single — Strongest** | ✅ | ✅ |
| **Single — Second** | ✅ | ❌ |
| **Dual — First + Last** | ✅ | ✅ |
| **Dual — First + Strongest** | ✅ | ✅ |
| **Dual — Last + Strongest** | ✅ | ✅ |
| **Dual — Last + Last** | ✅ | ❌ |
| **Dual — Strongest + Strongest** | ✅ | ❌ |

---

## Electrical & Physical

| Parameter | 🔵 QT128C2X | 🟣 OT128 |
|---|---|---|
| **Rated Voltage** | DC 12–24 V | DC 12–24 V |
| **Power Consumption** | **12 W** (typical) | 12–15 W |
| **Height** | 83.9 mm | ~84 mm |
| **Top Diameter** | 85.9 mm | ~86 mm |
| **Bottom Diameter** | 87.0 mm | ~87 mm |
| **Weight** | 700 g | ~700 g |
| **Data Interface** | Automotive Ethernet 1000BASE-T1 | Automotive Ethernet 1000BASE-T1 |

---

## Environmental & Safety

| Parameter | 🔵 QT128C2X | 🟣 OT128 |
|---|---|---|
| **Operating Temperature** | -40°C to +85°C | -40°C to +85°C |
| **Storage Temperature** | -40°C to +95°C | -40°C to +95°C |
| **Humidity (Operating)** | 10%–90% non-condensing | 10%–90% non-condensing |
| **IP Rating** | **IP6K7 & IP6K9K** | Automotive-grade |
| **Laser Safety** | IEC 60825-1:2014, EN 60825-1:2014+A11:2021 | IEC 60825-1:2014 |

---

## Synchronization

| Parameter | 🔵 QT128C2X | 🟣 OT128 |
|---|---|---|
| **Clock Source** | PTP (IEEE 1588) | PTP (IEEE 1588) |
| **PTP Accuracy** | <1 μs (typical) | <1 μs (typical) |
| **PTP Clock Drift** | <1 μs/s | <1 μs/s |

---

## Connectivity

| Parameter | 🔵 QT128C2X | 🟣 OT128 |
|---|---|---|
| **Default IP** | 192.168.1.201 | 192.168.1.201 |
| **TCP Control Port** | 9347 | 9347 |
| **HTTP Port** | 80 | 80 |
| **HTTPS Port** | 443 | 443 |
| **Max TCP Connections** | **5** | **1** ⚠️ |
| **TCP Protocol** | Pandar TCP Commands (PTC) | Pandar TCP Commands (PTC) |
| **HTTP Auth** | Cookie-based (pandar_control) | Cookie-based (pandar_control) |

---

## Filtering Capabilities

| Filter | 🔵 QT128C2X | 🟣 OT128 |
|---|---|---|
| **Noise Filtering** | ✅ | ✅ |
| **Retro Multi-Reflection Filtering** | ✅ (TCP 0x48) | ✅ (TCP 0x48) |
| **Up Close Blockage Detection** | ✅ (TCP 0x59) | ✅ (TCP 0x59) |
| **Blooming Filter** | ❌ | ✅ (TCP 0xF2) |
| **Distance / Detection Threshold** | ❌ | ✅ (TCP 0xFF) |

---

## Application Guidance

| Use Case | Recommended Model | Reason |
|---|---|---|
| Urban autonomous driving | 🔵 QT128C2X | Wide 105° vertical FOV captures pedestrians, cyclists, tall objects |
| Highway ADAS / cruise control | 🟣 OT128 | 230 m range detects vehicles early at highway speeds |
| Parking / low-speed maneuvering | 🔵 QT128C2X | 0.05 m minimum range; wide FOV for close obstacles |
| Intersection monitoring | 🔵 QT128C2X | 360° + wide vertical covers all approach angles |
| Tunnel / bridge detection | 🟣 OT128 | Extended range; narrow FOV avoids overhead clutter |
| High-speed convoy following | 🟣 OT128 | Long range + 0.125° vertical resolution on road plane |
| Multi-sensor fusion (5+ streams) | 🔵 QT128C2X | Supports 5 simultaneous TCP connections |
| Power-constrained applications | 🔵 QT128C2X | 12 W vs 12–15 W; standby mode |

---

*← [Home](Home) | [QT128C2X Specifications](QT128C2X-Specifications) | [OT128 Specifications](OT128-Specifications) →*
