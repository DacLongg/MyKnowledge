# 07. Kiến trúc AUTOSAR Classic Platform

> Bài này ánh xạ các nhu cầu đã học ở Phần 2 — application, communication, OS, diagnostics, memory và driver — vào các layer/module AUTOSAR Classic.

[← Tổng quan Phần 3](README.md) · [Phần 2](../part-2-ecu-foundations/README.md) · [Bài 08 →](08-autosar-icc1-icc2-icc3.md)

## Bạn sẽ hiểu gì?

- Application Software Component (SW-C), RTE và BSW chia trách nhiệm thế nào.
- RTE giúp application ít phụ thuộc ECU/network cụ thể ra sao.
- Một signal CAN đi qua communication stack theo thứ tự nào.
- Diagnostics, memory, OS, state management và CDD nằm ở đâu.

Không cần học thuộc mọi module ở lần đọc đầu. Hãy nhớ **trách nhiệm** và **luồng qua layer** trước, rồi mới nhớ tên.

## 1. Phạm vi sử dụng

AUTOSAR Classic phù hợp với ECU MCU có ràng buộc hard real-time, bộ nhớ giới hạn và thường cần safety cao: powertrain, chassis, body, airbag, BMS, inverter và actuator controller.

## 2. Kiến trúc lớp cao nhất

```mermaid
flowchart TB
    ASW[Application Software Components]
    RTE[Runtime Environment - RTE]
    BSW[Basic Software - BSW]
    MCU[Microcontroller]
    ASW --> RTE --> BSW --> MCU
```

**Cách đọc sơ đồ:** application ở trên cùng chứa logic chức năng. Application gọi/trao đổi qua RTE thay vì phụ thuộc trực tiếp network/driver. BSW cung cấp OS, communication, memory, diagnostics và hardware abstraction. MCU ở dưới cùng là nơi code chạy. Mũi tên là dependency/interface, không có nghĩa mọi runtime call luôn đi tuần tự qua đúng một box BSW.

**Liên hệ Bài 06:** đây là một cách chuẩn hóa runtime stack của MCU ECU; bootloader vẫn là một lifecycle stage riêng và không nên suy ra là nằm dưới BSW chỉ từ hình này.

Ba lớp chính là Application, RTE và BSW. RTE là giao diện đầy đủ mà application sử dụng để giao tiếp với SW-C khác hoặc truy cập dịch vụ nền tảng.

## 3. BSW chi tiết

```mermaid
flowchart TB
    ASW[Application SW-Cs]
    RTE[RTE]
    subgraph BSW[Basic Software]
      SERV[Services Layer<br/>System, Memory, Communication, Crypto, Diagnostics]
      ECUABS[ECU Abstraction Layer]
      MCAL[Microcontroller Abstraction Layer]
      CDD[Complex Device Drivers]
      SERV --> ECUABS --> MCAL
      CDD -. direct/special access .-> MCAL
    end
    HW[MCU + ECU Hardware]
    ASW --> RTE --> SERV
    RTE --> CDD
    MCAL --> HW
    CDD --> HW
```

**Cách đọc sơ đồ:** bên trong BSW, Services cung cấp dịch vụ cấp cao; ECU Abstraction che khác biệt của thiết bị trên board; MCAL che khác biệt peripheral của MCU. CDD tạo đường cho hardware/behavior đặc thù nhưng vẫn cần interface và kiểm soát. Application SW-C chỉ thấy RTE, nhờ vậy có thể được map sang ECU khác dễ hơn về kiến trúc — dù timing/resource vẫn phải kiểm lại.

## 4. Application Software Component

SW-C định nghĩa:

- Port và interface.
- Runnable entity.
- Event kích hoạt runnable.
- Internal behavior.
- Data type và calibration parameter.
- Mode dependency.

Application không nên truy cập trực tiếp register phần cứng; nó tương tác qua RTE hoặc CDD được kiểm soát.

## 5. RTE

RTE được sinh theo cấu hình ECU và ánh xạ component. Vai trò:

- Gọi runnable theo event hoặc OS mapping.
- Sender-receiver communication.
- Client-server operation.
- Mode switch.
- Inter-ECU và intra-ECU communication abstraction.
- Truy cập BSW service qua standardized interface.

**Ví dụ:** một SW-C `BrakeRequestConsumer` đọc data element qua RTE. Nếu producer nằm cùng ECU, RTE có thể chuyển dữ liệu nội bộ. Nếu producer ở HPC/ECU khác, generated RTE/BSW mapping đưa dữ liệu qua communication stack. Application interface giữ tương tự nhưng deployment khác.

## 6. Communication stack ví dụ CAN

```mermaid
flowchart TB
    SWC[SW-C]
    RTE[RTE]
    COM[COM]
    PDUR[PduR]
    CANTP[CanTp - optional]
    CANIF[CanIf]
    CANDRV[Can Driver]
    CANTRCV[Can Transceiver Driver]
    BUS[CAN Bus]
    SWC --> RTE --> COM --> PDUR
    PDUR --> CANIF --> CANDRV --> BUS
    PDUR --> CANTP --> CANIF
    CANIF --> CANTRCV
```

**Cách đọc sơ đồ theo chiều phát:** SW-C ghi signal qua RTE; `Com` pack signal vào I-PDU; `PduR` chọn đường; `CanIf` cung cấp interface chung tới CAN Driver; CAN Driver điều khiển CAN controller để phát lên bus. `CanTp` là nhánh transport cho payload dài như UDS, không phải mọi signal đều đi qua CanTp. Transceiver Driver quản lý mode/wakeup của physical transceiver; đường dữ liệu cụ thể phụ thuộc architecture/module API.

