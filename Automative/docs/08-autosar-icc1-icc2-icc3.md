# 08. AUTOSAR ICC1, ICC2 và ICC3

## 1. Khái niệm chính

**ICC** là **Implementation Conformance Class** của Basic Software trong AUTOSAR Classic. ICC mô tả mức độ cấu trúc nội bộ của một implementation phải bám theo các module/cluster AUTOSAR.

> ICC1/ICC2/ICC3 không phải ba giao thức, không phải ba layer và không phản ánh ASIL hay sức mạnh phần cứng của ECU.

Dù triển khai theo ICC nào, hành vi quan sát từ bên ngoài phải phù hợp với hành vi được quy định ở mức module ICC3 cho các feature/interface được công bố hỗ trợ.

## 2. ICC1 — black-box BSW cluster

### Kiến trúc

```mermaid
flowchart TB
    ASW[Application SW-Cs]
    subgraph ICC1[ICC1 Black-Box Cluster]
      INT[Proprietary RTE/BSW internals<br/>legacy or optimized implementation]
    end
    NET[Vehicle Network]
    HW[ECU Hardware]
    ASW -->|Software Component Interface| ICC1
    ICC1 -->|Network Interface| NET
    ICC1 --> HW
```

### Đặc điểm

- BSW được xem như một **black box**.
- Không bắt buộc tách thành module AUTOSAR BSW tiêu chuẩn ở bên trong.
- Có thể chứa legacy platform, RTE/BSW proprietary hoặc code tối ưu đặc thù.
- Chỉ các interface/hành vi bên ngoài được yêu cầu conform.
- Hữu ích khi chuyển dần nền tảng legacy sang hệ sinh thái AUTOSAR.
- Feature được hỗ trợ có thể là subset và phải được công bố trong Implementation Conformance Statement.

### Khi phù hợp

- Tái sử dụng platform cũ.
- Vendor cung cấp stack dạng đóng.
- Mục tiêu chính là tương thích application/network interface, không cần thay thế từng BSW module.

### Hạn chế

- Khó thay module riêng lẻ.
- Khó quan sát/test nội bộ.
- Phụ thuộc vendor cao.
- Tích hợp tooling/module từ nhiều nguồn khó hơn.

## 3. ICC2 — BSW theo cluster

### Kiến trúc

```mermaid
flowchart TB
    ASW[Application SW-Cs] --> RTE[RTE]
    RTE --> C1[Communication Cluster<br/>Com + PduR + CanIf + ...]
    RTE --> C2[Diagnostic Cluster<br/>Dcm + Dem + ...]
    RTE --> C3[Memory Cluster<br/>NvM + MemIf + Fee/Ea + ...]
    C1 --> MCAL[MCAL / Drivers]
    C2 --> MCAL
    C3 --> MCAL
```

### Đặc điểm

- Một ICC2 cluster gom **2 đến N module ICC3 có liên quan logic**.
- Cluster cung cấp subset interface cần thiết của các module được gom.
- Bên trong cluster có thể proprietary hoặc tối ưu hóa.
- Có thể kết hợp ICC2 cluster và module ICC3 trong cùng một kiến trúc BSW.
- Thường dùng để đóng gói communication stack, diagnostic stack hoặc memory stack.

### Khi phù hợp

- Vendor muốn cung cấp một vertical stack hoàn chỉnh.
- Tối ưu performance/memory xuyên nhiều module.
- Muốn giảm số interface tích hợp nhưng vẫn giữ cấu trúc AUTOSAR theo nhóm.

### Hạn chế

- Khó thay một module nằm giữa cluster.
- Interface nội bộ không nhất thiết mở.
- Debug và root-cause có thể phụ thuộc vendor tool.

## 4. ICC3 — module-level conformance

### Kiến trúc

```mermaid
flowchart TB
    ASW[Application SW-Cs] --> RTE[RTE]
    RTE --> COM[Com]
    COM --> PDUR[PduR]
    PDUR --> CANIF[CanIf]
    CANIF --> CANDRV[Can Driver]
    RTE --> DCM[Dcm]
    DCM --> DEM[Dem]
    RTE --> NVM[NvM]
    NVM --> MEMIF[MemIf]
```

### Đặc điểm

- BSW được cấu trúc thành các module AUTOSAR riêng biệt.
- Module interface và behavior tuân theo specification tương ứng.
- Độ hạt tích hợp cao nhất trong ba class.
- Hỗ trợ thay thế, cấu hình và kiểm thử ở mức module tốt hơn.

### Khi phù hợp

- Dự án cần integration linh hoạt.
- OEM/Tier-1 muốn chọn module từ nhiều nguồn hoặc tự phát triển một số module.
- Cần traceability và test rõ ở mức module.

### Hạn chế

- Số interface và configuration item lớn.
- Integration effort và tool complexity cao.
- Tối ưu xuyên module có thể khó hơn nếu phải giữ interface chuẩn.

## 5. So sánh trực tiếp

| Tiêu chí | ICC1 | ICC2 | ICC3 |
|---|---|---|---|
| Đơn vị tuân thủ | Toàn cluster black box | Cluster của nhiều module | Từng BSW module |
| Cấu trúc bên trong | Proprietary | Proprietary trong cluster | Theo module AUTOSAR |
| Interface bên ngoài | SW-C/network interface | Cluster interface | Module interface |
| Tái sử dụng legacy | Rất phù hợp | Phù hợp một phần | Cần tái cấu trúc nhiều |
| Thay thế module đơn lẻ | Thấp | Trung bình/thấp | Cao hơn |
| Tối ưu xuyên module | Cao | Cao trong cluster | Bị ràng buộc interface |
| Integration complexity | Thấp ở biên | Trung bình | Cao |
| Vendor lock-in | Cao | Trung bình–cao | Thấp hơn về kiến trúc |

## 6. Quan hệ giữa ba class

```mermaid
flowchart LR
    ICC1[ICC1<br/>one black-box cluster] -->|tăng mức cấu trúc mở| ICC2[ICC2<br/>multiple logical clusters]
    ICC2 -->|tách đến mức module| ICC3[ICC3<br/>individual BSW modules]
```

Sơ đồ trên chỉ thể hiện mức độ granularity, không có nghĩa mọi dự án phải “nâng cấp” theo thứ tự ICC1 → ICC2 → ICC3.

## 7. Ví dụ migration

### Bước 1 — ICC1

Giữ nguyên legacy OS, drivers, communication và diagnostics trong một black box; chỉ cung cấp SW-C interface và CAN behavior tương thích.

### Bước 2 — ICC2

Tách communication, diagnostics và memory thành các cluster độc lập; giữ nội bộ mỗi cluster proprietary.

### Bước 3 — ICC3

Tách thành Com, PduR, CanIf, CanDrv, Dcm, Dem, NvM, MemIf... theo module interface.

## 8. Câu hỏi review kiến trúc ICC

- Interface nào bắt buộc mở cho integrator?
- Có cần thay một module từ vendor khác không?
- Ai sở hữu configuration và generated code?
- Acceptance test ở software-component interface và network interface như thế nào?
- ICS công bố những feature/parameter nào?
- Debug trace có đi xuyên cluster không?
- Safety manual và evidence được cung cấp ở cấp module hay cluster?
- Update/patch một module có buộc rebuild toàn cluster không?

## 9. Kết luận lựa chọn

- Chọn **ICC1** khi ưu tiên migration nhanh hoặc stack đóng đã ổn định.
- Chọn **ICC2** khi muốn cân bằng giữa modularity và tối ưu tích hợp.
- Chọn **ICC3** khi cần granularity, traceability và khả năng thay thế module cao.
