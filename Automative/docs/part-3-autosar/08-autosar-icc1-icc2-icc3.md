# 08. AUTOSAR ICC1, ICC2 và ICC3

> Đây là bài về ranh giới integration/vendor của BSW, không phải data-flow layer, safety level hay “đời” ECU.

[← Bài 07](07-autosar-classic.md) · [Tổng quan Phần 3](README.md) · [Bài 09 →](09-autosar-adaptive-mixed.md)

## Bạn sẽ hiểu gì?

- “Conformance ở biên nào?” là câu hỏi trung tâm của ICC.
- ICC1 coi BSW như black box lớn; ICC2 gom các module liên quan thành cluster; ICC3 tách ở mức module.
- Granularity ảnh hưởng replaceability, configuration, test, debug và vendor dependency.
- ICC cao hơn không đồng nghĩa performance/safety/quality cao hơn.

## 1. Khái niệm chính

**ICC** là **Implementation Conformance Class** của Basic Software trong AUTOSAR Classic. ICC mô tả mức độ cấu trúc nội bộ của một implementation phải bám theo các module/cluster AUTOSAR.

> ICC1/ICC2/ICC3 không phải ba giao thức, không phải ba layer và không phản ánh ASIL hay sức mạnh phần cứng của ECU.

Dù triển khai theo ICC nào, hành vi quan sát từ bên ngoài phải phù hợp với hành vi được quy định ở mức module ICC3 cho các feature/interface được công bố hỗ trợ.

Hãy hình dung ba cách mua một bộ máy:

- ICC1: mua cả máy đã đóng kín, kiểm đầu vào/đầu ra.
- ICC2: mua vài cụm chức năng lớn, có ranh giới giữa các cụm.
- ICC3: mua từng module theo interface chuẩn và tự tích hợp chi tiết hơn.

Ẩn dụ chỉ giúp hiểu granularity; tiêu chí chính thức vẫn là interface, behavior, feature được công bố và configuration/conformance statement.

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

**Cách đọc sơ đồ:** application nhìn thấy Software Component Interface, network nhìn thấy Network Interface, còn RTE/BSW nội bộ nằm trong black box proprietary. Hai biên quan sát được là nơi integration/conformance được kiểm. Không được suy ra bên trong không có OS, driver hay diagnostics; chỉ là chúng không bắt buộc lộ ra theo module ICC3.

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

**Cách đọc sơ đồ:** RTE làm việc với ba cluster logic. Mỗi cluster có thể chứa nhiều module quen thuộc ở Bài 07 nhưng chỉ lộ subset interface cần thiết. Các cluster cùng dùng MCAL/driver trong hình minh họa. Ranh giới cluster cho phép mix ICC2 và ICC3, nhưng thay một module *bên trong* cluster vẫn có thể không khả thi.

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

**Cách đọc sơ đồ:** mỗi box BSW là một integration unit theo module interface. Communication, diagnostics và memory không bị che trong cluster lớn. Integrator thấy nhiều interface/configuration point hơn, đổi lại có granularity để cấu hình, test hoặc thay thế ở mức module tốt hơn.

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

**Cách đọc sơ đồ:** trục từ trái sang phải chỉ là mức granularity/rõ cấu trúc tăng lên. Nó không phải timeline release, maturity ladder hay safety ranking. Dự án có thể bắt đầu và kết thúc ở bất kỳ class nào phù hợp, hoặc kết hợp ICC2 cluster với ICC3 modules.

Sơ đồ trên không có nghĩa mọi dự án phải “nâng cấp” theo thứ tự ICC1 → ICC2 → ICC3.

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

Quyết định không nên dựa trên một dòng kết luận. Hãy ghi trade-off cùng evidence vendor thực sự cung cấp: supported feature/ICS, configuration input/output, test point, generated artifact, debug trace, safety manual, patch unit và trách nhiệm khi lỗi xuyên boundary.

## 10. Ví dụ review vendor boundary

Giả sử dự án muốn thay `CanIf` nhưng giữ phần còn lại:

- Với ICC1, `CanIf` có thể không tồn tại như ranh giới mở; yêu cầu gần như không khả thi nếu vendor không hỗ trợ.
- Với ICC2 communication cluster, `CanIf` nằm trong cluster nên vẫn thường không thay riêng được.
- Với ICC3, ranh giới module rõ hơn nhưng **không bảo đảm plug-and-play**: release, configuration, extension, memory mapping, safety evidence và toolchain vẫn phải tương thích.

Đây là khác biệt giữa *khả năng kiến trúc* và *khả năng tích hợp thực tế*.

## 11. Kiểm tra nhanh

1. ICC mô tả runtime layer hay implementation granularity?
2. ICC1 black box có nghĩa hành vi bên ngoài được phép tùy ý không?
3. ICC2 khác ICC3 tại biên thay thế/test nào?
4. Vì sao ICC3 chưa bảo đảm thay module từ vendor khác mà không tốn effort?

## 12. Tóm tắt và nối sang bài sau

- ICC trả lời BSW được conformance/đóng gói ở biên black box, cluster hay module.
- Granularity mở hơn thường tăng integration point và flexibility nhưng cũng tăng configuration/tool effort.
- Chọn class bằng ownership, replaceability, test/debug, evidence và lifecycle patching; không dùng class như thang chất lượng.

Bài 09 quay lại platform/runtime và mở rộng từ MCU Classic sang HPC Adaptive: [AUTOSAR Adaptive và kiến trúc hỗn hợp](09-autosar-adaptive-mixed.md).
