# 03. Tiến hóa từ distributed đến zonal và centralized

## 1. Kiến trúc ECU phân tán

```mermaid
flowchart LR
    E1[Engine ECU] --- CAN1[Powertrain CAN]
    T1[TCU] --- CAN1
    B1[Brake ECU] --- CAN2[Chassis CAN]
    S1[Steering ECU] --- CAN2
    BCM[BCM] --- CAN3[Body CAN]
    D1[Door ECU] --- CAN3
    CGW[Gateway] --- CAN1
    CGW --- CAN2
    CGW --- CAN3
```

Ưu điểm: chức năng độc lập, phát triển theo nhà cung cấp, fault containment rõ. Nhược điểm: nhiều ECU, nhiều dây, tích hợp phức tạp và khó cập nhật đồng bộ.

## 2. Kiến trúc domain

```mermaid
flowchart TB
    CGW[Central Gateway]
    PDC[Powertrain Domain Controller]
    CDC[Chassis Domain Controller]
    BDC[Body Domain Controller]
    ADC[ADAS Domain Controller]
    IDC[Infotainment Domain Controller]
    CGW --- PDC
    CGW --- CDC
    CGW --- BDC
    CGW --- ADC
    CGW --- IDC
```

Domain controller gom chức năng theo chuyên môn. Nó giảm số ECU nhưng vẫn có nhiều đường dây từ sensor/actuator tới domain tương ứng.

## 3. Kiến trúc zonal

Zone controller được đặt theo vị trí vật lý trên xe, không theo nhóm chức năng.

```mermaid
flowchart TB
    HPC[Central Vehicle Computer]
    ZFL[Front Left Zone]
    ZFR[Front Right Zone]
    ZRL[Rear Left Zone]
    ZRR[Rear Right Zone]
    HPC <-->|Ethernet Backbone| ZFL
    HPC <-->|Ethernet Backbone| ZFR
    HPC <-->|Ethernet Backbone| ZRL
    HPC <-->|Ethernet Backbone| ZRR
    ZFL --> FLIO[Local sensors/actuators]
    ZFR --> FRIO[Local sensors/actuators]
    ZRL --> RLIO[Local sensors/actuators]
    ZRR --> RRIO[Local sensors/actuators]
```

Zone controller thường đảm nhận:

- Power distribution và electronic fuse.
- Local I/O aggregation.
- CAN/LIN sub-network termination.
- Ethernet switching/gateway.
- Wake/sleep coordination.
- Một số vòng điều khiển cục bộ.

## 4. Centralized computing

Một hoặc vài HPC chạy nhiều chức năng dưới hypervisor/container/process isolation.

```mermaid
flowchart TB
    subgraph HPC[Central Computer]
      HV[Hypervisor / OS]
      VM1[Safety VM<br/>Vehicle Control]
      VM2[ADAS VM]
      VM3[Infotainment VM]
      SM[Safety & Health Monitor]
      HV --> VM1
      HV --> VM2
      HV --> VM3
      HV --> SM
    end
    HPC <-->|TSN Ethernet| ZONE[Zone Controllers]
    ZONE --> IO[Sensors and Actuators]
```

Centralized không có nghĩa mọi vòng điều khiển đều chạy trên HPC. Các control loop cần độ trễ rất thấp hoặc fail-operational thường vẫn nằm ở actuator ECU hoặc zone controller.

## 5. So sánh

| Tiêu chí | Distributed | Domain | Zonal | Centralized |
|---|---|---|---|---|
| Phân nhóm | Theo chức năng nhỏ | Theo domain | Theo vị trí | Theo compute workload |
| Dây điện | Cao | Trung bình | Thấp hơn | Thấp khi kết hợp zonal |
| Tái sử dụng compute | Thấp | Trung bình | Trung bình | Cao |
| Độ phức tạp phần mềm | Phân tán | Tăng | Cao | Rất cao |
| OTA | Khó đồng bộ | Tốt hơn | Tốt | Tốt nhưng cần orchestration |
| Fault containment | Vật lý rõ | Theo domain | Theo zone | Phụ thuộc partitioning |
| Yêu cầu Ethernet | Thấp | Trung bình | Cao | Rất cao |

## 6. Kiến trúc lai thực tế

Xe hiện đại thường là kiến trúc lai:

- HPC cho ADAS/cockpit/vehicle services.
- Zone controller cho I/O và nguồn.
- ECU chuyên dụng cho phanh, lái, airbag, BMS và inverter.
- Central gateway hoặc Ethernet switch có firewall.

## 7. Tiêu chí phân bổ chức năng

Sử dụng ma trận sau trước khi đưa một function lên HPC:

| Câu hỏi | Ảnh hưởng quyết định |
|---|---|
| Chu kỳ điều khiển và jitter cho phép? | Giữ cục bộ nếu vòng lặp nhanh |
| ASIL và yêu cầu independence? | Cần partition/safety island hoặc ECU riêng |
| Băng thông dữ liệu? | Camera/radar ưu tiên Ethernet/HPC |
| Fail-operational hay fail-silent? | Có thể cần compute/network dự phòng |
| Power mode? | Function wake-up độc lập có thể cần local ECU |
| Thermal/compute load? | Phân bổ theo SoC và cooling budget |
| Supplier ownership? | Ảnh hưởng interface và integration model |
