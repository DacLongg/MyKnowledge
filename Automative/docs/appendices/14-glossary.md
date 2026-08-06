# Phụ lục A — Thuật ngữ cho người mới

[← Lộ trình chính](../../INDEX.md) · [Tài liệu tham khảo](15-references.md)

Thuật ngữ được nhóm theo chủ đề để dễ tạo liên hệ. Cột “Hiểu ngắn gọn” giải thích theo ngữ cảnh của bộ tài liệu, không thay thế định nghĩa chuẩn.

## 1. Khái niệm hệ thống và kiến trúc

| Thuật ngữ | Tên đầy đủ | Hiểu ngắn gọn |
|---|---|---|
| E/E | Electrical/Electronic architecture | Cách tổ chức chức năng điện/điện tử, ECU, mạng, nguồn, HW và SW trên xe |
| Feature/Function | Chức năng xe | Hành vi người dùng/hệ thống cần, ví dụ AEB hoặc điều hòa từ xa; không đồng nghĩa một ECU |
| Logical architecture | Kiến trúc logic | Chia function thành component và data flow trước khi chọn ECU vật lý |
| Physical/deployment architecture | Kiến trúc triển khai | Component chạy trên ECU nào và nối bằng network/power nào |
| ECU | Electronic Control Unit | Thiết bị điện tử có compute/I/O/software; có thể từ node nhỏ đến domain controller/HPC |
| Sensor | Cảm biến | Chuyển đại lượng vật lý thành dữ liệu/tín hiệu |
| Smart sensor | Cảm biến thông minh | Sensor có xử lý cục bộ và thường có network interface, ví dụ radar ECU |
| Actuator | Cơ cấu chấp hành | Biến lệnh điện thành tác động vật lý như lực, chuyển động, nhiệt |
| Gateway | Cổng nối mạng | Route/translate traffic giữa mạng và thường áp firewall/diagnostic/security policy |
| Domain | Miền chức năng | Nhóm theo chuyên môn như chassis, body, energy hoặc ADAS |
| Zone | Vùng vật lý | Nhóm I/O/ECU theo vị trí trên xe như front-left hoặc rear |
| Domain controller | Bộ điều khiển miền | Compute gom nhiều function cùng domain |
| Zone controller | Bộ điều khiển vùng | Gom local I/O, power và sub-network theo vị trí |
| Centralized computing | Điện toán tập trung | Nhiều workload chạy trên một/vài HPC có partition/isolation |
| Distributed architecture | Kiến trúc phân tán | Nhiều ECU chuyên dụng giữ function và I/O cục bộ |
| HPC | High-Performance Computer | ECU compute cao dùng SoC/DDR, thường cho ADAS/vehicle service/cockpit |
| HMI | Human–Machine Interface | Giao diện giữa người và xe: display, warning, button, audio |

## 2. ECU và domain thường gặp

| Viết tắt | Tên đầy đủ | Vai trò điển hình |
|---|---|---|
| VCU | Vehicle Control Unit | Phối hợp torque/energy/vehicle state, đặc biệt trên EV |
| BMS | Battery Management System | Ước lượng trạng thái pin và bảo vệ/điều khiển battery pack |
| ECM/EMS | Engine Control Module/System | Điều khiển động cơ đốt trong |
| TCU | Transmission Control Unit | Điều khiển hộp số |
| ESC/ESP | Electronic Stability Control/Program | Điều khiển ổn định xe và phanh bánh xe |
| EPS | Electric Power Steering | Điều khiển trợ lực lái điện |
| BCM | Body Control Module | Điều phối body/comfort như đèn, khóa, cửa, wake/sleep |
| T-Box | Telematics Control Unit | Kết nối cellular/GNSS/cloud, eCall, telemetry, OTA client |
| IVI | In-Vehicle Infotainment | Head unit/multimedia/navigation/connectivity người dùng |
| ADAS | Advanced Driver Assistance Systems | Các chức năng hỗ trợ lái dùng sensing/perception/planning/control |
| AEB | Automatic Emergency Braking | Phanh khẩn cấp tự động khi đánh giá có nguy cơ va chạm |
| OBC | On-Board Charger | Chuyển nguồn sạc AC thành DC phù hợp cho pin HV |

## 3. Phần cứng ECU

