# Phần 2 — Nền tảng ECU: mạng, phần cứng và phần mềm

> Câu hỏi của phần này: một dữ liệu đến ECU bằng cách nào, được xử lý ở đâu và cuối cùng tạo ra tác động vật lý ra sao?

[← Phần 1](../part-1-vehicle-architecture/README.md) · [Bắt đầu Bài 04 →](04-in-vehicle-networks.md)

## Nối với Phần 1

Phần 1 coi ECU như một khối. Phần 2 mở khối đó ra nhưng theo thứ tự có chủ ý:

1. Học **mạng** để biết dữ liệu đến và rời ECU thế nào.
2. Học **phần cứng** để biết tín hiệu điện đi qua transceiver, MCU và driver ra sao.
3. Học **phần mềm** để biết code khởi động, nhận dữ liệu, lập lịch và xử lý lỗi thế nào.

```mermaid
flowchart LR
    BUS[Vehicle network<br/>CAN/LIN/Ethernet]
    TRX[Transceiver/PHY<br/>đổi tín hiệu điện]
    MCU[MCU/SoC<br/>chạy phần mềm]
    DRV[Output driver<br/>cấp công suất]
    ACT[Actuator<br/>tác động vật lý]

    BUS <--> TRX <--> MCU --> DRV --> ACT
```

**Cách đọc sơ đồ:** đường mạng không nối thẳng vào code. Transceiver/PHY biến tín hiệu vật lý trên dây thành tín hiệu số mà controller hiểu. Phần mềm chạy trên MCU/SoC xử lý message rồi điều khiển output driver. Driver mới cung cấp điện áp/dòng điện phù hợp cho actuator; chân MCU thường không đủ công suất để làm việc đó.

## Ba kiến trúc khác nhau nhưng liên quan

| Góc nhìn | Trả lời | Không nên nhầm với |
|---|---|---|
| Network architecture | Node nào nối với bus/switch nào, dữ liệu có route nào? | Sơ đồ task hoặc module phần mềm |
| Hardware architecture | Nguồn, MCU, memory, transceiver, I/O và driver nối ra sao? | Luồng function cấp xe |
| Software architecture | Boot stage, OS/task, middleware và application tương tác ra sao? | Sơ đồ chân mạch điện |

Một interface chỉ hoàn chỉnh khi ba góc nhìn khớp nhau. Ví dụ “ESC nhận brake request 10 ms” kéo theo:

- network phải có bandwidth, priority, deadline và timeout;
- hardware phải có CAN/Ethernet controller và transceiver phù hợp;
- software phải có receive path, task xử lý và fault reaction đúng thời gian.

## Ví dụ xuyên suốt: yêu cầu phanh đi vào ESC

```mermaid
sequenceDiagram
    participant Net as CAN/Ethernet
    participant Hw as Controller + Transceiver
    participant Stack as Communication Stack
    participant App as Brake Application
    participant Out as Driver + Brake Actuator

    Net->>Hw: Frame/PDU arrives
    Hw->>Stack: Interrupt/DMA + received data
    Stack->>App: Validated signal/request
    App->>App: Range, freshness, plausibility
    App->>Out: Local control output
```

**Cách đọc sơ đồ:** đây là chuỗi nhân quả từ trên xuống. “Nhận được frame” chưa đồng nghĩa phanh ngay. Dữ liệu phải đi qua hardware và communication stack, được application kiểm tra, rồi vòng điều khiển cục bộ mới ra output. Mỗi ranh giới có thể gây delay hoặc lỗi và cần được thiết kế.

## Kết quả cần đạt

Sau Phần 2, bạn nên:

- chọn sơ bộ LIN, CAN/CAN FD hay Ethernet dựa trên use case;
- giải thích gateway khác switch và transceiver thế nào;
- nhận diện power, compute, memory, I/O, communication và protection trên block diagram ECU;
- mô tả boot flow và runtime task/process;
- nối một timing requirement từ network tới software task và actuator.

## Tự kiểm tra trước khi sang AUTOSAR

1. CAN ID có phải địa chỉ của ECU nhận không?
2. Transceiver khác CAN controller ở đâu?
3. Bootloader và application có cùng trách nhiệm không?
4. Watchdog phát hiện điều gì và ai phải phản ứng?
5. Signal-based và service-oriented khác nhau ở mô hình giao tiếp nào?

Tiếp theo: [Phần 3 — AUTOSAR](../part-3-autosar/README.md).
