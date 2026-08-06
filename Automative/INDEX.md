# Lộ trình nhập môn Embedded Automotive

> Đây là lộ trình đọc chính. Nếu bạn mới bắt đầu, hãy đọc tuần tự từ Phần 1 đến Phần 5; đừng nhảy thẳng vào AUTOSAR khi chưa hiểu ECU và mạng trong xe giải quyết vấn đề gì.

## 1. Sau khi học xong, bạn sẽ hiểu gì?

Bạn sẽ có thể đi từ một yêu cầu cấp xe, ví dụ “xe phải tự phanh khi sắp va chạm”, đến các quyết định kỹ thuật chính:

1. Chức năng cần những cảm biến, ECU và cơ cấu chấp hành nào?
2. ECU nào ra quyết định, ECU nào giữ vòng điều khiển thời gian thực?
3. Dữ liệu đi qua CAN, LIN hay Ethernet, với timing và cơ chế bảo vệ nào?
4. Bên trong ECU có phần cứng, bootloader, hệ điều hành và application ra sao?
5. Khi nào dùng AUTOSAR Classic, Adaptive hoặc kiến trúc kết hợp?
6. Hệ thống chẩn đoán, cập nhật, xử lý lỗi và chống tấn công như thế nào?
7. Cách kiểm tra một kiến trúc đã đủ thông tin để chuyển sang thiết kế chi tiết.

Tài liệu tập trung vào **tư duy kiến trúc**. Nó không thay thế datasheet, tiêu chuẩn, specification AUTOSAR hay quy trình safety/security chính thức của một dự án sản xuất.

## 2. Một câu chuyện xuyên suốt

Các phần dùng lại ví dụ **phanh khẩn cấp tự động (AEB) trên xe điện**:

```mermaid
flowchart LR
    SENSOR[Camera và radar<br/>quan sát phía trước]
    HPC[Máy tính ADAS<br/>đánh giá nguy cơ]
    GW[Gateway<br/>định tuyến và kiểm soát]
    ESC[ECU phanh ESC<br/>điều khiển bánh xe]
    BRAKE[Cơ cấu phanh<br/>tạo lực phanh]

    SENSOR -->|dữ liệu môi trường| HPC
    HPC -->|yêu cầu giảm tốc| GW
    GW -->|bản tin đã được phép đi qua| ESC
    ESC -->|dòng điện/áp suất| BRAKE
```

**Cách đọc sơ đồ:** đọc từ trái sang phải. Camera/radar không trực tiếp điều khiển phanh. Máy tính ADAS quyết định *cần giảm tốc bao nhiêu*; ESC quyết định *điều khiển cơ cấu phanh thế nào* trong vòng lặp nhanh. Gateway là điểm nối mạng và biên kiểm soát, không phải nơi tính thuật toán AEB.

Ví dụ này sẽ được nhìn lại ở nhiều mức: toàn xe, mạng, phần cứng ECU, phần mềm, AUTOSAR, update, safety và security. Nhờ vậy mỗi khái niệm mới gắn vào một bức tranh đã biết.

## 3. Bản đồ 5 phần

| Phần | Câu hỏi trung tâm | Bài học | Kết quả sau phần |
|---|---|---|---|
| [1. Kiến trúc toàn xe](docs/part-1-vehicle-architecture/README.md) | Một chức năng được chia cho các ECU như thế nào? | 01–03 | Đọc được sơ đồ E/E và phân biệt distributed, domain, zonal, centralized |
| [2. Nền tảng ECU](docs/part-2-ecu-foundations/README.md) | Dữ liệu đi giữa ECU và chạy bên trong ECU ra sao? | 04–06 | Phân biệt network, hardware và software architecture |
| [3. AUTOSAR](docs/part-3-autosar/README.md) | AUTOSAR chuẩn hóa phần nào và nên dùng platform nào? | 07–09 | Hiểu Classic, ICC, Adaptive và ranh giới CP–AP |
| [4. Vòng đời, safety và security](docs/part-4-lifecycle-safety/README.md) | ECU được sửa lỗi/cập nhật an toàn và ứng phó lỗi/tấn công thế nào? | 10–11 | Nối diagnostics, bootloader, OTA, safety và cybersecurity thành một chuỗi |
| [5. Áp dụng thiết kế](docs/part-5-practical-design/README.md) | Ghép các mảnh thành kiến trúc hoàn chỉnh như thế nào? | 12–13 | Đọc một kiến trúc EV tham chiếu và tự review thiết kế |

Phụ lục dùng trong mọi phần:

- [Thuật ngữ](docs/appendices/14-glossary.md): tra nhanh chữ viết tắt và khái niệm.
- [Tài liệu tham khảo](docs/appendices/15-references.md): nguồn chính thức và tiêu chuẩn để học sâu.

## 4. Thứ tự đọc chi tiết

### Phần 1 — Từ chức năng xe đến kiến trúc E/E

1. [01. Kiến trúc E/E toàn xe](docs/part-1-vehicle-architecture/01-vehicle-ee-architecture.md) — học “bản đồ” trước.
2. [02. Các domain chức năng](docs/part-1-vehicle-architecture/02-domain-ecu-architecture.md) — nhận diện các vùng chức năng trên xe.
3. [03. Distributed, domain, zonal và centralized](docs/part-1-vehicle-architecture/03-domain-zonal-centralized.md) — hiểu vì sao kiến trúc xe thay đổi.

