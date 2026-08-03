# 09. AUTOSAR Adaptive và kiến trúc hỗn hợp CP–AP

## 1. Phạm vi

AUTOSAR Adaptive hướng tới high-performance ECU dùng POSIX OS, process động và service-oriented communication. Use case điển hình gồm ADAS, autonomous driving, vehicle computer và các chức năng cần cập nhật/triển khai linh hoạt.

## 2. Kiến trúc Adaptive

```mermaid
flowchart TB
    AA[Adaptive Applications]
    ARA[ARA Services and APIs]
    subgraph FC[Functional Clusters]
      EXEC[Execution Management]
      COM[Communication Management]
      SM[State Management]
      PHM[Platform Health Management]
      UCM[Update and Configuration Management]
      PER[Persistency]
      DIAG[Diagnostics]
      CRYPTO[Cryptography / IAM]
      LT[Log and Trace]
    end
    OS[POSIX OS]
    VM[(Virtual Machine / Hardware)]
    AA --> ARA --> FC --> OS --> VM
```

## 3. Khác biệt chính với Classic

| Khía cạnh | Classic Platform | Adaptive Platform |
|---|---|---|
| Target | MCU | MPU/SoC/HPC |
| Runtime | static, generated | process/service oriented |
| OS | AUTOSAR OS/RTOS | POSIX OS |
| Application | SW-C + runnable | Adaptive application process |
| Communication | signal/PDU, RTE | service/API qua ARA |
| Deployment | cấu hình tĩnh | linh hoạt hơn, package/update |
| Use case | hard real-time control | high compute, fail-operational use case |

Adaptive không thay thế toàn bộ Classic. Control loop phanh, lái, motor hoặc BMS vẫn thường phù hợp với Classic MCU.

## 4. Service-oriented communication

```mermaid
sequenceDiagram
    participant C as Client App
    participant CM as Communication Management
    participant S as Service App
    C->>CM: Find service
    CM-->>C: Service instance available
    C->>S: Method request
    S-->>C: Method response
    S-->>C: Event notification
```

Thiết kế cần xác định service interface, instance, discovery, version compatibility, timeout và security policy.

## 5. Lifecycle và health management

- Execution Management khởi động/dừng process theo manifest.
- State Management điều phối machine/function state.
- Platform Health Management giám sát deadline, alive supervision và process health.
- Update and Configuration Management quản lý software package/update.

## 6. Kiến trúc kết hợp Classic–Adaptive

```mermaid
flowchart LR
    subgraph AP[Adaptive HPC]
      PLAN[Planning / Vehicle Services]
      ARACOM[ara::com]
    end
    subgraph CP[Classic ECU]
      SWC[Control SW-C]
      RTE[RTE]
      BSW[BSW]
    end
    PLAN --> ARACOM
    ARACOM <-->|SOME/IP / Ethernet| SOMEIP[SOME/IP stack / Gateway]
    SOMEIP <-->|Ethernet/CAN gateway| BSW
    BSW --> RTE --> SWC
```

Ví dụ:

- Adaptive HPC tính trajectory.
- Classic chassis ECU nhận target và thực hiện điều khiển vòng kín.
- Gateway chuyển service/PDU và áp policy.

## 7. Phân bổ trách nhiệm

| Chức năng | Nơi phù hợp |
|---|---|
| Camera perception | Adaptive/HPC |
| Trajectory planning | Adaptive/HPC |
| Wheel slip control | Classic ESC ECU |
| Motor current control | Classic inverter MCU |
| Vehicle cloud service | Adaptive/T-Box |
| Local door motor | Classic/LIN node |
| Global update orchestration | Adaptive/gateway |

## 8. Hypervisor và mixed-criticality

Một SoC có thể chạy nhiều guest:

```mermaid
flowchart TB
    HV[Type-1 Hypervisor]
    APVM[Adaptive AUTOSAR VM]
    LIVM[Linux ADAS VM]
    IVIVM[Android IVI VM]
    SAFETY[Safety MCU/Island]
    HV --> APVM
    HV --> LIVM
    HV --> IVIVM
    SAFETY -. monitors .-> HV
```

Cần chứng minh isolation về CPU time, memory, I/O, interrupt và shared resource; không nên coi virtualization tự động tạo ra safety.

## 9. Interface contract giữa CP và AP

- Data/service semantic và version.
- Timing, timeout và freshness.
- E2E protection.
- Diagnostic ownership.
- State synchronization.
- Update compatibility.
- Security identity và authorization.
- Fallback khi AP/HPC unavailable.
