# Phần 5 — Áp dụng vào một thiết kế hoàn chỉnh

> Câu hỏi của phần này: làm thế nào ghép topology, ECU, network, software platform, update, safety và security thành một lập luận kiến trúc có thể review?

[← Phần 4](../part-4-lifecycle-safety/README.md) · [Bắt đầu Bài 12 →](12-reference-ev-architecture.md)

## Cách dùng phần này

Bài 12 không phải “kiến trúc chuẩn cho mọi EV”. Nó là một **worked example** để thấy các quyết định ở bốn phần trước xuất hiện cùng nhau. Bài 13 là checklist để tìm chỗ thiếu, không phải công thức bảo đảm thiết kế đúng.

Hãy đọc theo hai lượt:

1. Lượt đầu theo luồng AEB từ sensor → HPC → gateway → ESC/EPS/VCU → actuator.
2. Lượt hai chọn một failure, ví dụ mất Ethernet hoặc update lỗi, rồi theo state/fallback/evidence liên quan.

## Từ yêu cầu đến bằng chứng

```mermaid
flowchart LR
    REQ[Yêu cầu/constraint]
    DEC[Quyết định kiến trúc]
    IF[Interface + timing + state]
    MECH[Cơ chế HW/SW]
    TEST[Phương pháp kiểm chứng]
    EVID[Evidence/kết quả]

    REQ --> DEC --> IF --> MECH --> TEST --> EVID
```

**Cách đọc sơ đồ:** một block diagram đẹp mới chỉ là phần `DEC`. Thiết kế chặt chẽ phải chỉ ra interface, timing và state; cơ chế thực hiện; cách test; cuối cùng là evidence. Nếu không trace ngược được từ evidence về requirement, review chưa đóng được câu hỏi “tại sao tin rằng thiết kế đáp ứng yêu cầu?”.

## Mẫu lập luận ngắn cho AEB

| Bước | Ví dụ |
|---|---|
| Requirement | Khi nguy cơ va chạm vượt ngưỡng, hệ thống yêu cầu giảm tốc trong deadline đã xác định |
| Allocation | HPC đánh giá nguy cơ; ESC giữ vòng điều khiển phanh cục bộ |
| Interface | Motion request có unit, range, cycle, freshness, E2E và timeout |
| Failure behavior | Mất/invalid request: ESC không dùng target cũ vô hạn; chuyển behavior đã định nghĩa |
| Security | Gateway chỉ route nguồn được phép; chống replay và rate abuse theo threat model |
| Verification | Test nominal timing, delayed/lost/corrupt/replayed message và reset HPC |

Mỗi dòng phải được tinh chỉnh bằng kết quả HARA/TARA và constraint thật của dự án; bảng chỉ minh họa cách lập luận.

## Definition of done cho một review kiến trúc

Một review tốt không đòi hỏi mọi implementation detail đã hoàn tất, nhưng tối thiểu phải rõ:

- system boundary và assumption;
- owner của decision, data và fallback;
- topology và interface contract;
- timing, memory, CPU, network và power budget;
- state/mode, startup, shutdown và degraded behavior;
- diagnostic/update/recovery concept;
- safety/security requirement và cơ chế chính;
- verification strategy, traceability, risk và open issue có owner.

## Bài tập kết thúc

Chọn một feature khác AEB, ví dụ điều hòa từ xa hoặc sạc EV, rồi tạo:

1. Một context diagram cấp xe.
2. Một sequence diagram cho luồng chính.
3. Một state diagram cho startup/shutdown/failure.
4. Một interface table gồm source, destination, semantic, timing và protection.
5. Một failure + một attack scenario.
6. Một checklist review có evidence dự kiến.

Nếu làm được mà không trộn lẫn function, software và physical deployment, bạn đã nắm được khung tư duy của bộ tài liệu.

[Quay lại lộ trình chính](../../INDEX.md) · [Tra thuật ngữ](../appendices/14-glossary.md)
