# Nudge: sEMG Active Rehabilitation Wearable

**Nudge** is an advanced active-rehabilitation assistive wearable designed for patients recovering from neurological or physical injuries (e.g., Stroke, TBI, arthritis). By combining high-frequency **Surface Electromyography (sEMG)**, **Edge Artificial Intelligence (TinyML)**, and **Dual-Drive Mechanical Actuation**, Nudge bridges the gap between passive therapy and intentional motor recovery.

---

## Key Innovations

### 1. Edge-AI sEMG Classification (TinyML)
* **Local Inference:** A quantized 3-layer Neural Network runs locally on the **XIAO ESP32-C6** microcontroller via TensorFlow Lite Micro, eliminating cloud latency.
* **Triple-Channel Bio-Sensing:** Captures 50Hz muscle envelopes across 3 MyoWare channels (D0, D1, D2).

### 2. Actuation
* **Power Take-Off (PTO) Transmission:** Uses a dedicated servo (ID 0) calibrated to a 60° lock-angle to release device tension.
* **Pull-Pull Tendon Control:** Automatically balances 4 Grasp spools (IDs 1, 2, 4, 5) and 1 Retraction spool (ID 3). Servos are mounted far away from the arm to minimize load on the wearer.

### 3. Dual-Role Mobile Clinical App (Android)
* **High-Speed BLE Streaming:** Uses a custom binary **Type-Length-Value (TLV)** protocol for 50Hz sub-50ms data streaming.
* **Interactive Therapy & Gamification:** sEMG-driven "Flappy Bird" minigame and guided 10-set calibration protocols encourage compliance.
* **Physician Insights:** Secure notes system (SQLCipher 256-bit) for clinical tracking.
---

## System Architecture

```mermaid
graph TD
    subgraph Hardware ["Microcontroller & Sensors"]
        sEMG["3x sEMG Sensors (D0, D1, D2)"] -->|Analog 12-bit| C6["XIAO ESP32-C6"]
        C6 -->|I2C 50Hz| PCA["PCA9685 PWM Driver"]
        PCA -->|6x Channels| Servos["DSS-M15S 270° Servos"]
    end

    subgraph EdgeAI ["TinyML Engine"]
        C6 -->|200ms Window| Model["TensorFlow Lite Neural Net"]
        Model -->|High Confidence >80%| Actuation["Antagonistic Logic (Grasp/Retract)"]
    end

    subgraph App ["Android App (Jetpack Compose)"]
        C6 <-->|BLE 5.3 Custom TLV| BLE["BluetoothLeService"]
        BLE --> UI["Dashboard & Calibration Suite"]
        UI --> DB[("SQLCipher Encrypted DB")]
    end
```

---

## Repository Structure

```
NudgeV1/
├── App/                     # Android mobile application workspace
│   └── android/             # Android Studio project (Jetpack Compose, Hilt, Room SQLCipher)
├── Hardware/                # Physical exoskeleton mechanical & electrical design assets
│   ├── CAD Models           # 3D printable chassis & housing files (.stl, .3mf)
│   └── Schematics           # Circuit schematics & wiring diagrams (.pdf, .eprj)
├── Software/                # Embedded firmware & microcontroller software stack
│   ├── XIAO_C6_Firmware/    # Primary C++/Arduino firmware for XIAO ESP32-C6
│   ├── BLESystem/           # Custom Binary TLV BLE communication stack
│   ├── ServoController/     # PCA9685 PWM driver & tendon actuation module
│   └── NudgeController/     # PlatformIO embedded development workspace
└── tmp_PresentationStuff/   # Media assets and presentation renders
```

### Main Directories Overview

* **[`/App`](./App)**: Native Android clinical and patient platform built with Kotlin, Jetpack Compose, Material3, Hilt, and Room SQLCipher.
  * **`App/android/app`**: Contains the source code for real-time 50Hz sEMG biofeedback visualization, gamified therapy exercises (e.g., Flappy Bird minigame), guided calibration flows, and physician insights portal.

* **[`/Hardware`](./Hardware)**: Physical design specifications, CAD models, and electrical circuit schematics for the wearable device.
  * **3D CAD Files**: Contains 3D printable exoskeleton structures, pulley mounts, cable guides, and sensor housings (`.stl`, `.3mf`, EasyEDA `.eprj`).
  * **Electrical Diagrams**: Schematic diagrams (`.pdf`) covering pinouts and wiring for the XIAO ESP32-C6, MyoWare 2.0 sEMG sensors, and PCA9685 16-channel servo driver.

* **[`/Software`](./Software)**: Centralized firmware codebase and embedded control suites for the microcontroller ecosystem.
  * **`XIAO_C6_Firmware/`**: Production firmware for the XIAO ESP32-C6 microcontroller. Handles triple-channel sEMG envelope sampling, TensorFlow Lite / Edge Impulse neural net inference, and BLE streaming.
  * **`BLESystem/`**: Implementation of the custom binary Type-Length-Value (TLV) protocol over Bluetooth Low Energy (BLE 5.3) for low-latency telemetry transmission.
  * **`ServoController/`**: High-precision motor control software for the PCA9685 PWM driver, managing pull-pull tendon tension and Power Take-Off (PTO) locking mechanisms.
  * **`NudgeController/`**: PlatformIO workspace configured for modular firmware development and automated testing.

* **`/tmp_PresentationStuff`**: Media storage containing casing renders (`CaseV1.png`), project presentation diagrams, and promotional materials.

---



## License & Attribution

Distributed under the **MIT License**. Created as part of the Nudge Active Rehabilitation Project.
