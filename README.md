# Wear OS Health Sync Prototype — SPEC

## Overview
A prototype Wear OS application that:
- Integrates **heart rate** and **step count** sensors via Health Services API.
- Synchronizes data to an Android smartphone using **BLE (Bluetooth Low Energy)**.
- Demonstrates **wearable system integration** and **low-power optimization** strategies.

---

## System Architecture
```
[Wear OS Device] --(BLE GATT Client)--> [Android Smartphone (Companion App)]
   |                                           |
   |--- Heart Rate Sensor (BPM)                |--- BLE GATT Server
   |--- Step Counter (Steps)                   |--- Display Synced Data
   |
   |--- PassiveMonitoringClient (Low Power)    |--- Simple UI
```

---

## Features

### Wear OS App
- **Sensor Integration**
  - Heart Rate (BPM) via Health Services.
  - Step Count (Cumulative) via Health Services.
- **UI**
  - Display real-time BPM and steps.
- **Low-Power Optimization**
  - Use `PassiveMonitoringClient` for background updates.
  - Suspend updates when screen is off.
- **BLE Sync**
  - Acts as **GATT Client**.
  - Sends latest heart rate & step data every 10s.

### Android Companion App
- **BLE Receiver**
  - Implements **GATT Server** with custom UUIDs:
    - `0x01` → Heart Rate
    - `0x02` → Step Count
- **UI**
  - Displays received BPM & step data.
  - Simple list or text view.

---

## Data Flow
1. Wear OS collects BPM + step count from sensors.
2. Data packaged into BLE characteristics.
3. BLE writes to Android Companion App.
4. Companion App updates UI with new values.

---

## Technical Stack
- **Languages**: Kotlin
- **APIs**:
  - AndroidX Health Services
  - Bluetooth Low Energy (GATT)
- **Modules**:
  - Wear OS Module
  - Android App Module
- **Tools**:
  - Android Studio
  - Wear OS Emulator + Physical Device (optional)

---

## Deliverables
- Working Wear OS app showing BPM & step count.
- Android Companion App receiving & displaying data.
- README with:
  - Architecture diagram
  - Setup & run instructions
  - Demo screenshots
