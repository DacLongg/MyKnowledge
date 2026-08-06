# 05. Kiến trúc phần cứng ECU

> Bài này theo năng lượng và dữ liệu qua một ECU: nguồn xe → bảo vệ/PMIC → MCU/SoC → communication/I/O → actuator.

[← Bài 04](04-in-vehicle-networks.md) · [Tổng quan Phần 2](README.md) · [Bài 06 →](06-ecu-software-architecture.md)

## Bạn sẽ hiểu gì?

- Sáu nhóm chính của ECU: power, compute, memory, sensing I/O, communication và output driver.
- MCU khác MPU/SoC theo workload và hệ thống bộ nhớ/runtime.
- Controller, transceiver và driver công suất giữ trách nhiệm khác nhau.
- Safety/security mechanism phần cứng hỗ trợ gì và không tự bảo đảm điều gì.

## 1. Sơ đồ khối tổng quát

```mermaid
flowchart LR
    BAT[12/24/48 V Supply] --> PROT[Protection<br/>TVS, reverse polarity, surge]
    PROT --> PMIC[PMIC / SBC]
    PMIC --> MCU[MCU / SoC]
    PMIC --> MEM[Flash / RAM / EEPROM]
    SENS[Sensors] --> AFE[Analog Front End]
    AFE --> MCU
    MCU --> DRV[High/Low-side / Motor Driver]
    DRV --> ACT[Actuators]
    MCU <--> TRX[CAN/LIN/Ethernet Transceiver]
    TRX <--> NET[Vehicle Network]
    WDG[External Watchdog] --> MCU
    HSM[HSM / Secure Element] <--> MCU
```

**Cách đọc sơ đồ:** bắt đầu ở bên trái trên với nguồn xe. Điện áp phải qua protection và PMIC trước khi cấp các rail phù hợp cho compute/memory. Nhánh dưới là data path: sensor → analog front end → MCU → output driver → actuator. Nhánh communication đi hai chiều qua transceiver tới network. Watchdog giám sát khả năng sống; HSM bảo vệ thao tác/key nhạy cảm.

**Hai luồng không nên nhầm:** đường nguồn cung cấp năng lượng; đường signal/data mang thông tin. Một block có thể tham gia cả hai nhưng requirement khác nhau.

## 2. Khối nguồn và bảo vệ

ECU ô tô phải chịu:

- Reverse battery.
- Cold crank và điện áp thấp.
- Load dump và transient.
- Jump start/overvoltage.
- ESD và EMC disturbance.
- Sleep current requirement.

Kiến trúc nguồn nên có:

- Input protection và filtering.
- Buck/LDO theo power domain.
- PMIC hoặc System Basis Chip.
- Voltage supervisor, reset và watchdog.
- Controlled shutdown để ghi NVM an toàn.
- Wake input từ ignition, CAN/LIN, RTC hoặc local sensor.

## 3. MCU, MPU và SoC

### MCU

Phù hợp với ECU điều khiển thời gian thực:

- Flash và SRAM tích hợp.
- Timer/PWM/ADC/CAN/LIN.
- Lockstep cores, ECC, safety monitor trên dòng safety MCU.
- Chạy bare-metal hoặc RTOS/AUTOSAR Classic.

### MPU/SoC

Phù hợp với ADAS, cockpit và HPC:

- CPU đa nhân, GPU/NPU/ISP.
- External DDR và storage.
- MMU, virtualization và high-speed Ethernet.
- Chạy Linux/QNX/Adaptive AUTOSAR/hypervisor.

### Kiến trúc kết hợp

```mermaid
flowchart LR
    SOC[Main SoC<br/>Linux/AP/ADAS] <-->|SPI/Ethernet/PCIe| SM[Safety MCU]
    SM --> SAFEIO[Safety I/O]
    SM --> WDG[Watchdog / Reset Control]
    SOC --> HPCIO[High-bandwidth I/O]
```

**Cách đọc sơ đồ:** SoC xử lý workload lớn, safety MCU giữ I/O quan trọng và quyền giám sát power/reset/watchdog. Link giữa hai compute có thể là SPI, Ethernet hoặc PCIe tùy bandwidth/latency. Đường chấm từ safety concept thường là giám sát độc lập; sơ đồ không tự chứng minh safety MCU đủ độc lập về nguồn, clock và failure mode.

