# Phần 1 — Kiến trúc điện/điện tử toàn xe

> Câu hỏi của phần này: một tính năng người lái nhìn thấy được biến thành cảm biến, ECU, mạng và actuator như thế nào?

[← Lộ trình chính](../../INDEX.md) · [Bắt đầu Bài 01 →](01-vehicle-ee-architecture.md)

## Vì sao phải học phần này trước?

Nếu bắt đầu từ MCU, CAN frame hay module AUTOSAR, người mới biết nhiều “mảnh” nhưng không biết chúng phục vụ điều gì. Kiến trúc toàn xe cung cấp bản đồ để đặt các mảnh đó đúng chỗ.

Hãy dùng AEB làm ví dụ:

- Ở góc nhìn người dùng: xe tự phanh để tránh hoặc giảm va chạm.
- Ở góc nhìn chức năng: cần nhận biết vật cản, ước lượng nguy cơ và chọn mức giảm tốc.
- Ở góc nhìn hệ thống: camera/radar, HPC, gateway, ESC, VCU và cluster cùng tham gia.
- Ở góc nhìn triển khai: các ECU nối bằng Ethernet/CAN, có nguồn, boot, diagnostics và cơ chế fallback.

Một feature không đồng nghĩa với một ECU. Đây là ý quan trọng nhất của phần.

## Ba bài tạo thành một chuỗi

```mermaid
flowchart LR
    B1[Bài 01<br/>Nhìn toàn bộ hệ E/E]
    B2[Bài 02<br/>Nhận diện từng domain]
    B3[Bài 03<br/>So sánh cách tổ chức ECU]
    OUT[Kết quả<br/>Tự đọc topology cấp xe]

    B1 --> B2 --> B3 --> OUT
```

**Cách đọc sơ đồ:** Bài 01 cung cấp từ vựng và các góc nhìn. Bài 02 “phóng to” các nhóm chức năng như energy, chassis, body và ADAS. Bài 03 dùng hai bài trước để giải thích vì sao xe chuyển từ nhiều ECU phân tán sang domain, zonal và centralized. Không nên đảo Bài 02 và 03 khi đọc lần đầu.

## Kiến thức đầu vào

Không yêu cầu biết AUTOSAR hay điện tử chuyên sâu. Chỉ cần hình dung được ba khái niệm:

- **Sensor** đo thế giới vật lý, ví dụ tốc độ bánh xe.
- **Controller/ECU** tính toán quyết định.
- **Actuator** tác động trở lại thế giới vật lý, ví dụ motor hoặc van phanh.

## Mô hình tư duy dùng trong cả phần

Với mỗi feature, đặt sáu câu hỏi theo thứ tự:

1. **Input:** xe quan sát hoặc nhận lệnh từ đâu?
2. **Decision:** thành phần nào ra quyết định cấp cao?
3. **Execution:** ECU nào giữ vòng điều khiển actuator?
4. **Communication:** dữ liệu phải đi qua những mạng/gateway nào?
5. **Failure:** mất một input, ECU hoặc đường truyền thì sao?
6. **Power/lifecycle:** khối nào phải thức, boot và sẵn sàng trước?

Đừng chọn “centralized” hay “zonal” chỉ vì đó là xu hướng. Quyết định luôn phải quay về timing, safety, wiring, compute, power, cost và ownership.

## Kết quả cần đạt

Sau Phần 1, bạn nên:

- phân biệt function, logical component, ECU vật lý và network;
- mô tả vai trò của gateway, domain controller, zone controller và HPC;
- phân biệt cách nhóm theo chức năng (domain) và theo vị trí (zone);
- giải thích vì sao control loop nhanh vẫn thường ở ECU gần actuator;
- đọc một sơ đồ topology và kể lại được luồng của một feature.

## Tự kiểm tra trước khi sang Phần 2

1. Camera có phải luôn là sensor “thụ động” không, hay nó có thể là smart sensor/ECU?
2. Vì sao máy tính ADAS không nên điều khiển trực tiếp transistor công suất của phanh?
3. Domain controller và zone controller khác nhau ở tiêu chí gom chức năng nào?
4. Centralized computing có đồng nghĩa xóa bỏ mọi ECU cục bộ không?

Nếu trả lời được bằng lời của mình, chuyển sang [Phần 2 — Nền tảng ECU](../part-2-ecu-foundations/README.md).
