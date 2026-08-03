# 04. Mạng truyền thông trong xe

## 1. Bản đồ giao thức

| Công nghệ | Ứng dụng điển hình | Đặc điểm |
|---|---|---|
| LIN | Door, seat, mirror, sensor đơn giản | chi phí thấp, master–slave |
| CAN | Powertrain, chassis, body | message-based, arbitration |
| CAN FD | ECU mới, payload và throughput cao hơn CAN | data phase nhanh, tối đa 64-byte payload |
| FlexRay | Một số hệ thống chassis/x-by-wire đời trước | time-triggered, deterministic |
| Automotive Ethernet | Camera, ADAS, IVI, backbone, DoIP | băng thông cao, IP/service oriented |
| SENT/PSI5 | Sensor point-to-point | truyền dữ liệu sensor |
| LVDS/FPD-Link/GMSL | Camera/display raw stream | serializer/deserializer link |

## 2. CAN/CAN FD

```mermaid
flowchart LR
    E1[ECU 1] --- BUS[(CAN Bus)]
    E2[ECU 2] --- BUS
    E3[ECU 3] --- BUS
    E4[Gateway] --- BUS
```

### Điểm kiến trúc

- Node phát frame theo CAN ID, không phát trực tiếp tới một địa chỉ ECU.
- ID vừa định danh dữ liệu vừa tham gia arbitration.
- Cần thiết kế bus load, priority, cycle time, timeout và error handling.
- CAN FD phù hợp khi cần payload lớn hơn hoặc giảm bus load, nhưng toàn bộ node trên segment phải tương thích cấu hình.

## 3. LIN

```mermaid
sequenceDiagram
    participant M as LIN Master
    participant S1 as Slave 1
    participant S2 as Slave 2
    M->>S1: Header ID 0x12
    S1-->>M: Response
    M->>S2: Header ID 0x20
    S2-->>M: Response
```

LIN dùng schedule table do master điều phối. Nó phù hợp với node rẻ, tốc độ thấp và hành vi xác định.

## 4. Automotive Ethernet

```mermaid
flowchart LR
    CAM[Camera] --> SW[Automotive Ethernet Switch]
    RAD[Radar] --> SW
    HPC[HPC] --> SW
    CGW[Gateway] --> SW
    ZC[Zone Controller] --> SW
```

Các thành phần kiến trúc thường gặp:

- 100BASE-T1, 1000BASE-T1 và các tốc độ cao hơn cho point-to-point.
- Ethernet switch với VLAN, QoS, ACL và time synchronization.
- SOME/IP cho service-oriented communication.
- DoIP cho diagnostics over IP.
- TSN/gPTP khi cần deterministic traffic và đồng bộ thời gian.

## 5. Gateway architecture

```mermaid
flowchart TB
    CANP[Powertrain CAN] --> ROUTER[Routing / Signal Gateway]
    CANC[Chassis CAN] --> ROUTER
    CANB[Body CAN] --> ROUTER
    ETH[Ethernet] --> ROUTER
    ROUTER --> FW[Firewall / Policy]
    FW --> DIAG[Diagnostic Routing]
    FW --> IDS[IDS / Logging]
```

Gateway cần thực hiện nhiều hơn routing:

- Signal/PDU/service routing.
- CAN-to-Ethernet conversion.
- Diagnostic routing và session control.
- Firewall, whitelisting, rate limiting.
- Secure onboard communication policy.
- Wake-up propagation và network management.
- Logging và intrusion detection.

## 6. Thiết kế communication matrix

Mỗi signal/service nên có tối thiểu:

- Source và destination.
- Data type, scaling, unit, invalid value.
- Cycle/event trigger.
- Deadline và timeout.
- Freshness/alive counter.
- CRC/E2E profile nếu cần.
- Security property: authentication/confidentiality/authorization.
- Network route và variant applicability.

## 7. Time synchronization

Hệ thống đa sensor cần timestamp cùng miền thời gian. Kiến trúc phải xác định:

- Global time master và backup master.
- Đồng bộ Ethernet gPTP hoặc time sync trên CAN.
- Chất lượng clock và uncertainty.
- Hành vi khi mất sync.
- Cách application đánh dấu timestamp và sequence.

## 8. Phân vùng mạng

Không nên đặt tất cả ECU trên một mạng phẳng. Có thể tách:

- Safety-critical control network.
- Body/comfort network.
- Infotainment network.
- Diagnostics/update network.
- External connectivity zone.

Mọi đường đi từ external interface tới safety network phải qua security gateway.
