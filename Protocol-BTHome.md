# Protocol: BTHome (BLE Sensor Broadcasts)

**BTHome** is an open, energy-efficient Bluetooth Low Energy (BLE) payload standard designed for battery-powered smart home sensors and IoT devices.

- **Official Website**: [https://bthome.io/](https://bthome.io/)
- **HomeNode Module**: `modules/bthome` (`homenode-module-bthome`)
- **Transport**: Bluetooth Low Energy (BLE) Advertising Data (Non-connectable broadcasts)
- **Encryption**: Optional pre-shared key (AES-CCM 128-bit with 4-byte counter and 4-byte MIC)

---

## 1. Why BTHome?

Traditional BLE devices require a bilateral connection (GATT connection), which drains battery power and limits the number of simultaneously connected sensors. 

BTHome operates **entirely via passive BLE advertisements**:
- Sensors broadcast their data payload every few seconds or when an event occurs (e.g. button click, motion detected).
- Receivers (like HomeNode Server via a local Bluetooth adapter or ESP32 Bluetooth Proxies) passively listen and decode the packets.
- Sensor batteries last 1 to 5 years (e.g. CR2032 coins).

---

## 2. Prominent BTHome Devices

| Device Family | Examples | Broadcast Data |
|---|---|---|
| **Shelly BLU** | Shelly BLU Button 1, BLU Door/Window, BLU Motion, BLU H&T | Battery %, Button click (single, double, triple, long), Window open/close, Lux, Temperature, Humidity |
| **BTHome DIY Sensors** | ESPHome BTHome, Arduino BLE, Zephyr, Nordic nRF52 | Any custom sensor values |
| **Environmental Beacons** | Xiaomi Mijia with BTHome custom firmware, Qingping | Temperature, Humidity, Pressure, Battery |

---

## 3. Protocol Versions & Service UUIDs

BTHome defines standardized Service Data UUIDs in the BLE advertisement:

- **BTHome V2 (Latest)**: Service Data UUID `0xFCD2` (16-bit)
- **BTHome V1 (Legacy)**: Service Data UUID `0x181C` (Ambient Temperature) or `0x181E` (Bond Management)

### BTHome V2 Packet Structure

```
[Length] [Service Data Type (0x16)] [UUID: 0xD2, 0xFC] [BTHome BExt Byte] [Object 1: ID, Data...] [Object 2...]
```

The BTHome header byte (BExt) defines flags:
- Bit 0: Encryption enabled (`0` = plaintext, `1` = encrypted payload)
- Bit 2-4: BTHome version (`010` = Version 2)

### Measurement Object Types (IDs)
Standard object IDs encode measurement types with explicit units:
- `0x00`: Packet ID (counter)
- `0x01`: Battery percentage (`%`, uint8)
- `0x02`: Temperature (`0.01 °C`, sint16)
- `0x03`: Humidity (`0.01 %`, uint16)
- `0x04`: Pressure (`0.01 hPa`, uint24)
- `0x05`: Illuminance (`0.01 lux`, uint24)
- `0x0F`: Generic Boolean (`0` or `1`, uint8)
- `0x1A`: Door/Window contact sensor (`0` = closed, `1` = open)
- `0x21`: Motion sensor (`0` = clear, `1` = detected)
- `0x3A`: Button press event (`1` = press, `2` = double, `3` = triple, `4` = long press)

---

## 4. Encryption (AES-CCM)

For tamper-resistant and privacy-preserving sensors (like door/window sensors and buttons), BTHome supports payload encryption:
- **Cipher**: AES-128-CCM
- **Key**: 16-byte pre-shared encryption key (bind key provided by manufacturer app, e.g. Shelly Smart Control)
- **Nonce**: 13 bytes formed by device MAC address (6 bytes), Service UUID (2 bytes), BTHome Header (1 byte), and 4-byte Counter.
- **Verification**: 4-byte MIC tag ensures packets cannot be spoofed or replayed.

---

## 5. HomeNode Integration Architecture

```
[ Shelly BLU Sensors ]  ──(BLE Advertisements)──► [ HomeNode Server: bthome-module ]
                                                               │
                                                               ▼ (gRPC UDS)
                                                    [ HomeNode Supervisor ]
                                                               │
                              ┌────────────────────────────────┴───────────────────────────────┐
                              ▼                                                                ▼
                    [ Web Dashboard & HMI ]                                          [ Matter Bridge ]
                    (Live Sensor Readings & Battery)                           (Exposed as Matter Sensor)
```

1. **Modular Process**: `homenode-module-bthome` runs as an independent process managed by the supervisor.
2. **Platform Support**:
   - macOS / Linux native BLE adapter via standard BLE scanning libraries (e.g. `bluer` on Linux, `btleplug` cross-platform).
   - Remote BLE Proxies (e.g. ESPHome Bluetooth Proxy over Wi-Fi / UDP).
3. **Automatic Entity Creation**: Discovered BTHome beacons are automatically inventoried under `Sensors & Detectors` with live battery levels and measurements.