### Phần 2 — Từ đường truyền đến chương trình chạy trong ECU

4. [04. Mạng truyền thông trong xe](docs/part-2-ecu-foundations/04-in-vehicle-networks.md) — hiểu ECU trao đổi dữ liệu thế nào.
5. [05. Phần cứng ECU](docs/part-2-ecu-foundations/05-ecu-hardware-architecture.md) — theo một tín hiệu từ chân giắc đến MCU và actuator.
6. [06. Phần mềm ECU](docs/part-2-ecu-foundations/06-ecu-software-architecture.md) — theo ECU từ reset, boot đến runtime và sleep.

### Phần 3 — Chuẩn hóa software platform bằng AUTOSAR

7. [07. AUTOSAR Classic](docs/part-3-autosar/07-autosar-classic.md) — hiểu ASW, RTE, BSW bằng một luồng CAN cụ thể.
8. [08. ICC1, ICC2 và ICC3](docs/part-3-autosar/08-autosar-icc1-icc2-icc3.md) — hiểu ranh giới đóng gói BSW; đây là chủ đề nâng cao, có thể đọc lượt hai.
9. [09. AUTOSAR Adaptive và kiến trúc hỗn hợp](docs/part-3-autosar/09-autosar-adaptive-mixed.md) — phân chia HPC và ECU điều khiển.

### Phần 4 — Giữ hệ thống vận hành đúng trong toàn vòng đời

10. [10. Diagnostics, bootloader và OTA](docs/part-4-lifecycle-safety/10-diagnostics-bootloader-ota.md) — phát hiện, sửa chữa và cập nhật.
11. [11. Functional safety và cybersecurity](docs/part-4-lifecycle-safety/11-safety-cybersecurity.md) — xử lý lỗi vô ý và tấn công có chủ đích.

### Phần 5 — Ghép lại và tự kiểm tra

12. [12. Kiến trúc tham chiếu xe điện](docs/part-5-practical-design/12-reference-ev-architecture.md) — quan sát toàn bộ quyết định trên một mẫu cụ thể.
13. [13. Checklist thiết kế](docs/part-5-practical-design/13-design-checklist.md) — tự review một ECU hoặc một feature.

## 5. Cách học để “đọc đến đâu hiểu đến đó”

Mỗi bài dùng cùng một nhịp:

1. **Bạn sẽ hiểu gì?** — mục tiêu cần đạt, tránh đọc lan man.
2. **Nối với bài trước** — cho biết kiến thức mới gắn vào đâu.
3. **Khái niệm và sơ đồ** — giải thích từ tổng thể đến chi tiết.
4. **Cách đọc sơ đồ** — chỉ rõ thứ tự, ý nghĩa khối và mũi tên.
5. **Ví dụ xuyên suốt** — đưa khái niệm về AEB/EV cụ thể.
6. **Kiểm tra nhanh** — tự trả lời mà không nhìn lại bài.
7. **Tóm tắt và bài tiếp theo** — khóa kiến thức trước khi đi tiếp.

Nếu gặp một chữ viết tắt chưa được giải thích ngay lần đầu, mở [phụ lục thuật ngữ](docs/appendices/14-glossary.md). Không cần ghi nhớ toàn bộ tên module; trước hết hãy hiểu trách nhiệm và luồng dữ liệu.

## 6. Ba lớp không nên trộn lẫn

Người mới thường khó hiểu vì một sơ đồ đặt lẫn chức năng, phần mềm và phần cứng. Khi đọc, luôn hỏi sơ đồ đang nói về lớp nào:

| Lớp nhìn | Câu hỏi | Ví dụ |
|---|---|---|
| Chức năng | Xe cần làm gì? | AEB phát hiện nguy cơ và yêu cầu giảm tốc |
| Logic/phần mềm | Khối xử lý nào trao đổi dữ liệu gì? | Perception gửi object list cho planning |
| Vật lý/triển khai | Khối chạy trên ECU nào, nối bằng mạng gì? | Planning chạy trên HPC; yêu cầu phanh đi qua Ethernet/CAN tới ESC |

Cùng một chức năng có thể cần ba sơ đồ khác nhau. Một sơ đồ không cần trả lời mọi câu hỏi.

## 7. Mốc tự đánh giá

Sau mỗi phần, hãy thử giải thích bằng lời mà không dùng thuật ngữ mơ hồ:

- Sau Phần 1: “AEB được phân bổ qua những ECU nào và tại sao?”
- Sau Phần 2: “Một yêu cầu phanh đi qua mạng, phần mềm và phần cứng ESC thế nào?”
- Sau Phần 3: “Phần nào nên chạy Classic, phần nào nên chạy Adaptive?”
- Sau Phần 4: “Nếu update lỗi, mất mạng hoặc nhận remote command giả thì hệ thống làm gì?”
- Sau Phần 5: “Thiết kế còn thiếu interface, timing, fallback hay evidence nào?”

Nếu chưa trả lời được, quay lại phần “Cách đọc sơ đồ” và “Tóm tắt” của bài tương ứng trước khi học tiếp.
