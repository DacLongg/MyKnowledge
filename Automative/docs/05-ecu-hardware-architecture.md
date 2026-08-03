# 05. Kiến trúc phần cứng ECU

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
