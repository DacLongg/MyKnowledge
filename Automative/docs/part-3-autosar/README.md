# Phần 3 — AUTOSAR từ bài toán đến platform

> Câu hỏi của phần này: khi ECU ngày càng phức tạp và nhiều bên cùng phát triển, phần mềm được chia lớp và chuẩn hóa interface như thế nào?

[← Phần 2](../part-2-ecu-foundations/README.md) · [Bắt đầu Bài 07 →](07-autosar-classic.md)

## AUTOSAR không phải là gì?

Trước khi học chi tiết, loại bỏ bốn hiểu lầm phổ biến:

- AUTOSAR không phải một hệ điều hành duy nhất.
- AUTOSAR không viết thay thuật toán điều khiển sản phẩm của OEM/Tier-1.
- Adaptive không phải bản nâng cấp thay thế toàn bộ Classic.
- Dùng AUTOSAR không tự động làm ECU đạt safety hoặc security.

AUTOSAR chuẩn hóa kiến trúc phần mềm, interface, data model và methodology để application, platform, tool và ECU từ nhiều nguồn có thể tích hợp có kiểm soát hơn.

## Tại sao chỉ học AUTOSAR sau Phần 2?

Các tên `RTE`, `Com`, `PduR`, `CanIf`, `Dcm`, `NvM` sẽ rời rạc nếu chưa biết một ECU cần communication, diagnostics, storage và scheduling. AUTOSAR đặt tên và chuẩn hóa ranh giới cho các trách nhiệm đã học; nó không tạo ra các nhu cầu đó từ con số không.

```mermaid
flowchart TB
    NEED[Nhu cầu ECU<br/>communication, storage, diagnostics, OS]
    CP[AUTOSAR Classic<br/>static, MCU, hard real-time]
    AP[AUTOSAR Adaptive<br/>process/service, HPC]
    MIX[Kiến trúc hỗn hợp<br/>HPC quyết định + ECU local control]

    NEED --> CP
    NEED --> AP
    CP --> MIX
    AP --> MIX
```

**Cách đọc sơ đồ:** cùng một tập nhu cầu nền tảng có thể dẫn đến Classic hoặc Adaptive tùy compute và runtime. Kiến trúc xe thực tế thường ghép cả hai. Hai mũi tên vào `MIX` thể hiện sự hợp tác, không phải Adaptive nằm “trên” Classic.

## Thứ tự ba bài

- **Bài 07 — Classic:** học ASW → RTE → BSW → hardware và theo một signal qua communication stack.
- **Bài 08 — ICC:** học cách implementation BSW được đóng gói ở mức black box, cluster hoặc module. Đây là bài về ranh giới tích hợp, không phải runtime data flow.
- **Bài 09 — Adaptive/mixed:** học process, service, lifecycle trên HPC và contract giữa HPC với Classic ECU.

Nếu chỉ cần kiến thức nhập môn, có thể đọc Bài 08 ở mức phần khái niệm + bảng so sánh, sau đó quay lại khi tham gia tích hợp BSW/vendor.

## Một quyết định platform tối giản

| Câu hỏi | Thiên về Classic | Thiên về Adaptive/HPC |
|---|---|---|
| Runtime | cấu hình tĩnh, task/runnable xác định | process và service linh hoạt hơn |
| Compute | MCU, RAM/Flash giới hạn | SoC đa nhân, DDR/storage lớn |
| Workload | vòng điều khiển hard real-time | perception, planning, vehicle service |
| Communication chính | signal/PDU | service/event, dữ liệu lớn |
| Ví dụ | ESC, EPS, BMS, inverter | ADAS HPC, vehicle computer |

Đây chỉ là sàng lọc ban đầu. Safety concept, worst-case timing, startup, availability, cost và ecosystem vẫn có thể thay đổi quyết định.

## Kết quả cần đạt

Sau Phần 3, bạn nên:

- kể lại đường đi của một signal từ SW-C đến CAN bus và ngược lại;
- giải thích vì sao RTE tạo abstraction cho application;
- phân biệt layer runtime với conformance class ICC;
- chọn Classic/Adaptive sơ bộ bằng workload và constraint;
- viết được contract tối thiểu giữa HPC và ECU điều khiển: semantic, timing, freshness, state, security và fallback.

## Tự kiểm tra

1. RTE có phải là CAN driver không?
2. `Com` và `PduR` khác trách nhiệm thế nào?
3. ICC3 có nghĩa ECU an toàn hơn ICC1 không?
4. Nếu HPC tính trajectory nhưng reset, ESC phải biết và phản ứng bằng cơ chế nào?

Tiếp theo: [Phần 4 — Vòng đời, safety và security](../part-4-lifecycle-safety/README.md).
