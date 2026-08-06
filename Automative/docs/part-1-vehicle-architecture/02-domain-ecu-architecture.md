# 02. Kiến trúc ECU theo domain chức năng

> Bài này “phóng to” bản đồ E/E của Bài 01 thành sáu nhóm chức năng. Mục tiêu là hiểu trách nhiệm và tương tác, không phải học thuộc danh sách ECU.

[← Bài 01](01-vehicle-ee-architecture.md) · [Tổng quan Phần 1](README.md) · [Bài 03 →](03-domain-zonal-centralized.md)

## Bạn sẽ hiểu gì?

- Domain là cách nhóm theo **chuyên môn chức năng**, không nhất thiết là một ECU vật lý.
- Mỗi domain có workload, timing, I/O, safety và network khác nhau.
- Một feature như AEB hoặc charging thường đi qua nhiều domain.
- Domain boundary cần interface contract; không phải bức tường cô lập.

Trong tài liệu này, “domain” đôi khi chỉ nhóm chức năng logic, đôi khi là domain controller vật lý. Khi đọc sơ đồ, hãy kiểm tra tiêu đề và nhãn để biết đang nói về logic hay deployment.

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

**Cách đọc sơ đồ:** pedal, BMS và thermal controller cung cấp input/limit cho VCU. VCU phối hợp torque toàn xe rồi gửi target đến inverter và yêu cầu regenerative braking đến ESC. Inverter điều khiển motor; BMS trực tiếp quản lý contactor điện áp cao như một đường bảo vệ năng lượng. Mũi tên `TMS → BMS/INV` biểu diễn yêu cầu/quản lý nhiệt, không có nghĩa TMS sở hữu toàn bộ quyết định safety của hai ECU đó.

**Điểm mấu chốt:** VCU là coordinator, nhưng các ECU chuyên dụng vẫn tự bảo vệ hardware và kiểm tra request nhận được. Không ECU nào nên mù quáng thực thi target vượt limit cục bộ.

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

**Cách đọc sơ đồ:** ba sensor động lực học đi vào ESC. ESC tính trạng thái xe và điều khiển actuator phanh. EPS/VCU trao đổi để phối hợp ổn định và torque. ADAS chỉ gửi mục tiêu chuyển động hoặc yêu cầu phanh; ESC vẫn kiểm tra range, rate, freshness và thực hiện control loop cục bộ.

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

**Cách đọc sơ đồ:** BCM là node cấp trên trên CAN FD và là LIN master cho các node rẻ hơn. Door/seat node nằm gần tải để giảm dây công suất và dây tín hiệu dài. Mũi tên từ node đến motor là output công suất qua driver, không phải frame LIN đi thẳng vào motor.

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

**Cách đọc sơ đồ:** luồng ADAS đi từ sensing đến perception/fusion, rồi planning, vehicle motion control và cuối cùng tới ba ECU actuator. Tách các bước giúp xác định data contract: sensor data khác object list, trajectory khác actuator target. ESC/EPS/VCU là biên giữa quyết định cấp xe và điều khiển vật lý cục bộ.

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

Ma trận này nên đọc theo hàng. Mỗi hàng là một contract liên domain: ai phát, ai nhận, semantic gì và thuộc tính nào quyết định kiến trúc. Trong dự án thật cần bổ sung interface ID, unit/range, cycle, deadline, timeout, safety integrity, security policy và owner.

## 8. Theo một feature qua nhiều domain

Với AEB trên EV:

1. **ADAS** phát hiện vật cản và tính yêu cầu giảm tốc.
2. **Chassis** chuyển yêu cầu thành lực phanh, kiểm soát wheel slip và stability.
3. **Powertrain/Energy** giảm torque kéo và có thể phối hợp regenerative braking.
4. **Cockpit** cảnh báo người lái và hiển thị trạng thái.
5. **Connectivity** có thể upload event sau đó, nhưng không nằm trong control loop thời gian thực.

Đây là lý do domain architecture cần interaction matrix. Chia domain tốt mà hợp đồng giữa domain mơ hồ vẫn tạo ra hệ thống khó tích hợp.

## 9. Kiểm tra nhanh

1. Domain chức năng có luôn tương ứng một domain controller không?
2. Tại sao body domain thường dùng nhiều LIN hơn ADAS?
3. Trong AEB, ADAS và chassis chia trách nhiệm ra sao?
4. T-Box nên gửi remote command trực tiếp lên control CAN không? Vì sao?

## 10. Tóm tắt và nối sang bài sau

- Domain nhóm theo loại chức năng và constraint tương đồng.
- Control loop gần actuator vẫn thuộc ECU chuyên dụng dù mục tiêu đến từ domain khác.
- Interface liên domain là phần cốt lõi: semantic, timing, integrity và fallback phải rõ.

Bài 03 sẽ đổi góc nhìn từ **xe có những domain nào** sang **các ECU vật lý được tổ chức theo domain, vị trí hay compute workload**: [Distributed, domain, zonal và centralized](03-domain-zonal-centralized.md).