**Chiều nhận** đi ngược: CAN Driver/CanIf báo PDU nhận được → PduR route → Com unpack → RTE cung cấp data cho runnable. Ở mỗi tầng cần xác định buffer, notification, timeout và error reaction.

Các module điển hình:

- COM: packing/unpacking signal và I-PDU.
- PduR: route PDU giữa upper/lower modules.
- CanIf: abstraction interface của CAN driver.
- CanTp: transport protocol cho payload dài/UDS.
- CanSM/ComM/Nm: quản lý trạng thái mạng và communication mode.

## 7. Diagnostic stack

```mermaid
flowchart TB
    TESTER[Tester] --> TP[CanTp / DoIP path]
    TP --> PDUR[PduR]
    PDUR --> DCM[Dcm]
    DCM --> APP[Application / Routine]
    DEM[Dem] --> DCM
    FIM[FiM] --> APP
    NVM[NvM] --> DEM
```

**Cách đọc sơ đồ:** request UDS từ tester đi qua transport/PduR tới `Dcm`. Dcm kiểm session/security và gọi application routine hoặc data provider. `Dem` quản lý event/DTC để Dcm trả dữ liệu chẩn đoán; `FiM` có thể inhibit function dựa trên event; `NvM` giữ dữ liệu cần tồn tại qua reset. Mũi tên minh họa quan hệ chính, không phải toàn bộ API/callback.

- Dcm: diagnostic communication manager.
- Dem: diagnostic event manager và DTC data.
- FiM: function inhibition dựa trên diagnostic event.
- NvM: lưu dữ liệu chẩn đoán và cấu hình.

## 8. Memory stack

```mermaid
flowchart TB
    APP[SW-C / BSW Client] --> NVM[NvM]
    NVM --> MEMIF[MemIf]
    MEMIF --> FEE[Fee]
    MEMIF --> EA[Ea]
    FEE --> FLS[Fls]
    EA --> EEP[Eep]
```

**Cách đọc sơ đồ:** client yêu cầu lưu logical block qua `NvM`; `MemIf` chọn backend; `Fee` mô phỏng EEPROM trên Flash qua `Fls`, còn `Ea` dùng EEPROM abstraction qua `Eep`. Tách layer cho phép application không biết địa chỉ/vật lý cụ thể, nhưng cấu hình block, endurance và power-loss behavior vẫn là trách nhiệm thiết kế.

Nên thiết kế block strategy, redundancy, CRC, write cycle, immediate/deferred write và power-loss behavior.

## 9. OS và scheduling

AUTOSAR OS quản lý task, ISR, alarm, schedule table, resource và protection. Thiết kế cần mapping runnable → task → core, đồng thời kiểm tra deadline, stack, WCET và priority inversion.

## 10. Mode và ECU state

Các module như EcuM, BswM, ComM và network state managers phối hợp boot, RUN, POST_RUN, shutdown, sleep và communication mode.

## 11. Multicore

- Phân bổ OS application và task theo core.
- Inter-core communication qua RTE/IOC hoặc cơ chế vendor.
- Spinlock và shared resource phải hạn chế.
- Cần xem xét cache coherency, memory placement và timing interference.

## 12. CDD

Complex Device Driver được dùng khi:

- Thiết bị không có module AUTOSAR chuẩn.
- Cần truy cập phần cứng đặc thù hoặc latency rất thấp.
- Cần tích hợp IP/legacy driver.

CDD không nên trở thành đường tắt bỏ qua toàn bộ abstraction vì sẽ làm giảm portability, testability và safety evidence.

## 13. Một vòng end-to-end: brake request vào Classic ESC

1. CAN Driver nhận frame và báo qua CanIf.
2. PduR route I-PDU tới Com.
3. Com unpack signal; E2E library/transformer và logic liên quan kiểm protection theo cấu hình.
4. RTE kích hoạt/cung cấp data cho runnable.
5. Runnable kiểm range, mode và plausibility rồi cập nhật target.
6. OS schedule control task; driver/MCAL điều khiển output hardware.
7. Monitor phát hiện timeout/fault; Dem ghi event, function chuyển degraded behavior khi yêu cầu.

Luồng này nối network, platform và application. AUTOSAR chuẩn hóa nhiều ranh giới, nhưng semantic của brake request và safety reaction vẫn phải do system/application design định nghĩa.

## 14. Kiểm tra nhanh

1. RTE tạo abstraction gì cho SW-C?
2. Com “pack signal” khác PduR “route PDU” thế nào?
3. Vì sao normal CAN signal thường không đi qua CanTp?
4. Dcm và Dem khác trách nhiệm nào?
5. Khi nào CDD hợp lý và rủi ro lạm dụng là gì?

## 15. Tóm tắt và nối sang bài sau

- Classic có ba vùng chính: Application, RTE và BSW chạy trên MCU.
- BSW chia service, abstraction và driver để giảm coupling giữa application và hardware/network.
- Architecture chuẩn không thay thế interface semantic, timing analysis, configuration, safety và test.

Bài 08 không thêm một runtime layer mới. Nó đổi góc nhìn sang **mức đóng gói và conformance của implementation BSW**: [ICC1, ICC2 và ICC3](08-autosar-icc1-icc2-icc3.md).
