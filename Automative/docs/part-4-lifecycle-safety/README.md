# Phần 4 — Vòng đời vận hành, functional safety và cybersecurity

> Câu hỏi của phần này: hệ thống giữ được khả năng chẩn đoán, sửa chữa, cập nhật và phản ứng đúng trước lỗi hoặc tấn công trong nhiều năm sử dụng như thế nào?

[← Phần 3](../part-3-autosar/README.md) · [Bắt đầu Bài 10 →](10-diagnostics-bootloader-ota.md)

## Vì sao diagnostics, update, safety và security nằm cùng phần?

Chúng có mục tiêu riêng nhưng chạm vào cùng các cơ chế:

- diagnostics có quyền đọc trạng thái, chạy routine và đôi khi ghi dữ liệu;
- bootloader có quyền thay phần mềm đang chạy;
- OTA đưa software package từ bên ngoài vào xe;
- safety yêu cầu lỗi được phát hiện và hệ thống chuyển sang trạng thái chấp nhận được;
- security yêu cầu chỉ đúng chủ thể, đúng phần mềm và đúng điều kiện mới được phép tác động.

Vì vậy một update “chạy được” chưa đủ. Nó phải xác thực, chịu mất nguồn, tương thích giữa ECU, có health check, rollback hợp lý và không phá safety concept.

## Chuỗi vòng đời của một lỗi phần mềm

```mermaid
flowchart LR
    DETECT[ECU phát hiện lỗi<br/>monitor + DTC]
    DIAG[Tester/backend<br/>đọc và phân tích]
    FIX[Nhà phát triển<br/>tạo bản sửa]
    SIGN[Backend<br/>ký package]
    UPDATE[Vehicle/ECU<br/>cài đặt có kiểm soát]
    VERIFY[Health check<br/>và theo dõi sau update]

    DETECT --> DIAG --> FIX --> SIGN --> UPDATE --> VERIFY
    VERIFY -. lỗi còn tồn tại .-> DETECT
```

**Cách đọc sơ đồ:** luồng chính đi từ trái sang phải và có vòng phản hồi. DTC không tự sửa lỗi; nó cung cấp evidence cho chẩn đoán. Chữ ký chứng minh nguồn gốc và tính toàn vẹn package nhưng không chứng minh software không có bug. Health check sau cài đặt vẫn bắt buộc.

## Phân biệt failure và attack

| Tình huống | Safety nhìn thấy | Security nhìn thấy | Cần phối hợp |
|---|---|---|---|
| CAN message sai do nhiễu | dữ liệu lỗi có thể gây hazard | không nhất thiết có attacker | CRC/E2E, timeout, degraded mode |
| Message hợp lệ bị phát lại có chủ ý | command cũ có thể nguy hiểm | replay attack | freshness + authentication + safety plausibility |
| ECU reset bất ngờ | mất chức năng trong một khoảng thời gian | có thể do DoS/exploit | restart policy, isolation, logging |
| Rollback firmware | có thể phục hồi bản ổn định | có thể quay về bản có lỗ hổng | recovery policy + anti-rollback có kiểm soát |

Safety hỏi “điều gì xảy ra nếu hệ thống sai?”. Security hỏi “ai có thể cố tình làm hệ thống sai?”. Kiến trúc cần trả lời cả hai.

## Kết quả cần đạt

Sau Phần 4, bạn nên:

- phân biệt monitor, event, DTC, diagnostic service và tester;
- mô tả chain từ Boot ROM đến application và recovery image;
- giải thích A/B update, trial boot, commit và rollback;
- phân biệt HARA/safety concept với TARA/security concept;
- nhận diện xung đột giữa availability, reset, firewall, debug và rollback;
- đặt access condition cho diagnostics/update theo identity, role và vehicle state.

## Tự kiểm tra

1. Xác thực chữ ký package xảy ra ở những điểm nào và vì sao secure boot vẫn cần thiết?
2. Nếu mất điện giữa lúc update ECU thì recovery path là gì?
3. Watchdog reset có luôn là phản ứng an toàn không?
4. Firewall chặn message nghi ngờ có thể tạo safety impact nào?

Tiếp theo: [Phần 5 — Áp dụng thiết kế](../part-5-practical-design/README.md).
