# 04. Mạng truyền thông trong xe

> Phần 1 cho biết ECU nào cần phối hợp. Bài này giải thích dữ liệu thực sự đi giữa chúng bằng cách nào và một network contract cần chứa gì.

[← Tổng quan Phần 2](README.md) · [Phần 1](../part-1-vehicle-architecture/README.md) · [Bài 05 →](05-ecu-hardware-architecture.md)

## Bạn sẽ hiểu gì?

- Vì sao xe cần nhiều công nghệ truyền thông thay vì một bus duy nhất.
- Khác biệt nền tảng giữa LIN, CAN/CAN FD và switched Ethernet.
- Gateway, switch, controller và transceiver không phải cùng một thứ.
- Cách đi từ “cần gửi brake request” tới communication matrix có timing và protection.

**Mô hình đơn giản:** application tạo dữ liệu; communication stack đóng gói; controller/transceiver truyền bit; network đưa dữ liệu tới node khác; phía nhận làm chuỗi ngược lại.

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

Không chọn giao thức chỉ bằng bandwidth tối đa. Cần xét topology, số node, độ dài dây, latency/jitter, deterministic behavior, EMC, wake/sleep, cost, diagnostic support, safety/security và ecosystem của dự án.

## 2. CAN/CAN FD

```mermaid
flowchart LR
    E1[ECU 1] --- BUS[(CAN Bus)]
    E2[ECU 2] --- BUS
    E3[ECU 3] --- BUS
    E4[Gateway] --- BUS
```

**Cách đọc sơ đồ:** bốn node cùng nối vào một medium vật lý. Khi ECU 1 phát frame, mọi node trên segment đều quan sát CAN ID và chỉ xử lý dữ liệu mình quan tâm. `Gateway` là một CAN node trên segment nhưng còn có interface sang mạng khác. Đường nối chung không có nghĩa mọi ECU được phép phát mọi ID.

### Điểm kiến trúc

- Node phát frame theo CAN ID, không phát trực tiếp tới một địa chỉ ECU.
- ID vừa định danh dữ liệu vừa tham gia arbitration.
- Cần thiết kế bus load, priority, cycle time, timeout và error handling.
- CAN FD phù hợp khi cần payload lớn hơn hoặc giảm bus load, nhưng toàn bộ node trên segment phải tương thích cấu hình.

**Ví dụ:** ESC có thể phát vehicle speed với CAN ID đã phân bổ. ADAS và cluster cùng nhận một frame. ID mô tả message/priority trong thiết kế mạng; nó không phải địa chỉ riêng của ADAS hay cluster.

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

**Cách đọc sơ đồ:** thời gian từ trên xuống. Master phát header theo schedule. Với ID `0x12`, Slave 1 là publisher nên trả response; sau đó tới slot của Slave 2. Slave không tự tranh quyền phát như CAN. Chính schedule table tạo hành vi dự đoán được nhưng tốc độ thấp.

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

**Cách đọc sơ đồ:** mỗi thiết bị có link point-to-point tới switch, khác với nhiều node dùng chung CAN bus. Switch đọc địa chỉ/VLAN và forward frame tới port phù hợp. Camera/radar có thể gửi stream lớn tới HPC trong khi gateway và zone controller dùng cùng hạ tầng vật lý nhưng được phân vùng bằng VLAN/QoS/ACL.

**Lưu ý:** Ethernet switch forward frame trong cùng mạng; gateway có thể route giữa network/protocol và áp policy ở ranh giới. Một thiết bị vật lý có thể chứa cả chức năng switch và gateway nhưng hai trách nhiệm vẫn khác nhau.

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

**Cách đọc sơ đồ:** các mạng CAN/Ethernet đi vào khối routing. Route hợp lệ tiếp tục qua policy/firewall trước khi tới diagnostic routing hoặc hệ thống đích; IDS/logging quan sát sự kiện. Sơ đồ là pipeline trách nhiệm, không nhất thiết mỗi box là một chip/process riêng. Thứ tự implementation cụ thể có thể khác nhưng quyết định route và authorization phải truy vết được.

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

## 9. Từ yêu cầu AEB đến network contract

Giả sử HPC gửi yêu cầu giảm tốc tới ESC mỗi 10 ms. Thiết kế chưa thể dừng ở câu đó. Cần xác định:

| Thuộc tính | Câu hỏi phải trả lời |
|---|---|
| Semantic | Giá trị là acceleration, deceleration hay brake torque? dấu và đơn vị gì? |
| Producer/consumer | HPC instance nào phát, ESC nào nhận, gateway có transform không? |
| Timing | period, deadline, jitter, maximum age và timeout? |
| Validity | range, invalid value, quality/status, startup behavior? |
| Integrity | counter, data ID, CRC/E2E profile và reaction khi sai? |
| Security | source authentication/authorization và replay/rate policy? |
| Failure | mất message, bus-off, mất time sync hoặc gateway reset thì sao? |

Network technology chỉ là một dòng trong contract này.

## 10. Kiểm tra nhanh

1. CAN ID có phải địa chỉ ECU không?
2. LIN master và slave phân quyền phát khác CAN thế nào?
3. Ethernet switch khác gateway ở trách nhiệm nào?
4. CRC/E2E và authentication giải quyết cùng một loại lỗi không?

## 11. Tóm tắt và nối sang bài sau

- LIN tối ưu node đơn giản/chi phí; CAN/CAN FD phù hợp control message; Ethernet phù hợp backbone, service và dữ liệu lớn.
- Topology chỉ cho biết kết nối. Communication matrix mới định nghĩa semantic, timing, validity, route và protection.
- Gateway vừa nối mạng vừa là trust boundary; không nên coi là router “trong suốt”.

Bài tiếp theo mở một ECU để thấy controller/transceiver vừa nhắc tới nằm ở đâu: [05. Kiến trúc phần cứng ECU](05-ecu-hardware-architecture.md).
