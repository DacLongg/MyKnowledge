# 06. Kiến trúc phần mềm ECU

> Bài này theo vòng đời phần mềm từ reset → boot → runtime → degraded/shutdown và nối application với hardware của Bài 05.

[← Bài 05](05-ecu-hardware-architecture.md) · [Tổng quan Phần 2](README.md) · [Sang Phần 3 →](../part-3-autosar/README.md)

## Bạn sẽ hiểu gì?

- Boot chain khác runtime software stack.
- MCU ECU dùng task/interrupt thế nào; HPC dùng process/VM thế nào.
- Signal, service và shared memory phù hợp với loại data flow nào.
- State, fault handling và configuration là phần của architecture chứ không phải chi tiết phụ.

## 1. Stack phần mềm tổng quát

```mermaid
flowchart TB
    subgraph RUNTIME[Runtime stack]
      APP[Application / Control Algorithms]
      MW[Middleware<br/>communication, diagnostics, storage]
      OS[OS / RTOS]
      DRV[Drivers / BSP / MCAL]
      APP --> MW --> OS --> DRV
    end
    ROM[Boot ROM] --> BL[Bootloader]
    BL -->|starts valid image| RUNTIME
    DRV --> HW[MCU / SoC Hardware]
    ROM --> HW
    BL --> HW
```

**Cách đọc sơ đồ:** có hai quan hệ khác nhau. Nhánh `Boot ROM → Bootloader → Runtime` là thứ tự theo thời gian sau reset. Bên trong `Runtime stack`, application dùng middleware/OS/driver để truy cập dịch vụ và hardware. Bootloader không phải một layer nằm “dưới driver” trong mọi lời gọi runtime; nó là software stage chọn/xác thực/khởi động image.

Tùy ECU, các lớp có thể được sinh code, đóng gói thành vendor stack hoặc triển khai thủ công. Ranh giới giữa middleware và OS/driver cũng khác theo platform.

## 2. Boot flow

```mermaid
sequenceDiagram
    participant ROM as Boot ROM
    participant BL as Bootloader
    participant APP as Application
    participant NET as Network
    ROM->>ROM: Reset cause + basic initialization
    ROM->>BL: Authenticate/load bootloader
    BL->>BL: Check image metadata/signature
    alt Valid application
      BL->>APP: Jump to application
    else Programming request or invalid image
      BL->>NET: Enter diagnostic programming mode
    end
```

**Cách đọc sơ đồ:** thời gian đi từ trên xuống. Boot ROM là code gốc chạy sau reset; nó thiết lập tối thiểu và chuyển quyền sang bootloader đáng tin cậy. Bootloader kiểm metadata/signature. Nếu image hợp lệ và không có programming request, nó khởi động application; nếu không, ECU ở đường recovery/programming. `alt` thể hiện hai nhánh loại trừ theo điều kiện.

Boot architecture cần mô tả:

- Chain of trust.
- Boot selection A/B/recovery.
- Programming protocol.
- Rollback prevention.
- Boot time budget.
- Reset reason và crash recovery.

## 3. Runtime architecture của ECU MCU

```mermaid
flowchart TB
    TASK1[Control Task 1 ms]
    TASK2[Communication Task 5/10 ms]
    TASK3[Diagnostics Task]
    TASK4[Background / NvM]
    RTOS[RTOS Scheduler]
    ISR[Interrupts]
    DRIVERS[Drivers]
    TASK1 --> RTOS
    TASK2 --> RTOS
    TASK3 --> RTOS
    TASK4 --> RTOS
    ISR --> DRIVERS
    RTOS --> DRIVERS
```

**Cách đọc sơ đồ:** task điều khiển 1 ms có deadline/priority cao hơn communication, diagnostics và background/NvM trong ví dụ. RTOS quyết định task nào chạy; interrupt báo sự kiện hardware và driver xử lý phần gần hardware. Sơ đồ lược giản: task không “đi qua scheduler” mỗi lần gọi driver theo nghĩa data flow; mũi tên biểu diễn quan hệ quản lý/thực thi.

**Ví dụ timing:** frame brake request đến gây RX interrupt; driver/stack đưa dữ liệu vào buffer; task communication xác nhận validity; control task 1 ms dùng giá trị mới. Worst-case từ frame arrival đến control output phải nhỏ hơn deadline end-to-end.

Các quyết định quan trọng:

- Static cyclic schedule hay preemptive RTOS.
- Task priority, period, deadline và WCET.
- ISR-to-task communication.
- Inter-core communication trên multicore MCU.
- Memory protection và timing protection.

## 4. Runtime architecture của HPC

