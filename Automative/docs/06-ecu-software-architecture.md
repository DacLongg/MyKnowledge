# 06. Kiến trúc phần mềm ECU

## 1. Stack phần mềm tổng quát

```mermaid
flowchart TB
    APP[Application / Control Algorithms]
    MW[Middleware<br/>communication, diagnostics, storage]
    OS[OS / RTOS / Hypervisor]
    DRV[Drivers / BSP / MCAL]
    BOOT[Boot ROM / Bootloader]
    HW[MCU / SoC Hardware]
    APP --> MW --> OS --> DRV --> BOOT --> HW
```

Tùy ECU, các lớp có thể được sinh code, đóng gói thành vendor stack hoặc triển khai thủ công.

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

HPC cần process isolation, resource management, service discovery, lifecycle management và health monitoring.

## 5. Data flow pattern

### Signal-based

Phù hợp với CAN và AUTOSAR Classic: application đọc/ghi signal hoặc sender-receiver port theo cycle/event.

### Service-oriented

Phù hợp với Ethernet/Adaptive: client discover service và gọi method, subscribe event hoặc truy cập field.

### Shared memory / zero-copy

Phù hợp với camera và sensor data lớn, nhưng phải kiểm soát ownership, lifetime và memory protection.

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
