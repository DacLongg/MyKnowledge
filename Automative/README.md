# Bộ tài liệu kiến trúc hệ thống ECU trên ô tô

> Tài liệu định hướng kiến trúc E/E, phần cứng ECU, mạng truyền thông, AUTOSAR Classic/Adaptive, chẩn đoán, cập nhật phần mềm, an toàn và bảo mật.

## Mục tiêu

Bộ tài liệu này giúp người đọc:

- Nhìn được kiến trúc tổng thể của các ECU trong một chiếc ô tô hiện đại.
- Hiểu cách phân chia ECU theo **domain**, **zone** và **centralized computing**.
- Phân biệt kiến trúc phần cứng, phần mềm và mạng truyền thông của ECU.
- Hiểu AUTOSAR Classic, AUTOSAR Adaptive và mô hình kết hợp hai nền tảng.
- Hiểu đúng **ICC1, ICC2, ICC3** trong AUTOSAR Classic.
- Có một kiến trúc tham chiếu để bắt đầu thiết kế hoặc nghiên cứu dự án ECU.

## Bản đồ tài liệu

| Thứ tự | Tài liệu | Nội dung chính |
|---:|---|---|
| 01 | [Kiến trúc E/E toàn xe](docs/01-vehicle-ee-architecture.md) | Cây chức năng, ECU, gateway, backbone |
| 02 | [Kiến trúc ECU theo domain](docs/02-domain-ecu-architecture.md) | Powertrain, chassis, body, ADAS, IVI, telematics |
| 03 | [Domain, zonal và centralized](docs/03-domain-zonal-centralized.md) | Quá trình tiến hóa kiến trúc E/E |
| 04 | [Mạng truyền thông trong xe](docs/04-in-vehicle-networks.md) | CAN, LIN, FlexRay, Ethernet, gateway |
| 05 | [Kiến trúc phần cứng ECU](docs/05-ecu-hardware-architecture.md) | Nguồn, MCU/SoC, bộ nhớ, transceiver, driver |
| 06 | [Kiến trúc phần mềm ECU](docs/06-ecu-software-architecture.md) | Boot, OS, driver, middleware, application |
| 07 | [AUTOSAR Classic](docs/07-autosar-classic.md) | ASW, RTE, BSW, MCAL, communication stack |
| 08 | [AUTOSAR ICC1/ICC2/ICC3](docs/08-autosar-icc1-icc2-icc3.md) | Ba mức tuân thủ triển khai BSW |
| 09 | [AUTOSAR Adaptive và kiến trúc hỗn hợp](docs/09-autosar-adaptive-mixed.md) | ARA, functional cluster, POSIX, CP–AP |
| 10 | [Diagnostics, bootloader và OTA](docs/10-diagnostics-bootloader-ota.md) | UDS, DoIP, flashing, A/B update |
| 11 | [Functional safety và cybersecurity](docs/11-safety-cybersecurity.md) | ISO 26262, ISO/SAE 21434, safety/security mechanisms |
| 12 | [Kiến trúc tham chiếu xe điện](docs/12-reference-ev-architecture.md) | Ví dụ end-to-end cho một EV hiện đại |
| 13 | [Checklist thiết kế ECU](docs/13-design-checklist.md) | Các quyết định kiến trúc và review gate |
| 14 | [Thuật ngữ](docs/14-glossary.md) | Danh mục thuật ngữ viết tắt |
| 15 | [Tài liệu tham khảo](docs/15-references.md) | Nguồn AUTOSAR và tiêu chuẩn liên quan |

## Sơ đồ tổng quan

```mermaid
flowchart TB
    Cloud[Cloud / Backend] <-->|4G/5G, Wi-Fi| TBOX[T-Box / Telematics]
    TBOX <-->|Automotive Ethernet| CGW[Central Gateway / Vehicle Computer]

    CGW <-->|CAN FD| PWR[Powertrain Domain]
    CGW <-->|CAN FD| CHA[Chassis Domain]
    CGW <-->|Ethernet| ADAS[ADAS Domain]
    CGW <-->|Ethernet| IVI[Infotainment Domain]
    CGW <-->|CAN FD / Ethernet| BODY[Body / Zone Controllers]

    PWR --> ECM[ECM / VCU / BMS / Inverter]
    CHA --> ESC[ABS / ESC / EPS / Brake]
    ADAS --> SEN[Camera / Radar / LiDAR / Ultrasonic]
    IVI --> HMI[Cluster / Head Unit / HUD / Audio]
    BODY --> IO[Door / Seat / HVAC / Light / Wiper]
```

## Cách sử dụng

1. Đọc tài liệu 01–03 để nắm kiến trúc toàn xe.
2. Đọc tài liệu 04–06 để hiểu nền tảng ECU.
3. Đọc tài liệu 07–09 nếu làm dự án AUTOSAR.
4. Đọc tài liệu 10–11 trước khi thiết kế bootloader, diagnostics, OTA, safety hoặc security.
5. Dùng tài liệu 12–13 làm mẫu thiết kế và checklist review.

## Quy ước

- Các sơ đồ sử dụng **Mermaid** và hiển thị trực tiếp trên GitHub, GitLab hoặc VS Code có extension Mermaid.
- “ECU” trong tài liệu có thể là ECU MCU nhỏ, domain controller hoặc high-performance computer.
- ICC1/ICC2/ICC3 là **Implementation Conformance Class**, không phải chuẩn truyền thông và không phải ba phiên bản AUTOSAR.
