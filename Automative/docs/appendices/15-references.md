# Phụ lục B — Tài liệu tham khảo và cách học sâu

[← Lộ trình chính](../../INDEX.md) · [Thuật ngữ](14-glossary.md)

## 1. Cách dùng nguồn

Bộ tài liệu này giải thích mô hình tư duy. Khi làm dự án, hãy khóa **release/baseline** và đọc specification/tiêu chuẩn chính thức tương ứng. Không trộn requirement từ nhiều release chỉ vì tên module giống nhau.

Thứ tự đọc đề xuất:

1. Đọc trang overview để hiểu scope và vocabulary.
2. Đọc architecture/explanation document trước specification module.
3. Chọn đúng release baseline của dự án.
4. Đọc requirement liên quan use case cụ thể và trace vào design/test.
5. Kiểm tra amendment/corrigendum, vendor extension và assumption của tool/stack.

## 2. AUTOSAR chính thức

> Baseline tham khảo khi cập nhật tài liệu: AUTOSAR R25-11. Dự án thực tế phải dùng release do dự án phê duyệt.

1. [AUTOSAR Standards Overview](https://www.autosar.org/standards)
2. [AUTOSAR Classic Platform](https://www.autosar.org/standards/classic-platform/)
3. [AUTOSAR Adaptive Platform](https://www.autosar.org/standards/adaptive-platform/)
4. [AUTOSAR Foundation](https://www.autosar.org/standards/foundation)
5. [AUTOSAR Document Search](https://www.autosar.org/search/)
6. [AUTOSAR CP R25-11 — Layered Software Architecture](https://www.autosar.org/fileadmin/standards/R25-11/CP/AUTOSAR_CP_EXP_LayeredSoftwareArchitecture.pdf)
7. [AUTOSAR AP R25-11 — Explanation of Adaptive Platform Software Architecture](https://www.autosar.org/fileadmin/standards/R25-11/AP/AUTOSAR_AP_EXP_SWArchitecture.pdf)
8. [AUTOSAR FO R24-11 — Glossary](https://www.autosar.org/fileadmin/standards/R24-11/FO/AUTOSAR_FO_TR_Glossary.pdf)
9. [AUTOSAR CP R24-11 — Software Cluster Design and Integration Guideline](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_EXP_SwClusterDesignAndIntegrationGuideline.pdf)

Glossary chính thức là nguồn nên kiểm tra các thuật ngữ ICC1/ICC2/ICC3. Các ví dụ/đánh giá trade-off trong bộ tài liệu là diễn giải kiến trúc, không thay definition và conformance requirement chính thức.

## 3. Tiêu chuẩn liên quan

> Phần lớn tiêu chuẩn có bản quyền. Danh sách dưới đây giúp xác định đúng phạm vi cần mua/tra cứu; không thay nội dung tiêu chuẩn.

| Tiêu chuẩn | Phạm vi liên quan |
|---|---|
| ISO 26262 | Functional safety cho road vehicle E/E systems |
| ISO/SAE 21434 | Cybersecurity engineering trong vòng đời automotive |
| ISO 14229 | Unified Diagnostic Services (UDS) |
| ISO 13400 | Diagnostics over Internet Protocol (DoIP) |
| ISO 11898 | Controller Area Network (CAN) |
| ISO 17987 | Local Interconnect Network (LIN) |
| ISO 24089 | Software update engineering |
| SAE J1939 | Higher-layer communication cho heavy-duty vehicle |
| IEEE 802.1AS | Timing and synchronization cho time-sensitive applications |

Ngoài tiêu chuẩn, dự án còn phụ thuộc OEM specification, supplier safety/security manual, MCU/SoC reference manual, transceiver/PMIC datasheet và tool qualification/validation evidence.

## 4. Map bài học sang nguồn sâu

| Khi muốn học sâu | Bắt đầu từ |
|---|---|
| Classic layer/RTE/BSW | AUTOSAR Classic overview + Layered Software Architecture |
| Adaptive functional cluster | Adaptive overview + AP Software Architecture |
| ICC/conformance boundary | AUTOSAR Glossary + Software Cluster guideline đúng release |
| CAN/LIN/UDS/DoIP | ISO tương ứng + OEM communication/diagnostic specification |
| Functional safety | ISO 26262 + item-specific safety plan/concept/manual |
| Cybersecurity | ISO/SAE 21434 + organization CSMS/process và TARA artifact |
| Software update | ISO 24089 + backend/vehicle/ECU update architecture |

## 5. Giới hạn sử dụng

- Tài liệu là kiến trúc tham khảo và nội dung giáo dục, không thay specification hoặc compliance evidence.
- AUTOSAR material có điều khoản bản quyền/IP; cần kiểm tra quyền sử dụng khi khai thác thương mại.
- Safety/security conclusion không thể suy ra chỉ từ một block diagram hoặc danh sách mechanism.
- Con số timing, bandwidth, ASIL, cryptographic algorithm và update policy phải đến từ requirement/threat/hazard analysis của dự án cụ thể.