| Viết tắt/thuật ngữ | Tên đầy đủ | Hiểu ngắn gọn |
|---|---|---|
| MCU | Microcontroller Unit | Compute tích hợp Flash/SRAM/peripheral, phù hợp control real-time |
| MPU | Microprocessor Unit | Processor thường dùng memory ngoài/MMU và OS phong phú |
| SoC | System on Chip | Chip tích hợp CPU cùng GPU/NPU/ISP/I/O cho workload lớn |
| PMIC | Power Management IC | Tạo/giám sát các rail nguồn và điều phối power/reset |
| SBC | System Basis Chip | IC tích hợp power/watchdog/transceiver và chức năng nền ECU |
| AFE | Analog Front End | Conditioning/filter/amplify tín hiệu analog trước ADC/compute |
| ADC | Analog-to-Digital Converter | Chuyển điện áp/dòng analog thành số |
| Transceiver/PHY | Physical-layer interface | Đổi tín hiệu logic controller thành tín hiệu điện trên CAN/LIN/Ethernet và ngược lại |
| Controller | Protocol controller | Xử lý frame/protocol số; ví dụ CAN controller thường nằm trong MCU |
| High-/low-side driver | Driver công suất | Đóng/cắt tải về nguồn hoặc mass với protection/diagnostics |
| H-bridge | Cầu H | Driver cho phép motor DC quay hai chiều |
| Watchdog | Bộ giám sát sống | Yêu cầu software phục vụ đúng nhịp; timeout tạo cảnh báo/reset/reaction |
| ECC | Error-Correcting Code | Phát hiện/sửa một số lỗi bit trong memory/data path |
| HSM | Hardware Security Module | Vùng HW/SW cách ly cho key và thao tác crypto nhạy cảm |
| Root of trust | Gốc tin cậy | Thành phần ban đầu được tin để xác minh stage tiếp theo |

## 4. Mạng và dữ liệu

| Viết tắt | Tên đầy đủ | Hiểu ngắn gọn |
|---|---|---|
| CAN | Controller Area Network | Bus message-based nhiều node, dùng arbitration theo identifier |
| CAN FD | CAN Flexible Data-rate | CAN với payload lớn hơn và data phase có thể nhanh hơn |
| LIN | Local Interconnect Network | Bus chi phí thấp, master điều phối schedule cho slave |
| Ethernet | Automotive Ethernet | Link/switch băng thông cao cho backbone, IP, service, camera |
| TSN | Time-Sensitive Networking | Nhóm cơ chế Ethernet hỗ trợ timing/deterministic behavior |
| gPTP | generalized Precision Time Protocol | Cơ chế đồng bộ thời gian, thường theo IEEE 802.1AS |
| SOME/IP | Scalable service-Oriented MiddlewarE over IP | Protocol/middleware cho service-oriented communication |
| PDU | Protocol Data Unit | Đơn vị dữ liệu tại một layer protocol/stack |
| Signal | Tín hiệu logic | Giá trị có semantic như speed/temperature được pack trong PDU/frame |
| E2E | End-to-End protection | Counter/data ID/CRC và rule giúp receiver phát hiện corruption/repetition/loss/order error theo profile |
| CRC | Cyclic Redundancy Check | Mã kiểm tra giúp phát hiện lỗi dữ liệu; không tự xác thực danh tính sender |
| QoS | Quality of Service | Phân loại/ưu tiên traffic và quản lý tài nguyên network |
| VLAN | Virtual LAN | Phân vùng logic traffic trên switched Ethernet |
| IDS | Intrusion Detection System | Phát hiện hành vi/sự kiện nghi ngờ và tạo alert/log |

## 5. Phần mềm và timing

| Viết tắt/thuật ngữ | Tên đầy đủ | Hiểu ngắn gọn |
|---|---|---|
| OS | Operating System | Quản lý execution/resource; khái niệm rộng |
| RTOS | Real-Time Operating System | OS ưu tiên timing xác định, task/interrupt và deadline |
| POSIX | Portable Operating System Interface | Chuẩn API hệ điều hành được Adaptive dựa vào cho execution environment |
| Task | Tác vụ | Đơn vị execution do OS/RTOS schedule |
| ISR | Interrupt Service Routine | Code phản ứng với interrupt hardware, thường ngắn và ưu tiên cao |
| WCET | Worst-Case Execution Time | Thời gian thực thi tệ nhất theo model/assumption xác định |
| Jitter | Dao động thời điểm | Sai lệch của period/start/latency so với giá trị kỳ vọng |
| Middleware | Phần mềm trung gian | Communication, diagnostics, storage, service và abstraction dùng chung |
| Boot ROM | Mã khởi động trong ROM | Stage đầu tiên sau reset, thường tạo root cho boot chain |
| Bootloader | Bộ nạp khởi động | Xác thực/chọn/nạp image và hỗ trợ programming/recovery |
| BSP | Board Support Package | Driver/init hỗ trợ board/hardware cụ thể cho OS/platform |
| IPC | Inter-Process Communication | Giao tiếp giữa process/partition |
| DMA | Direct Memory Access | Hardware chuyển dữ liệu không cần CPU copy từng phần tử |
| Zero-copy | Không sao chép payload | Chia sẻ/trao ownership buffer để giảm copy cho dữ liệu lớn |

## 6. AUTOSAR

