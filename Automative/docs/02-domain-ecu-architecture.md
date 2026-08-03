# 02. Kiến trúc ECU theo domain chức năng

## 1. Powertrain / Energy Domain

### ECU điển hình

- Engine Control Module (ECM) hoặc Engine Management System (EMS).
- Transmission Control Unit (TCU).
- Vehicle Control Unit (VCU).
- Battery Management System (BMS).
- Inverter/Motor Control Unit.
- On-Board Charger (OBC).
- DC/DC Converter Controller.
- Thermal Management Controller.

### Luồng điều khiển xe điện

```mermaid
flowchart LR
    AP[Accelerator Pedal] --> VCU
    BP[Brake Pedal] --> VCU
    BMS -->|Power limits, SOC, faults| VCU
    VCU -->|Torque request| INV[Inverter / MCU]
    VCU -->|Regen request| ESC[Brake ECU]
    INV --> MOTOR[Traction Motor]
    BMS --> CONTACTOR[HV Contactors]
    TMS[Thermal Controller] --> BMS
    TMS --> INV
```

### Đặc trưng kiến trúc

- Chu kỳ điều khiển ngắn, timing xác định.
- Liên quan trực tiếp tới torque, năng lượng và bảo vệ phần cứng.
- Cần xử lý sensor plausibility, limp-home và fault containment.
- Thường dùng CAN/CAN FD; Ethernet có thể dùng giữa VCU/HPC và domain controller.

## 2. Chassis Domain

### ECU điển hình

- ABS/ESC.
- Electric Power Steering (EPS).
- Brake-by-Wire.
- Steer-by-Wire.
- Electronic Parking Brake (EPB).
- Suspension Controller.
- Tire Pressure Monitoring System (TPMS).

```mermaid
flowchart TB
    WSS[Wheel Speed Sensors] --> ESC
    SAS[Steering Angle Sensor] --> ESC
    YAW[Yaw Rate / Acceleration] --> ESC
    ESC --> HYD[Hydraulic / E-Brake Actuator]
    ESC --> EPS
    ESC --> VCU
    ADAS -->|Trajectory / brake request| ESC
```

Điều khiển chassis thường giữ vòng kín cục bộ trong ECU chuyên dụng, ngay cả khi mục tiêu chuyển động đến từ ADAS hoặc vehicle computer.

## 3. Body and Comfort Domain

### ECU điển hình

- Body Control Module (BCM).
- Door, seat, mirror, roof và lighting controllers.
- HVAC controller.
- Keyless entry/immobilizer.
- Wiper/rain sensor nodes.

```mermaid
flowchart LR
    BCM -->|LIN| D1[Door Node]
    BCM -->|LIN| S1[Seat Node]
    BCM -->|LIN| R1[Rain/Light Sensor]
    BCM -->|CAN FD| CGW[Gateway]
    D1 --> WM[Window Motor]
    S1 --> SM[Seat Motors]
```

Đặc trưng:

- Nhiều I/O và motor nhỏ.
- Ưu tiên chi phí, dòng standby thấp và wake-up ổn định.
- LIN phù hợp cho node cục bộ; CAN/CAN FD nối BCM hoặc zone controller với backbone.

## 4. ADAS / Automated Driving Domain

### Thành phần

- Camera, radar, LiDAR, ultrasonic.
- GNSS/IMU và high-definition map client.
- ADAS domain controller/HPC.
- Driver Monitoring System.
- Parking/surround-view controller.

```mermaid
flowchart LR
    CAM[Camera] -->|Ethernet| FUSION[Perception & Fusion]
    RAD[Radar] -->|Ethernet/CAN FD| FUSION
    LID[LiDAR] -->|Ethernet| FUSION
    IMU[GNSS/IMU] --> FUSION
    FUSION --> PLAN[Planning]
    PLAN --> CTRL[Vehicle Motion Control]
    CTRL --> ESC
    CTRL --> EPS
    CTRL --> VCU
```

Kiến trúc cần tách rõ perception, localization, planning, motion control và actuator control; đồng thời xác định safety island, health monitoring và degraded behavior.

## 5. Infotainment / Cockpit Domain

### Thành phần

- Head unit/IVI.
- Digital instrument cluster.
- Head-up display.
- Audio amplifier.
- Rear-seat entertainment.
- Connectivity với smartphone.

Nền tảng thường dùng SoC, GPU, nhiều display interface, Linux/Android Automotive/QNX và hypervisor. Mạng chính là Ethernet, USB, Bluetooth, Wi-Fi; CAN được dùng cho vehicle signals qua gateway.

## 6. Telematics / Connectivity Domain

T-Box thường gồm modem 4G/5G, GNSS, eSIM, Wi-Fi/Bluetooth, secure element/HSM và MCU/SoC. Chức năng chính:

- eCall và remote assistance.
- Remote vehicle control.
- Data upload và fleet telemetry.
- OTA download.
- Remote diagnostics.
- V2X trên nền tảng hỗ trợ.

T-Box không nên có quyền tự do truy cập toàn bộ bus nội bộ; traffic cần đi qua gateway policy/firewall.

## 7. Domain interaction matrix

| Nguồn | Đích | Dữ liệu điển hình | Yêu cầu nổi bật |
|---|---|---|---|
| ADAS | Chassis | Brake/steering target | latency, integrity, timeout |
| Chassis | ADAS | Vehicle dynamics | timestamp, synchronization |
| BMS | VCU | SOC, power limits, faults | safety, freshness |
| BCM | IVI | Door/light/HVAC state | low latency vừa phải |
| T-Box | Gateway | Remote command/update | authentication, authorization |
| Gateway | All ECUs | Diagnostics/routing | isolation, rate limiting |
