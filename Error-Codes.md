
## HTTP API Fault Codes

Returned in the `Head.ErrorCode` field of every HTTP response. A value of `0` indicates success.

```json
{
  "Head": {
    "ErrorCode": 2,
    "Message": "Error: Invalid Parameter"
  },
  "Body": {}
}
```

| Code | Name | Description | Action |
|---|---|---|---|
| `0` | ✅ Success | Request processed successfully | None |
| `1` | No Memory | Parsing succeeded but no memory available for the operation | Wait and retry; check for memory leaks in multi-connection setups |
| `2` | Invalid Parameter | One or more request parameters are out of range or wrong type | Review parameter names and valid value ranges |
| `3` | Not Supported | Feature not yet supported in this firmware version | Upgrade firmware or check firmware release notes |
| `4` | Upgrade Failure | Firmware upgrade failed | Retry upgrade; verify upgrade file integrity |
| `5` | Upgrading | Upgrade already in progress | Wait for upgrade to complete before sending commands |
| `6` | Authorization Failed | Authentication failed — incorrect credentials | Verify login credentials; reset password via web interface |
| `14` | Invalid CA Certificate | Client CA certificate is incorrect or corrupted | Re-upload a valid CA certificate |
| `15` | Parse Error | Request format parsing failed | Check JSON/XML syntax in request body |
| `400` | Bad Request | Malformed HTTP request structure | Review HTTP request formatting |
| `405` | Command Timeout | Command execution exceeded the timeout threshold | Retry; if recurring, check for blocking operations |
| `406` | Format Error | Incorrect data format in the request payload | Verify data types match expected format |
| `407` | Action Not Found | The specified action name does not exist | Check `action=` parameter spelling |
| `408` | CGI Not Found | The CGI endpoint name was not found | CGI name must be `pandar` |
| `409` | CGI Name Mismatch | The CGI name in the URL does not match the request | Ensure URL uses `/pandar.cgi` |
| `410` | Action Mismatch | The action parameter does not match the CGI capabilities | Verify `get`/`set`/`post` is appropriate for this command |
| `500` | Internal Server Error | Sensor internal server error | Power-cycle sensor; check firmware; contact support |
| `501` | Memory Allocation Failure | No memory available for pre-allocation | Reduce concurrent connections; power-cycle sensor |

---

## TCP Protocol Return Codes (PTC Fault Codes)

Returned in byte 3 (Return Code) of every TCP response frame. `0x00` indicates success.

```
Byte 0-1:  0x47 0x74   (header)
Byte 2:    CMD          (echo of request command)
Byte 3:    RETURN_CODE  ← this field
Byte 4-7:  LENGTH
Byte 8+:   PAYLOAD
```

| Hex | Name | Description | Action |
|---|---|---|---|
| `0x00` | ✅ No Fault | Command executed successfully | None |
| `0x01` | Invalid Input Parameter | Parameter value is out of range or wrong data type | Check parameter value ranges; refer to API command reference |
| `0x02` | Server Connection Failure | Sensor cannot connect to internal processing server | Power-cycle; check for thermal or power issues |
| `0x03` | No Valid Data | Command executed but returned no usable data | Retry; check if sensor is initialized and scanning |
| `0x04` | Insufficient Server Memory | Sensor server lacks memory for the requested operation | Reduce concurrent TCP connections; wait and retry |
| `0x05` | Command Not Supported | Feature not implemented in current firmware version | Upgrade firmware; check model compatibility |
| `0x06` | FPGA Communication Failure | Internal FPGA communication error — hardware issue | Power-cycle; if recurring, contact Hesai support |
| `0x07` | Internal Fault | General internal sensor fault | Power-cycle; firmware update; contact support |

---

## Lidar Operational Status Values

Returned by `Get Lidar Status` (TCP `0x09`, HTTP `lidar_status`).

| Value | State | Description | Action |
|---|---|---|---|
| `0` | Not Rotating | Powered off or pre-initialization | Wait for startup; check power supply |
| `1` | ✅ Normal Operation | Actively scanning and transmitting point cloud data | None |
| `2` | Standby Mode | Powered and responsive but not scanning | Send `Set Standby Mode = 0` to resume |
| `3` | Error / Fault | Thermal, electrical, or mechanical fault detected | Check temperature, voltage; see troubleshooting guide |
| `4` | Initializing | Startup sequence in progress | Wait 10–30 seconds for completion |
| `5` | Shutting Down | Graceful power-down sequence in progress | Wait for completion before removing power |

---

## PTP Synchronization Status

Returned by `Get PTP Diagnostics` (TCP `0x06`).

| State | Description | Action |
|---|---|---|
| **Not Synchronized** | Sensor is searching for a PTP master clock | Verify PTP master is on network; check ports 319/320 |
| **Synchronized** | Clock is locked to PTP master (<1 μs error) | Normal operation — no action required |
| **Unsynchronized** | Sensor has lost sync with PTP master (drift >1 μs) | Check network path; restart PTP config via `0x24` |

---

## Temperature Status

Reported as part of `Get Lidar Status` (TCP `0x09`) and `Get Lidar Monitor` (TCP `0x27`).

| Range | Status | Action |
|---|---|---|
| -40°C to +70°C | ✅ Normal | None |
| +70°C to +80°C | ⚠️ Warning | Monitor closely; consider reducing spin rate or improving cooling |
| >+80°C | 🛑 Critical | Sensor may shut down; immediately improve cooling |

---

## Voltage Status

Reported via `Get Lidar Status`.

| Range | Status | Action |
|---|---|---|
| 12–24 VDC | ✅ Normal | None |
| <11.5 VDC | ⚠️ Undervoltage | Check power supply; brownout may cause lockup |
| >25.5 VDC | 🛑 Overvoltage | Disconnect immediately; risk of hardware damage |

---

## Error Response Handling Flow

```
Send TCP/HTTP command
         │
         ▼
   Check return code
         │
    ┌────┴────┐
    │         │
   0x00      Other
    │         │
   ✅OK   Check table above
             │
        ┌────┴────────────────┐
        │                     │
    Transient            Persistent
   (0x03, 0x04)    (0x06, 0x07, 500, 501)
        │                     │
      Retry             Power-cycle
     (3x max)          → Contact support
```

---

*← [API Command Reference](API-Command-Reference) | [Quick Reference](Quick-Reference) →*
