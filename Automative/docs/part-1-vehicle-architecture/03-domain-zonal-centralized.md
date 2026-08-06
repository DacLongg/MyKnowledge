# 03. Tiến hóa từ distributed đến zonal và centralized

> Bài này so sánh bốn kiểu tổ chức vật lý. Chúng là các mẫu kiến trúc và có thể cùng tồn tại trên một chiếc xe.

[← Bài 02](02-domain-ecu-architecture.md) · [Tổng quan Phần 1](README.md) · [Sang Phần 2 →](../part-2-ecu-foundations/README.md)

## Bạn sẽ hiểu gì?

- Distributed, domain, zonal và centralized khác nhau ở tiêu chí gom compute/I/O.
- Sự tiến hóa được thúc đẩy bởi wiring, compute, software, update và cost; không chỉ bởi “ECU ít hơn”.
- Zonal không đồng nghĩa centralized; một kiến trúc thường kết hợp HPC, zone controller và ECU chuyên dụng.
- Phân bổ function phải dựa trên constraint và failure behavior.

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

**Cách đọc sơ đồ:** mỗi bus CAN phục vụ một nhóm ECU chức năng và gateway nối ba segment. Các đường `---` biểu diễn cùng chia sẻ bus, không phải kết nối point-to-point riêng. Function và hardware phân tán: brake control nằm ở Brake ECU, door control ở Door ECU. Gateway route dữ liệu giữa segment khi policy cho phép.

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

**Cách đọc sơ đồ:** các controller được gom theo domain chuyên môn và nối về gateway. Sơ đồ lược bỏ sensor/actuator; trên xe thật chúng vẫn phải kéo dây đến controller domain hoặc đi qua ECU cục bộ. Vì vậy domain architecture giảm compute box nhưng chưa chắc tối ưu chiều dài harness.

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

**Cách đọc sơ đồ:** HPC ở giữa kết nối Ethernet point-to-point/switch tới bốn zone theo vị trí vật lý. Mỗi zone thu gom sensor/actuator gần nó, bất kể chúng thuộc body, chassis hay energy domain. Mũi tên xuống local I/O không khẳng định mọi control loop chạy trên HPC; zone hoặc ECU actuator vẫn có thể xử lý cục bộ.

**So với domain:** một đèn trước và một sensor chassis ở cùng góc xe có thể nối chung front-zone controller dù thuộc hai domain chức năng khác nhau. Mục tiêu chính là giảm và đơn giản hóa dây.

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

**Cách đọc sơ đồ:** biên `HPC` chứa hypervisor/OS và nhiều partition/VM. Central compute tái sử dụng CPU cho vehicle control, ADAS và infotainment, còn safety/health monitor giám sát trạng thái. Đường TSN Ethernet nối tới zone. Isolation giữa VM phải được thiết kế và chứng minh; việc vẽ các box riêng không tự tạo ra freedom from interference.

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

## 8. Ví dụ quyết định: đặt AEB ở đâu?

| Thành phần AEB | Vị trí hợp lý | Lập luận chính |
|---|---|---|
| Camera/radar preprocessing | smart sensor hoặc HPC | bandwidth lớn, accelerator chuyên dụng |
| Perception/planning | ADAS domain controller/HPC | compute cao, fusion nhiều sensor |
| Motion request gateway | secure gateway/communication path | route, policy, network translation khi cần |
| Wheel brake control | ESC chuyên dụng | vòng lặp nhanh, I/O trực tiếp, local fallback |
| Warning | cockpit/cluster | HMI và quy định hiển thị |

Không có cột nào được chọn chỉ vì tên kiến trúc. Mỗi lựa chọn gắn với compute, latency, wiring, safety và failure containment.

## 9. Kiểm tra nhanh

1. Domain và zone khác nhau ở tiêu chí phân nhóm nào?
2. Tại sao domain architecture có thể vẫn cần nhiều dây dài?
3. Centralized có xóa nhu cầu ESC/EPS/BMS chuyên dụng không?
4. Vẽ nhiều VM trên HPC đã đủ chứng minh isolation chưa?

## 10. Tóm tắt Phần 1

- Distributed ưu tiên box chức năng độc lập; domain gom theo chuyên môn; zonal gom theo vị trí; centralized gom compute workload.
- Kiến trúc thực tế là hybrid vì constraint của ADAS, body, phanh, lái và energy khác nhau.
- “Đặt function ở đâu?” phải trả lời bằng timing, bandwidth, power, safety, security, thermal, cost và failure behavior.

Bạn đã có bản đồ cấp xe. [Phần 2](../part-2-ecu-foundations/README.md) sẽ giải thích mạng nối các ECU và cấu trúc bên trong từng ECU.
