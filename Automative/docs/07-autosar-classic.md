# 07. Kiến trúc AUTOSAR Classic Platform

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