```mermaid
flowchart TB
    HV[Hypervisor]
    G1[Safety OS / Adaptive Platform]
    G2[Linux / ADAS]
    G3[Android / IVI]
    MON[Health Monitor]
    HV --> G1
    HV --> G2
    HV --> G3
    HV --> MON
```

**Cách đọc sơ đồ:** hypervisor partition hardware cho các guest có mục tiêu khác nhau. Safety OS/Adaptive, Linux ADAS và Android IVI có thể cùng SoC nhưng bị giới hạn tài nguyên/I/O. Health Monitor quan sát lifecycle/health; nó không thay thế isolation do hypervisor, MMU/IOMMU và hardware cung cấp.

HPC cần process isolation, resource management, service discovery, lifecycle management và health monitoring.

## 5. Data flow pattern

### Signal-based

Phù hợp với CAN và AUTOSAR Classic: application đọc/ghi signal hoặc sender-receiver port theo cycle/event.

### Service-oriented

Phù hợp với Ethernet/Adaptive: client discover service và gọi method, subscribe event hoặc truy cập field.

### Shared memory / zero-copy

Phù hợp với camera và sensor data lớn, nhưng phải kiểm soát ownership, lifetime và memory protection.

Ba pattern có thể cùng tồn tại: CAN signal cho vehicle speed, SOME/IP/service cho vehicle service, shared buffer/zero-copy cho camera frame. Chọn pattern theo semantic, data size, latency, coupling và failure isolation, không theo trào lưu.

## 6. State management

```mermaid
stateDiagram-v2
    [*] --> PowerOff
    PowerOff --> Booting: wake/ignition
    Booting --> Running: init complete
    Running --> Degraded: fault detected
    Degraded --> Running: recovered
    Running --> ShutdownPrep: sleep request
    ShutdownPrep --> Sleep: persist + network off
    Sleep --> Booting: wake event
```

**Cách đọc sơ đồ:** chấm bắt đầu đi vào `PowerOff`; wake đưa ECU sang boot. Chỉ sau init complete ECU mới `Running`. Fault có thể đưa sang `Degraded` và phục hồi có kiểm soát. Sleep không đi trực tiếp từ Running: `ShutdownPrep` phải lưu dữ liệu và tắt network/outputs đúng thứ tự. Mỗi transition cần trigger, guard, action, timeout và owner rõ trong thiết kế thật.

Cần thống nhất state giữa application, communication stack, diagnostics, NvM và power manager.

## 7. Fault handling

- Detect: hardware monitor, timeout, plausibility, CRC, watchdog.
- Contain: partition, disable output, isolate network.
- Report: DTC, event log, telemetry.
- Recover: retry, reset component, reset ECU, switch image.
- Degrade: giới hạn torque, mất một feature, giữ minimal risk condition.

## 8. Configuration và variant

Nên tách:

- Source code dùng chung.
- Generated configuration.
- Calibration data.
- Vehicle variant/feature coding.
- Security credentials.
- Manufacturing data.

Không nên dùng nhiều nhánh source riêng cho từng xe nếu có thể quản lý bằng configuration và feature model.

## 9. Ghép boot, state và fault thành một kịch bản

Ví dụ application bank mới vừa được update:

1. Bootloader chọn image mới ở trạng thái `trial`.
2. Runtime khởi tạo driver, communication, storage và application theo dependency.
3. Health monitor kiểm watchdog, task deadline và critical service.
4. Nếu healthy trong cửa sổ cho phép, hệ thống commit image.
5. Nếu boot loop/crash, bootloader chọn recovery hoặc image cũ theo policy.
6. Event/DTC/reset reason được giữ đủ để chẩn đoán nguyên nhân.

Kịch bản này đi qua nhiều box trong sơ đồ; đó chính là lý do state và ownership phải được mô tả xuyên layer.

## 10. Kiểm tra nhanh

1. Vì sao bootloader không nên vẽ như một runtime layer giữa driver và hardware?
2. Interrupt và periodic task khác nhau ở trigger nào?
3. Shared memory nhanh nhưng tạo rủi ro ownership/isolation gì?
4. Transition `Running → Sleep` cần những hành động trung gian nào?

## 11. Tóm tắt Phần 2

- Boot chain thiết lập trust và chọn image; runtime stack thực hiện feature sau khi boot.
- MCU tối ưu deterministic task/interrupt; HPC cần process/VM isolation và lifecycle management.
- Data flow, state machine, fault reaction và variant strategy phải là quyết định kiến trúc có thể kiểm thử.

Bạn đã biết một software platform cần làm gì. [Phần 3](../part-3-autosar/README.md) sẽ đặt các trách nhiệm đó vào kiến trúc và interface AUTOSAR.
