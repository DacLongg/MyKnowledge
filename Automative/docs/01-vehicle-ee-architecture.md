# 01. Kiến trúc điện/điện tử toàn xe

## 1. Phạm vi kiến trúc E/E

Kiến trúc E/E mô tả cách các thành phần điện và điện tử trên xe được tổ chức:

- Chức năng xe và yêu cầu hệ thống.
- ECU, cảm biến và cơ cấu chấp hành.
- Mạng truyền thông và gateway.
- Phân phối nguồn, wake-up và sleep.
- Phần mềm, diagnostics, update, safety và security.

Một chức năng xe thường không nằm trong một ECU duy nhất. Ví dụ Adaptive Cruise Control có thể cần camera/radar, ADAS computer, ESC, EPS, powertrain controller, cluster và central gateway.

## 2. Góc nhìn phân tầng

```mermaid
flowchart TB
    VF[Vehicle Functions<br/>ACC, AEB, HVAC, lighting, charging] --> LA[Logical Architecture<br/>components, signals, services]
    LA --> SA[System Architecture<br/>allocation to ECUs/zones]
    SA --> NA[Network Architecture<br/>CAN, LIN, Ethernet, gateway]
    SA --> PA[Power Architecture<br/>battery, PMIC, wake/sleep]
    SA --> SWA[Software Architecture<br/>AUTOSAR, OS, middleware, apps]
    SA --> HWA[Hardware Architecture<br/>MCU/SoC, memory, IO, transceiver]
```

## 3. Các lớp thiết bị trong xe

| Lớp | Vai trò | Ví dụ |
|---|---|---|
| Sensor | Thu nhận trạng thái vật lý | wheel speed, temperature, current, camera |
| Smart sensor | Cảm biến có xử lý và truyền thông | radar ECU, camera ECU, TPMS |
| Actuator | Tác động lên hệ thống vật lý | motor, valve, relay, injector |
| Local ECU | Điều khiển chức năng nhỏ/thời gian thực | door ECU, seat ECU, pump ECU |
| Domain/Zone controller | Gom và điều phối nhiều node | body domain, front zone controller |
| Central computer | Chạy chức năng hiệu năng cao hoặc đa miền | ADAS computer, vehicle computer |
| Gateway | Định tuyến, lọc và bảo vệ mạng | central gateway |
| Connectivity ECU | Kết nối xe với bên ngoài | T-Box, V2X ECU |

## 4. Kiến trúc tổng thể điển hình

```mermaid
flowchart LR
    subgraph External[Hệ thống bên ngoài]
      Mobile[Mobile App]
      Cloud[OEM Cloud]
      Tester[Diagnostic Tester]
      Charger[EV Charger]
    end

    subgraph Vehicle[Trong xe]
      TBOX[T-Box]
      CGW[Central Gateway]
      HPC[High-Performance Computer]
      ZF[Front Zone]
      ZR[Rear Zone]
      PWR[Powertrain Controller]
      CHA[Chassis Controller]
      IVI[IVI / Cluster]
    end

    Mobile <-->|Internet| Cloud
    Cloud <-->|4G/5G| TBOX
    Tester <-->|DoIP / CAN| CGW
    Charger <-->|PLC / CAN| PWR
    TBOX <-->|Ethernet| CGW
    CGW <-->|Ethernet| HPC
    CGW <-->|CAN FD| PWR
    CGW <-->|CAN FD| CHA
    CGW <-->|Ethernet| IVI
    HPC <-->|Ethernet| ZF
    HPC <-->|Ethernet| ZR
```

## 5. Phân rã một chức năng xuyên ECU

Ví dụ phanh khẩn cấp tự động AEB:

```mermaid
sequenceDiagram
    participant Camera
    participant Radar
    participant ADAS as ADAS Computer
    participant Gateway
    participant ESC as Brake/ESC ECU
    participant VCU
    participant Cluster

    Camera->>ADAS: Lane/object data
    Radar->>ADAS: Range and relative speed
    ADAS->>ADAS: Sensor fusion + risk assessment
    ADAS->>Gateway: Brake request + quality/status
    Gateway->>ESC: Validated brake request
    ESC->>ESC: Closed-loop wheel brake control
    ESC->>VCU: Torque reduction request
    ESC->>Cluster: Warning/status
```

Kiến trúc phải xác định rõ:

- ECU nào sở hữu quyết định chức năng.
- ECU nào điều khiển vòng kín.
- Dữ liệu nào là safety-critical.
- Timeout, alive counter, sequence counter và degraded mode.
- Hành vi khi mất mạng hoặc một ECU reset.

## 6. Các nguyên tắc thiết kế cấp xe

1. **Phân tách điều khiển chiến lược và điều khiển vòng kín**: HPC có thể quyết định mục tiêu, ECU thời gian thực thực hiện vòng điều khiển nhanh.
2. **Không phụ thuộc một đường truyền duy nhất cho chức năng nguy hiểm** nếu hazard analysis yêu cầu dự phòng.
3. **Gateway là security boundary**, không chỉ là router.
4. **Power state là một phần của kiến trúc**, không phải phần việc bổ sung sau cùng.
5. **Diagnostics và update phải được thiết kế từ đầu**.
6. **Phân bổ chức năng theo timing, safety, security, bandwidth và thermal**, không chỉ theo nhóm chức năng.

## 7. Đầu ra cần có của thiết kế E/E

- Vehicle function list và feature decomposition.
- Logical component diagram.
- ECU allocation matrix.
- Network matrix và signal/service catalog.
- Power mode và wake-up matrix.
- Safety concept và security concept.
- Diagnostic concept và update concept.
- Hardware/software interface specification.
- Variant và configuration strategy.