Safety MCU có thể giám sát SoC, quản lý power/reset và giữ chức năng tối thiểu khi SoC lỗi.

## 4. Bộ nhớ

| Loại | Dùng cho | Lưu ý |
|---|---|---|
| Internal Flash | bootloader, code | ECC, bank swap, write endurance |
| External NOR | boot image, recovery | execute-in-place tùy nền tảng |
| eMMC/UFS | OS, application, logs | A/B partition, wear management |
| EEPROM/Data Flash | calibration, counters | NvM strategy, power-loss safety |
| DDR | runtime data | ECC, training, retention |

## 5. Input/output interface

- Analog: voltage/current/temperature/pressure.
- Digital input: switch, hall sensor, wake line.
- PWM capture/output.
- SENT, PSI5, SPI sensor.
- High-side/low-side driver.
- H-bridge hoặc three-phase gate driver.
- Resolver/encoder interface.

Mỗi I/O cần định nghĩa electrical range, filtering, diagnostic coverage, short/open detection và safe state.

Ví dụ wheel-speed input không chỉ có “giá trị tốc độ”. Hardware interface specification còn phải nêu voltage/current, threshold, sampling, tolerance, lỗi hở/chập, EMC filter, startup state và phản ứng khi input invalid.

## 6. Communication hardware

- CAN/CAN FD transceiver với wake-up/selective wake nếu cần.
- LIN transceiver hoặc SBC tích hợp.
- Ethernet PHY T1 và switch.
- SerDes cho camera/display.
- Isolation cho HV domain khi cần.

## 7. Hardware safety mechanisms

- Lockstep CPU và core comparison.
- SRAM/Flash/DDR ECC.
- Clock monitor.
- Voltage monitor.
- Window watchdog.
- Built-in self-test.
- Redundant sensor channels.
- Independent shutdown path.
- Safe-state actuator control.

## 8. Hardware security mechanisms

- Hardware root of trust.
- Secure boot ROM.
- HSM/secure element.
- Protected key storage.
- Debug authentication và lifecycle state.
- TRNG và crypto accelerator.
- Anti-rollback monotonic counter.

## 9. Hardware design outputs

- Block diagram và power tree.
- I/O allocation.
- Memory map.
- Clock/reset architecture.
- Communication topology.
- Safety mechanism map.
- Security boundary diagram.
- Thermal/power budget.
- FMEA/FM(E)DA input.

## 10. Theo một tín hiệu qua ESC ECU

### Đường vào từ mạng

1. CAN differential signal đến chân connector.
2. Protection/filter bảo vệ trước transient/ESD.
3. CAN transceiver đổi physical signal thành logic RX/TX.
4. CAN controller trong MCU nhận frame, kiểm CRC/protocol và báo interrupt/DMA.
5. Software đọc buffer, unpack signal và kiểm tra E2E/freshness.

### Đường ra actuator

1. Control application tính target van/motor.
2. MCU xuất PWM/SPI/control signal mức logic.
3. Gate/high-side/low-side driver cung cấp dòng/áp cần thiết.
4. Current/position/pressure feedback quay lại ADC/input để đóng vòng điều khiển.
5. Hardware protection có thể cưỡng bức safe output nếu phát hiện lỗi nghiêm trọng.

Điều quan trọng: MCU thường **ra lệnh** cho driver, không trực tiếp cấp công suất cho actuator.

## 11. Kiểm tra nhanh

1. PMIC/SBC làm gì ngoài hạ điện áp?
2. CAN controller và CAN transceiver khác nhau ở digital protocol và physical layer thế nào?
3. Vì sao SoC thường cần external DDR còn MCU nhỏ có SRAM tích hợp?
4. HSM có tự làm toàn bộ ECU “secure” không?

## 12. Tóm tắt và nối sang bài sau

- Power/protection là nền móng: compute đúng nhưng reset sai hoặc nguồn không chịu transient thì ECU vẫn thất bại.
- MCU/SoC chạy code; transceiver nối physical network; output driver cấp công suất; sensor feedback đóng vòng.
- Safety và security mechanism phải gắn với requirement, diagnostic coverage, independence và reaction cụ thể.

Phần cứng mới chỉ cho biết code **có thể** chạy ở đâu. Bài 06 giải thích code boot và vận hành thế nào: [Kiến trúc phần mềm ECU](06-ecu-software-architecture.md).
