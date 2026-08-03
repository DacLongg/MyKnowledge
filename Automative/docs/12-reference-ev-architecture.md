# 12. Kiến trúc tham chiếu cho một xe điện hiện đại

## 1. Mục tiêu mẫu

Kiến trúc này minh họa một EV có:

- ADAS cấp hỗ trợ lái.
- Cockpit kết nối.
- OTA và remote diagnostics.
- Zonal body architecture.
- ECU chuyên dụng cho battery, inverter, brake và steering.
- Kết hợp AUTOSAR Classic và Adaptive.

## 2. Top-level architecture

```mermaid
flowchart TB
    CLOUD[OEM Cloud] <-->|4G/5G| TBOX[T-Box]
    TBOX <-->|Ethernet| SGW[Secure Central Gateway]
    SGW <-->|Ethernet| HPC[Vehicle/ADAS HPC<br/>Adaptive AUTOSAR + Linux]
    SGW <-->|Ethernet| COC[Cockpit Computer]
    SGW <-->|CAN FD| VCU[VCU - Classic]
    SGW <-->|CAN FD| ESC[ESC/Brake - Classic]
    SGW <-->|CAN FD| EPS[EPS - Classic]
    SGW <-->|Ethernet| ZF[Front Zone Controller]
    SGW <-->|Ethernet| ZR[Rear Zone Controller]

    VCU <-->|CAN FD| BMS[BMS - Classic]
    VCU <-->|CAN FD| INV[Inverter - Classic]
    VCU <-->|CAN FD| OBC[OBC/DC-DC]

    HPC <-->|Ethernet| CAM[Front/Surround Cameras]
    HPC <-->|Ethernet/CAN FD| RAD[Radars]
    ZF -->|LIN/local I/O| FRONT[Lights, wiper, front sensors]
    ZR -->|LIN/local I/O| REAR[Doors, seats, rear lights]
```

## 3. Phân bổ nền tảng

| ECU | Nền tảng | Lý do |
|---|---|---|
| HPC | Adaptive AUTOSAR/Linux | compute cao, service-oriented |
| VCU | Classic AUTOSAR | hard real-time, torque coordination |
| BMS | Classic AUTOSAR | safety, deterministic control |
| ESC/EPS | Classic AUTOSAR | actuator loop và ASIL cao |
| Zone controller | Classic AUTOSAR/RTOS | I/O, power, network management |
| Cockpit | Linux/Android/QNX | multimedia/HMI |
| T-Box | Linux/RTOS | connectivity và OTA client |

## 4. ADAS-to-actuator path

```mermaid
sequenceDiagram
    participant S as Sensors
    participant H as ADAS HPC
    participant G as Secure Gateway
    participant E as ESC/EPS
    participant V as VCU
    S->>H: Timestamped sensor data
    H->>H: Perception + planning
    H->>G: Motion request with E2E data
    G->>E: Brake/steer target
    G->>V: Torque target/limit
    E->>E: Local closed-loop control
    V->>V: Local torque coordination
    E-->>H: Vehicle dynamics/status
    V-->>H: Powertrain status
```

## 5. Power and wake architecture

```mermaid
stateDiagram-v2
    [*] --> Sleep
    Sleep --> PartialWake: keyless/charger/remote request
    PartialWake --> Ready: user start or charge authorization
    Ready --> Drive: HV ready + gear request
    Drive --> Ready: park
    Ready --> Shutdown: ignition off
    Shutdown --> Sleep: NvM complete + network sleep
```

Zone controller hoặc BCM quản lý local load; VCU/BMS quản lý HV state; gateway điều phối network wake.

## 6. Update strategy

- HPC/cockpit/T-Box: package-based A/B update.
- MCU ECU: UDS flashing qua gateway, dual bank nếu tài nguyên cho phép.
- Vehicle update orchestrator kiểm tra dependency giữa VCU, BMS và inverter.
- Gateway chặn drive-enable trong update session.
- Post-update chạy compatibility và health check.

## 7. Safety concept tóm tắt

- HPC không điều khiển trực tiếp gate driver hay hydraulic valve.
- ESC/EPS/VCU kiểm tra range, rate, freshness và plausibility của target từ HPC.
- Mất HPC: giữ manual driving hoặc degraded assistance tùy item definition.
- Mất Ethernet: actuator ECU giữ local safe behavior.
- BMS có independent protection path cho overvoltage/overcurrent/overtemperature.

## 8. Security concept tóm tắt

- T-Box/cockpit nằm ngoài control trust zone.
- Mọi remote command đi qua backend authentication, T-Box và secure gateway policy.
- ECU dùng secure boot và signed firmware.
- Diagnostics write/programming cần authorization.
- Key được giữ trong HSM/secure element.

## 9. Interface examples

| Interface | Data | Timing |
|---|---|---|
| HPC → ESC | longitudinal deceleration request | event/10 ms, deadline strict |
| HPC → EPS | steering angle/torque target | cyclic, strict freshness |
| BMS → VCU | charge/discharge power limit | 10–100 ms tùy design |
| VCU → Inverter | torque request | fast cyclic |
| Zone → Gateway | body state | event/cyclic |
| T-Box → Gateway | remote command | authenticated, non-real-time |
