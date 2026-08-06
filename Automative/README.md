# Embedded Automotive cho người mới bắt đầu

Bộ tài liệu giải thích kiến trúc điện/điện tử trên ô tô theo một mạch liên tục:

**chức năng xe → ECU và mạng → phần cứng/phần mềm → AUTOSAR → diagnostics/update → safety/security → thiết kế hoàn chỉnh**.

Hãy bắt đầu tại **[Lộ trình nhập môn](INDEX.md)**. Trang đó có thứ tự đọc, ví dụ xuyên suốt, mốc tự kiểm tra và liên kết tới toàn bộ 5 phần.

## Cấu trúc thư mục

```text
Automative/
├── README.md                         # Trang bắt đầu ngắn gọn
├── INDEX.md                          # Lộ trình đọc chính
└── docs/
    ├── part-1-vehicle-architecture/  # Bài 01–03: kiến trúc toàn xe
    ├── part-2-ecu-foundations/       # Bài 04–06: mạng, hardware, software ECU
    ├── part-3-autosar/               # Bài 07–09: Classic, ICC, Adaptive
    ├── part-4-lifecycle-safety/      # Bài 10–11: diagnostics, update, safety, security
    ├── part-5-practical-design/      # Bài 12–13: ví dụ EV và checklist
    └── appendices/                   # Thuật ngữ và nguồn tham khảo
```

## Quy ước đọc sơ đồ

- Khối chữ nhật biểu diễn thành phần, chức năng hoặc ECU tùy ngữ cảnh của bài.
- Mũi tên biểu diễn luồng dữ liệu, lệnh điều khiển hoặc quan hệ phụ thuộc; nhãn trên mũi tên cho biết ý nghĩa cụ thể.
- Đường hai chiều biểu diễn hai phía đều có thể trao đổi, không có nghĩa dữ liệu luôn truyền đồng thời.
- `subgraph` gom các khối nằm trong cùng một biên, ví dụ cùng ECU hoặc cùng vùng mạng.
- Mỗi sơ đồ có đoạn **Cách đọc sơ đồ** ngay bên dưới. Đọc đoạn đó trước khi cố ghi nhớ tên khối.

Sơ đồ dùng Mermaid và có thể hiển thị trên GitHub, GitLab hoặc VS Code với extension hỗ trợ Mermaid.

## Phạm vi và thuật ngữ

- “ECU” được dùng theo nghĩa rộng: từ node LIN nhỏ, ECU dùng MCU, domain/zone controller đến high-performance computer.
- AUTOSAR Classic và Adaptive là hai platform có mục tiêu khác nhau; Adaptive không phải “phiên bản mới thay thế Classic”.
- ICC1/ICC2/ICC3 là mức đóng gói/tuân thủ implementation BSW, không phải giao thức, layer, cấp ASIL hay phiên bản AUTOSAR.
- Nội dung là tài liệu học kiến trúc, không thay thế specification chính thức hoặc hồ sơ safety/security của dự án thực tế.
