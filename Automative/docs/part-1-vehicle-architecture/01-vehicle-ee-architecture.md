# 01. Kiến trúc điện/điện tử toàn xe

> Bài đầu tiên dựng “bản đồ” của toàn bộ khóa học: từ chức năng người dùng nhìn thấy đến ECU, mạng, phần cứng và phần mềm thực thi.

[← Tổng quan Phần 1](README.md) · [Thuật ngữ](../appendices/14-glossary.md) · [Bài 02 →](02-domain-ecu-architecture.md)

## Bạn sẽ hiểu gì?

Sau bài này, bạn có thể:

- phân biệt chức năng xe, kiến trúc logic và kiến trúc triển khai vật lý;
- nhận diện sensor, actuator, local ECU, controller, HPC và gateway;
- theo một feature xuyên qua nhiều ECU thay vì mặc định “một feature = một ECU”;
- liệt kê các câu hỏi kiến trúc còn thiếu trong một block diagram cấp xe.

**Từ khóa cần nhớ:** E/E là Electrical/Electronic. “Kiến trúc E/E” không chỉ là sơ đồ dây điện; nó bao gồm phân bổ chức năng, compute, communication, power và các cơ chế vận hành trong vòng đời.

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

**Cách đọc sơ đồ:** đọc từ trên xuống. `Vehicle Functions` trả lời *xe phải làm gì*. `Logical Architecture` chia chức năng thành các khối xử lý nhưng chưa chọn ECU. `System Architecture` mới phân bổ các khối đó lên ECU/zone. Từ quyết định phân bổ, bốn nhánh network, power, software và hardware phải được thiết kế đồng thời. Các mũi tên không hàm ý một quy trình chỉ đi một chiều: giới hạn hardware/network có thể buộc ta quay lại đổi cách phân bổ.

**Ví dụ AEB:** “tránh va chạm” là vehicle function; perception/risk assessment/brake control là logical components; HPC và ESC là system allocation; Ethernet/CAN là network; MCU/SoC và software platform là implementation.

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

Một thiết bị có thể thuộc nhiều mô tả tùy mức abstraction. Camera thông thường có thể chỉ là sensor; camera có SoC xử lý hình ảnh và xuất object list là smart sensor, đồng thời có thể được quản lý như một ECU trên mạng.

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

**Cách đọc sơ đồ:** sơ đồ có hai biên lớn: `External` ở ngoài xe và `Vehicle` ở trong xe. Bắt đầu từ một nguồn bên ngoài rồi theo từng đường vào trong: cloud chỉ kết nối tới T-Box, tester vào gateway, charger vào powertrain. Gateway là điểm trung chuyển giữa nhiều mạng; HPC xử lý workload lớn; zone controller gom I/O theo vị trí. Nhãn trên đường cho biết công nghệ truyền thông, không phải tên dữ liệu.

**Điều sơ đồ chưa nói:** ECU cụ thể nào sở hữu từng signal, cycle/deadline bao nhiêu, ai được phép route, và khi một đường mất thì feature phản ứng ra sao. Một topology diagram chỉ trả lời “ai nối với ai”, không thay thế interface specification.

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

**Cách đọc sơ đồ:** thời gian đi từ trên xuống. Camera và radar cung cấp hai quan sát độc lập cho ADAS computer. ADAS hợp nhất dữ liệu và phát *yêu cầu phanh*, không phát trực tiếp tín hiệu điều khiển van. Gateway chuyển yêu cầu sang mạng của ESC. ESC giữ vòng điều khiển bánh xe, đồng thời yêu cầu VCU giảm torque và báo trạng thái cho cluster. Mũi tên chỉ luồng chính; phản hồi tốc độ bánh xe và acknowledge có thể được lược bỏ để sơ đồ dễ đọc.

Kiến trúc phải xác định rõ:

- ECU nào sở hữu quyết định chức năng.
- ECU nào điều khiển vòng kín.
- Dữ liệu nào là safety-critical.
- Timeout, alive counter, sequence counter và degraded mode.
- Hành vi khi mất mạng hoặc một ECU reset.

Một interface AEB vì thế không thể chỉ ghi “brake request”. Tối thiểu cần semantic (giảm tốc hay torque), đơn vị/range, source/receiver, cycle hoặc event, deadline, freshness, giá trị invalid, E2E protection và hành vi timeout.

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

## 8. Kiểm tra nhanh

1. “AEB” nằm ở lớp function, logical component hay ECU?
2. Gateway khác HPC ở trách nhiệm chính nào?
3. Vì sao topology diagram chưa đủ để triển khai một interface?
4. Trong luồng AEB, ECU nào ra quyết định chiến lược và ECU nào giữ vòng kín?

## 9. Tóm tắt và nối sang bài sau

- Kiến trúc E/E nối yêu cầu cấp xe với logical components, ECU, network, power, hardware và software.
- Một feature thường xuyên nhiều ECU; vì vậy ownership, timing, interface và fallback phải rõ.
- Mỗi loại sơ đồ chỉ trả lời một nhóm câu hỏi. Không trộn topology, data flow và deployment nếu không chú thích.

Bài tiếp theo nhóm các ECU/function theo **domain** để bạn nhận diện những khu vực chính trên một chiếc xe: [02. Kiến trúc ECU theo domain](02-domain-ecu-architecture.md).
