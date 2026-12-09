# Nudge: sEMG Active Rehabilitation Wearable

**Nudge** is an advanced active-rehabilitation assistive wearable designed for patients recovering from neurological injuries (e.g., Stroke, TBI). By combining high-frequency **Surface Electromyography (sEMG)**, **Edge Artificial Intelligence (TinyML)**, and **Dual-Drive Mechanical Actuation**, Nudge bridges the gap between passive therapy and intentional motor recovery.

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

*   **`/App`**: Android Studio project built with Jetpack Compose, Material3, Room SQLCipher, and Hilt.
*   **`/Software/XIAO_C6_Firmware`**: Production C++ firmware for the XIAO ESP32-C6, including FreeRTOS tasks and the Edge Impulse C++ library.
*   **`/Software/ServoController`**: Hardware benchmarking suite for PCA9685 calibration and cable tension testing.

---



## License & Attribution

Distributed under the **MIT License**. Created as part of the Nudge Active Rehabilitation Project.
