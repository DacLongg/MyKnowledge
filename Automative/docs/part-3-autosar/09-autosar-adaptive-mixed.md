# 09. AUTOSAR Adaptive và kiến trúc hỗn hợp CP–AP

> Bài này giải thích vì sao workload trên HPC cần process/service/lifecycle khác MCU Classic và cách hai platform phối hợp mà không làm mờ ranh giới safety/timing.

[← Bài 08](08-autosar-icc1-icc2-icc3.md) · [Tổng quan Phần 3](README.md) · [Sang Phần 4 →](../part-4-lifecycle-safety/README.md)

## Bạn sẽ hiểu gì?

- Adaptive application, ARA API và functional cluster giữ trách nhiệm gì.
- Service discovery/method/event khác signal/PDU ở mô hình giao tiếp.
- Vì sao Adaptive không thay mọi ECU Classic.
- Một CP–AP contract cần semantic, timing, state, update, security và fallback.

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

**Cách đọc sơ đồ:** Adaptive Application dùng các ARA API. Functional Cluster cung cấp execution, communication, state, health, update, persistency, diagnostics, crypto/IAM và log/trace. Các cluster dựa trên POSIX OS và compute/virtualized hardware. Đây là sơ đồ abstraction: không nên hiểu mọi API call bắt buộc đi qua một chuỗi tuần tự `ARA → tất cả cluster → OS`.

**Liên hệ Classic:** ARA/functional cluster không đơn giản là “RTE/BSW phóng to”. Hai platform có execution/deployment model khác nhau dù cùng giải quyết một số nhu cầu nền tảng.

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

“Fail-operational use case” của Adaptive cũng không có nghĩa cài Adaptive là hệ thống tự fail-operational. Redundant compute/network, state replication, health supervision, failover và safety argument vẫn phải được thiết kế.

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

**Cách đọc sơ đồ:** client trước hết tìm một service instance. Khi instance sẵn sàng, client có thể gọi method và nhận response; server cũng có thể phát event cho subscriber. Discovery tạo coupling động hơn so với CAN signal tĩnh, vì vậy version, availability, timeout và identity/authorization trở thành phần quan trọng của contract.

- **Method** phù hợp request/response có kết quả.
- **Event** phù hợp publisher đẩy cập nhật cho subscriber.
- **Field** biểu diễn giá trị có thể đọc/ghi/notify theo semantics được định nghĩa.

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

**Cách đọc sơ đồ:** planning chạy trong Adaptive HPC và dùng `ara::com`. SOME/IP/service path mang request qua Ethernet; gateway/stack có thể chuyển thành PDU/CAN mà Classic BSW hiểu. RTE cung cấp dữ liệu cho control SW-C. Gateway translation không chỉ đổi byte: semantic, scaling, timeout, E2E, state và error mapping phải được quy định.

**Ranh giới trách nhiệm:** HPC phát target cấp cao; Classic ECU kiểm target và đóng vòng actuator. Khi HPC/service mất, Classic ECU không giữ target cũ vô hạn mà chuyển fallback đã thiết kế.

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

**Cách đọc sơ đồ:** hypervisor chia SoC cho ba guest có workload khác nhau. Safety MCU/island nằm ở đường giám sát chấm để nhấn mạnh một đường độc lập hơn. Tuy nhiên “monitor hypervisor” là mô tả quá rộng; thiết kế thật phải nêu health signal, deadline, reset/power authority và reaction cụ thể.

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

## 10. Ví dụ contract HPC → ESC

| Nhóm | Nội dung tối thiểu |
|---|---|
| Semantic | loại target, coordinate/sign convention, unit, range, quality |
| Timing | cycle/event, deadline, maximum age, timestamp domain, timeout |
| Integrity | E2E/data ID/counter, invalid handling, sequence behavior sau restart |
| State | service availability, vehicle mode, startup/shutdown synchronization |
| Safety | ASIL decomposition/assumption nếu có, plausibility và local fallback |
| Security | identity, authorization, anti-replay, rate limit, logging |
| Version/update | compatible version range, deployment order, rollback combination |

Nếu một dòng còn “TBD”, architecture review cần có owner và thời hạn; không nên che khoảng trống bằng mũi tên `SOME/IP` chung chung.

## 11. Kiểm tra nhanh

1. Adaptive khác Classic ở execution/deployment model nào?
2. Service discovery tạo thêm failure mode gì?
3. Hypervisor có tự chứng minh freedom from interference không?
4. Gateway CP–AP phải map gì ngoài payload byte?

## 12. Tóm tắt Phần 3

- Classic phù hợp MCU/static hard-real-time; Adaptive hướng tới HPC với process/service/lifecycle linh hoạt hơn.
- Hai platform bổ sung nhau trong kiến trúc hybrid; chọn theo workload và constraint chứ không theo “mới/cũ”.
- Contract CP–AP là nơi timing, safety, security, state và update gặp nhau.

[Phần 4](../part-4-lifecycle-safety/README.md) sẽ theo ECU qua diagnostics, update, lỗi và tấn công trong toàn vòng đời.
