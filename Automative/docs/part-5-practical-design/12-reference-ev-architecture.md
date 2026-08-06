# 12. Kiến trúc tham chiếu cho một xe điện hiện đại

> Đây là ví dụ có giải thích để ghép kiến thức Bài 01–11. Nó minh họa lập luận, không phải blueprint dùng nguyên xi cho mọi xe.

[← Tổng quan Phần 5](README.md) · [Phần 4](../part-4-lifecycle-safety/README.md) · [Bài 13 →](13-design-checklist.md)

## Bạn sẽ hiểu gì?

- Cách đọc topology EV theo từng vùng thay vì nhìn một lần toàn bộ sơ đồ.
- Vì sao HPC, Classic ECU, zone controller, cockpit và T-Box dùng platform khác nhau.
- Cách theo một feature từ sensor đến actuator, rồi kiểm failure/update/security.
- Những assumption còn thiếu trước khi biến reference architecture thành thiết kế dự án.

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

**Cách đọc sơ đồ theo bốn lượt:**

1. **External boundary:** cloud chỉ vào xe qua T-Box; T-Box đi tiếp qua secure gateway.
2. **High-bandwidth compute:** HPC và cockpit nối Ethernet; camera/radar cung cấp dữ liệu cho HPC.
3. **Real-time control:** VCU, ESC, EPS, BMS, inverter, OBC/DC-DC dùng ECU chuyên dụng và CAN FD trong mẫu này.
4. **Physical I/O:** front/rear zone controller gom đèn, gạt mưa, cửa, ghế và local sensor qua LIN/I/O.

Mũi tên hai chiều nghĩa hai bên có traffic, không khẳng định quyền điều khiển ngang nhau. Ví dụ HPC nhận trạng thái từ ESC nhưng chỉ gửi motion target trong contract cho phép; ESC vẫn giữ local authority/protection.

**Điều sơ đồ cố ý lược bỏ:** nguồn 12 V/HV chi tiết, switch/VLAN, redundant path, airbag, thermal network, service tool và mọi sensor/actuator. Reference diagram cần được mở rộng theo item/scope của dự án.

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

Bảng trên là quyết định kèm lý do mức đầu. Trước design freeze phải bổ sung constraint đo được: CPU/GPU load, memory, boot time, deadline/WCET, ASIL assumption, availability, thermal/power, cost và supplier/tool ecosystem.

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

**Cách đọc sơ đồ:** thời gian từ trên xuống. Sensor data có timestamp đi vào HPC; HPC chạy perception/planning rồi gửi motion request qua gateway. ESC/EPS và VCU thực thi control loop cục bộ, sau đó feedback trạng thái về HPC. Hai mũi tên feedback được vẽ trực tiếp về HPC để giản lược; topology thật vẫn có thể đi qua gateway/switch.

**Ranh giới quan trọng:** `motion request` là target cấp xe, không phải PWM/valve command. Receiver kiểm range, rate, freshness, mode, source và plausibility trước khi dùng.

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

**Cách đọc sơ đồ:** xe bắt đầu ở Sleep. Một số nguồn wake chỉ cần `PartialWake`, ví dụ remote request không nhất thiết bật toàn bộ drivetrain. `Ready` biểu diễn hệ thống đã chuẩn bị, `Drive` yêu cầu HV ready và gear condition. Khi tắt khóa, `Shutdown` phải chờ dữ liệu bền vững và network sleep trước khi về Sleep. Mỗi ECU có state cục bộ nhưng cần đồng bộ với vehicle state mà không tạo wake storm.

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

## 10. Ba kịch bản để stress-test kiến trúc

### Kịch bản A — Mất HPC khi đang chạy

- ESC/EPS/VCU phát hiện request timeout bằng local clock.
- Không giữ target cũ quá maximum age.
- Local ECU chuyển state/fallback theo safety concept.
- Cluster cảnh báo; DTC/event ghi nhận; gateway tránh flood do reconnect.
- Khả năng manual driving/degraded assistance phụ thuộc item definition, không thể kết luận chỉ từ topology.

### Kịch bản B — Update VCU/BMS/inverter

- Orchestrator kiểm vehicle parked, SOC/nguồn và compatibility set.
- Gateway khóa điều kiện drive-enable phù hợp.
- Mỗi target xác thực image và dùng bank/recovery strategy của mình.
- Update order và rollback phải giữ một tổ hợp software tương thích, không chỉ từng ECU healthy riêng lẻ.

### Kịch bản C — Remote command từ cloud

- Backend, T-Box và gateway đều có identity/authorization responsibility rõ.
- Command chứa freshness và vehicle-state condition.
- ECU nhận cuối cùng kiểm plausibility/local safety condition.
- Logging đủ điều tra nhưng tuân thủ privacy/data policy.

## 11. Các câu hỏi reference architecture chưa thể trả lời thay dự án

- AEB item boundary, safety goal/ASIL và minimal risk behavior cụ thể?
- Redundancy sensor/compute/network nào cần thiết?
- Deadline, bandwidth, CPU/memory và thermal budget đo được?
- Gateway là box riêng hay chức năng trong vehicle computer/zone?
- Ownership giữa OEM/Tier-1/vendor và update compatibility matrix?
- Variant theo model/market và production/service lifecycle?

Một reference architecture tốt làm các câu hỏi này dễ thấy; nó không giả vờ đã có mọi đáp án.

## 12. Kiểm tra nhanh

1. Vì sao topology được đọc theo external/compute/control/I/O thay vì ghi nhớ mọi box?
2. HPC gửi motion target khác ESC output command thế nào?
3. Update “từng ECU thành công” có đủ bảo đảm xe hoạt động không?
4. Mất HPC cần những detector, state và evidence nào?

## 13. Tóm tắt và nối sang bài cuối

- Kiến trúc EV là hybrid: high compute, real-time local ECU, zonal I/O và secure connectivity cùng tồn tại.
- Mỗi mũi tên phải phát triển thành interface contract; mỗi critical path phải có failure/update/security story.
- Reference architecture là điểm bắt đầu cho decision và question, không phải design freeze.

Bài 13 cung cấp checklist để biến các câu hỏi còn mở thành một architecture review có evidence.