| Viết tắt | Tên đầy đủ | Hiểu ngắn gọn |
|---|---|---|
| AUTOSAR | AUTomotive Open System ARchitecture | Hệ tiêu chuẩn kiến trúc, interface, data model và methodology automotive software |
| CP | Classic Platform | Platform chủ yếu cho MCU, cấu hình tĩnh và hard real-time ECU |
| AP | Adaptive Platform | Platform cho HPC/process/service trên POSIX environment |
| ASW | Application Software | Logic chức năng/application phía trên platform |
| SW-C | Software Component | Component application trong AUTOSAR Classic |
| Runnable | Runnable Entity | Đơn vị code của SW-C được event/task kích hoạt |
| RTE | Runtime Environment | Interface/abstraction giữa Classic application SW-C và BSW/communication |
| BSW | Basic Software | OS, communication, memory, diagnostics, service và abstraction/driver của Classic |
| MCAL | Microcontroller Abstraction Layer | Driver chuẩn hóa truy cập peripheral MCU |
| CDD | Complex Device Driver | Driver/component cho hardware hoặc behavior đặc thù ngoài abstraction chuẩn |
| ARA | AUTOSAR Runtime for Adaptive Applications | Nhóm API mà Adaptive Application sử dụng |
| Functional Cluster | Cụm chức năng Adaptive | Nhóm trách nhiệm platform như Execution, Communication, State, Health, Update |
| ara::com | Adaptive Communication Management API | API/model communication service-oriented của Adaptive |
| ICC | Implementation Conformance Class | Mức granularity/ràng buộc triển khai BSW Classic |
| ICC1 | ICC level 1 | BSW black-box cluster lộ software-component/network interface phù hợp |
| ICC2 | ICC level 2 | Cluster gom 2..N module ICC3 liên quan logic, lộ subset interface |
| ICC3 | ICC level 3 | Conformance ở mức từng BSW module |
| Com | AUTOSAR COM | Pack/unpack signal và quản lý I-PDU ở communication service |
| PduR | PDU Router | Route PDU giữa upper/lower communication modules |
| CanIf | CAN Interface | Abstraction/interface giữa upper CAN stack và CAN Driver |
| CanTp | CAN Transport Protocol | Segmentation/reassembly payload dài trên CAN, thường cho UDS |
| ComM | Communication Manager | Điều phối communication mode theo user/network state |
| EcuM | ECU State Manager | Điều phối các phase/state ECU theo Classic architecture |
| BswM | Basic Software Mode Manager | Thực thi rule/action để điều phối mode BSW |

## 7. Diagnostics, update, safety và security

| Viết tắt/thuật ngữ | Tên đầy đủ | Hiểu ngắn gọn |
|---|---|---|
| UDS | Unified Diagnostic Services | Tập diagnostic service theo ISO 14229 |
| DoIP | Diagnostics over Internet Protocol | Vận chuyển diagnostics trên IP/Ethernet theo ISO 13400 |
| DTC | Diagnostic Trouble Code | Mã lỗi chẩn đoán cùng status/dữ liệu liên quan |
| Dcm | Diagnostic Communication Manager | AUTOSAR Classic module xử lý diagnostic request/session/service |
| Dem | Diagnostic Event Manager | Module quản lý event, status và DTC data |
| FiM | Function Inhibition Manager | Inhibit/cho phép function theo event/condition chẩn đoán |
| NvM | NVRAM Manager | Quản lý logical non-volatile data block |
| OTA | Over-the-Air update | Phân phối/cài software từ xa qua connectivity |
| A/B update | Cập nhật hai slot | Ghi image mới vào inactive slot, trial rồi commit/rollback |
| Anti-rollback | Chống hạ phiên bản | Ngăn chạy bản cũ không được phép, đặc biệt bản có lỗ hổng |
| HARA | Hazard Analysis and Risk Assessment | Phân tích hazard/risk trong functional safety lifecycle |
| ASIL | Automotive Safety Integrity Level | Mức integrity safety theo ISO 26262 dựa trên phân loại hazard |
| TARA | Threat Analysis and Risk Assessment | Phân tích threat scenario và cybersecurity risk |
| Fail-silent | Im lặng khi lỗi | Thành phần ngừng đưa output sai ra biên theo assumption cụ thể |
| Fail-safe | Về trạng thái an toàn | Chuyển tới trạng thái an toàn đối với hazard/condition đã định nghĩa |
| Fail-operational | Tiếp tục vận hành khi lỗi | Duy trì function cần thiết sau fault set đã giả định |
| Safe state | Trạng thái an toàn | Trạng thái giảm risk cho hazard cụ thể; không phải luôn là “tắt hết” |
| Degraded mode | Chế độ suy giảm | Giữ một phần function với giới hạn sau lỗi |
| FTTI | Fault-Tolerant Time Interval | Khoảng thời gian tối đa từ fault đến khi hazard cần được ngăn/chặn theo analysis |
| Safety case | Hồ sơ lập luận safety | Lập luận có cấu trúc kèm evidence rằng safety requirement được đáp ứng |

## 8. Cách học thuật ngữ

Không học thuộc bảng theo thứ tự. Với mỗi từ, tự đặt nó vào một câu hoàn chỉnh, ví dụ:

> “SW-C đọc brake request qua RTE; BSW nhận PDU từ CAN stack; nếu maximum age bị vượt, application chuyển degraded behavior và Dem ghi event.”

Nếu không kể được ai làm gì, hãy quay lại bài giải thích khái niệm thay vì chỉ ghi nhớ chữ viết tắt.
