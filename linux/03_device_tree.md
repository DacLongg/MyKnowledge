# 3. Device Tree trong Embedded Linux

## 3.1. Device Tree là gì?

Device Tree là cấu trúc dữ liệu mô tả phần cứng. Nó cho kernel biết:

- Thiết bị nào tồn tại.
- Địa chỉ thanh ghi.
- Interrupt.
- Clock, reset, GPIO, regulator.
- Quan hệ giữa các thiết bị.
- Thiết bị được bật hay tắt.

Device Tree không phải code thực thi và không chứa driver.

```text
Device Tree = mô tả phần cứng
Driver      = code điều khiển phần cứng
Kernel      = ghép device với driver
```

## 3.2. Vì sao cần Device Tree?

Nhiều peripheral tích hợp trong SoC không tự enumerate như PCIe hoặc USB.

Kernel không thể tự đoán:

- UART nằm ở địa chỉ nào.
- MMC dùng clock nào.
- Ethernet PHY ở địa chỉ MDIO nào.
- GPIO nào reset thiết bị.
- Board dùng eMMC hay SD.

Device Tree tách cấu hình board khỏi source driver, giúp tái sử dụng kernel và driver trên nhiều board.

## 3.3. Vòng đời Device Tree

```mermaid
flowchart TD
    A[SoC .dtsi] --> C[Board .dts]
    B[Binding .yaml] --> D[Validation]
    C --> E[DTC compiler]
    E --> F[board.dtb]
    F --> G[Bootloader nạp và sửa DTB]
    G --> H[Kernel early scan]
    H --> I[unflatten_device_tree]
    I --> J[Live Device Tree]
    J --> K[Tạo Linux device]
    K --> L[Match compatible]
    L --> M[Driver probe]
```

## 3.4. Các loại file

### `.dts`

Mô tả board cụ thể.

### `.dtsi`

File include dùng chung, thường mô tả SoC hoặc họ board.

### `.dtb`

Dạng binary do `dtc` tạo ra.

### `.yaml`

Binding schema để kiểm tra node và property.

Ví dụ bố trí:

```text
arch/arm64/boot/dts/vendor/soc.dtsi
arch/arm64/boot/dts/vendor/board.dts
Documentation/devicetree/bindings/serial/vendor,uart.yaml
```

## 3.5. Biên dịch và giải ngược

```bash
dtc -I dts -O dtb -o board.dtb board.dts
dtc -I dtb -O dts -o extracted.dts board.dtb
```

Trong kernel tree:

```bash
make dtbs
make dtbs_check
```

## 3.6. Cấu trúc cây

```text
/
├── cpus
├── memory@40000000
├── chosen
├── aliases
├── reserved-memory
└── soc
    ├── interrupt-controller@...
    ├── clock-controller@...
    ├── serial@10000000
    ├── i2c@10010000
    │   └── sensor@48
    └── spi@10020000
        └── flash@0
```

Node:

```dts
serial@10000000 {
    compatible = "vendor,my-uart";
    reg = <0x10000000 0x1000>;
    interrupts = <32>;
    status = "okay";
};
```

## 3.7. Node name, unit address và label

```dts
uart0: serial@10000000 {
};
```

- `uart0`: label trong source.
- `serial`: node name.
- `10000000`: unit address.

Label dùng để tham chiếu:

```dts
&uart0 {
    status = "okay";
};
```

Sau khi compile, tham chiếu thường được chuyển thành phandle.

## 3.8. Property

### String

```dts
status = "okay";
```

### String list

```dts
compatible = "vendor,uart-v2", "vendor,uart";
```

### Cell 32-bit

```dts
clock-frequency = <24000000>;
```

### Byte array

```dts
mac-address = [00 11 22 33 44 55];
```

### Boolean

```dts
dma-coherent;
```

## 3.9. `compatible`

Property quan trọng nhất để match driver.

```dts
compatible = "vendor,soc-v2-uart",
             "vendor,soc-uart",
             "ns16550a";
```

Từ cụ thể đến tổng quát.

Driver:

```c
static const struct of_device_id my_match[] = {
    { .compatible = "vendor,soc-v2-uart", .data = &v2_data },
    { .compatible = "vendor,soc-uart",    .data = &v1_data },
    { }
};
```

Luồng:

```text
DT node compatible
  → driver of_match_table
  → khớp
  → probe()
```

## 3.10. `status`

```dts
status = "okay";
status = "disabled";
status = "reserved";
status = "fail";
```

SoC `.dtsi` thường để peripheral disabled, board `.dts` bật thiết bị cần dùng.

```dts
&uart0 {
    pinctrl-0 = <&uart0_pins>;
    status = "okay";
};
```

## 3.11. `#address-cells`, `#size-cells` và `reg`

Quy tắc `reg` do node cha định nghĩa.

```dts
soc {
    #address-cells = <1>;
    #size-cells = <1>;

    uart@10000000 {
        reg = <0x10000000 0x1000>;
    };
};
```

Ý nghĩa:

```text
address = 0x10000000
size    = 0x1000
```

Với địa chỉ 64-bit:

```dts
#address-cells = <2>;
#size-cells = <2>;

reg = <0x0 0x40000000 0x0 0x1000>;
```

## 3.12. `reg` phụ thuộc loại bus

### MMIO

```dts
reg = <0x10000000 0x1000>;
```

### I2C

```dts
sensor@48 {
    reg = <0x48>;
};
```

### SPI

```dts
flash@0 {
    reg = <0>;
};
```

I2C `reg` là slave address; SPI `reg` thường là chip select.

## 3.13. `ranges`

Dùng dịch địa chỉ bus con sang bus cha.

```dts
soc {
    #address-cells = <1>;
    #size-cells = <1>;
    ranges = <0x00000000 0xe0000000 0x00100000>;

    uart@4600 {
        reg = <0x4600 0x100>;
    };
};
```

CPU address:

```text
0xe0000000 + 0x4600 = 0xe0004600
```

## 3.14. Phandle

Cho phép node tham chiếu node khác.

```dts
clk: clock-controller@20000000 {
    #clock-cells = <1>;
};

uart@10000000 {
    clocks = <&clk 5>;
};
```

Sau compile có thể thành:

```text
clock node phandle = 1
clocks = <1 5>
```

## 3.15. Provider–consumer

Provider:

- Clock controller.
- Reset controller.
- GPIO controller.
- Interrupt controller.
- Regulator.
- DMA controller.
- PHY.
- Power domain.

Consumer:

- UART.
- MMC.
- Ethernet.
- USB.
- Camera.
- Display.

Ví dụ:

```dts
uart0: serial@10000000 {
    clocks = <&cru 12>;
    resets = <&rst 4>;
    power-domains = <&power 2>;
    pinctrl-0 = <&uart0_pins>;
};
```

## 3.16. `#*-cells`

Provider quy định số argument sau phandle.

```dts
gpio1: gpio-controller@30000000 {
    gpio-controller;
    #gpio-cells = <2>;
};

reset-gpios = <&gpio1 7 GPIO_ACTIVE_LOW>;
```

Giải mã:

```text
&gpio1          → provider
7               → pin number
GPIO_ACTIVE_LOW → flags
```

Các property tương tự:

```text
#clock-cells
#reset-cells
#gpio-cells
#interrupt-cells
#dma-cells
#phy-cells
#power-domain-cells
```

## 3.17. Interrupt

```dts
gic: interrupt-controller@8000000 {
    interrupt-controller;
    #interrupt-cells = <3>;
};

uart0: serial@10000000 {
    interrupt-parent = <&gic>;
    interrupts = <0 32 4>;
};
```

Ý nghĩa từng cell phụ thuộc binding của interrupt controller.

Luồng:

```text
UART interrupts
  → interrupt-parent
  → đọc #interrupt-cells
  → map sang Linux IRQ
  → driver request_irq()
```

## 3.18. Các node đặc biệt

### `/chosen`

```dts
chosen {
    stdout-path = "serial0:115200n8";
    bootargs = "console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait";
};
```

### `/aliases`

```dts
aliases {
    serial0 = &uart0;
    ethernet0 = &gmac0;
};
```

### `/memory`

```dts
memory@40000000 {
    device_type = "memory";
    reg = <0x0 0x40000000 0x0 0x40000000>;
};
```

### `/reserved-memory`

Dành cho firmware, DSP, OP-TEE, framebuffer, DMA hoặc shared memory.

```dts
reserved-memory {
    #address-cells = <2>;
    #size-cells = <2>;
    ranges;

    secure@70000000 {
        reg = <0x0 0x70000000 0x0 0x01000000>;
        no-map;
    };
};
```

## 3.19. Bootloader xử lý DTB

Bootloader có thể:

1. Chọn DTB theo board ID.
2. Nạp DTB vào RAM.
3. Kiểm tra FDT header.
4. Sửa `/chosen/bootargs`.
5. Sửa `/memory` theo RAM thực tế.
6. Sửa MAC address và serial number.
7. Tạo reserved-memory.
8. Áp dụng overlay.
9. Truyền địa chỉ DTB cho kernel.

U-Boot:

```bash
fdt addr ${fdt_addr_r}
fdt print /
fdt print /chosen
fdt set /chosen bootargs "${bootargs}"
```

## 3.20. Kernel tiếp nhận DTB

### Early scan

Kernel đọc trực tiếp flattened DTB để lấy:

- Root compatible.
- Address/size cells.
- `/chosen`.
- `/memory`.
- `/reserved-memory`.

### `unflatten_device_tree()`

Chuyển binary DTB thành:

```c
struct device_node;
struct property;
```

Tạo quan hệ parent/child/sibling và live tree trong RAM.

## 3.21. Từ node đến Linux device

Không phải mọi node đều thành `platform_device`.

### Platform device

Thiết bị MMIO dưới root hoặc `simple-bus` thường thành `platform_device`.

### I2C

```text
I2C controller platform_device
  → driver probe
  → đăng ký i2c_adapter
  → tạo i2c_client cho node con
```

### SPI

```text
SPI controller platform_device
  → driver probe
  → đăng ký spi_controller
  → tạo spi_device cho node con
```

## 3.22. Driver matching và `probe()`

```c
static struct platform_driver my_driver = {
    .probe = my_probe,
    .driver = {
        .name = "my-device",
        .of_match_table = my_match,
    },
};
```

Luồng:

```text
DT node
  → Linux device
  → driver đăng ký
  → compatible match
  → probe()
```

## 3.23. Driver lấy tài nguyên

| Device Tree | Kernel API |
|---|---|
| `reg` | `devm_platform_ioremap_resource()` |
| `interrupts` | `platform_get_irq()` |
| `clocks` | `devm_clk_get()` |
| `resets` | `devm_reset_control_get()` |
| GPIO | `devm_gpiod_get()` |
| regulator | `devm_regulator_get()` |
| PHY | `devm_phy_get()` |

Ví dụ:

```c
base = devm_platform_ioremap_resource(pdev, 0);
irq = platform_get_irq(pdev, 0);
clk = devm_clk_get_enabled(dev, NULL);
```

## 3.24. Deferred probe

```text
Driver consumer probe
  → provider chưa sẵn sàng
  → -EPROBE_DEFER
  → kernel thử lại sau
```

Ví dụ MMC chờ regulator hoặc clock provider.

## 3.25. Pinctrl

```dts
uart0_pins: uart0-pins {
    pins = "gpio10", "gpio11";
    function = "uart0";
};

&uart0 {
    pinctrl-names = "default", "sleep";
    pinctrl-0 = <&uart0_pins>;
    pinctrl-1 = <&uart0_sleep_pins>;
};
```

Sai pinctrl có thể khiến driver probe thành công nhưng không có tín hiệu vật lý.

## 3.26. Device Tree Overlay

Overlay sửa cây cơ sở:

```text
Base DTB + Overlay DTBO → Cây mới
```

Có thể:

- Bật thiết bị.
- Thêm sensor/camera/display.
- Sửa property.
- Chọn module mở rộng.

Ví dụ:

```dts
/dts-v1/;
/plugin/;

/ {
    fragment@0 {
        target = <&i2c1>;
        __overlay__ {
            status = "okay";
            sensor@48 {
                compatible = "ti,tmp102";
                reg = <0x48>;
            };
        };
    };
};
```

## 3.27. Device Tree không làm gì?

- Không chứa driver.
- Không trực tiếp ghi thanh ghi.
- Không thay thế kernel config.
- Không phù hợp cho cấu hình nghiệp vụ application.
- Không nhất thiết mô tả từng PCIe/USB endpoint có thể tự enumerate.

## 3.28. Debug Device Tree

### Xem cây kernel đang dùng

```bash
dtc -I fs -O dts /sys/firmware/devicetree/base -o running.dts
```

### Xem compatible

```bash
tr '\0' '\n' < /sys/firmware/devicetree/base/soc/serial@10000000/compatible
```

### Xem platform devices và drivers

```bash
ls /sys/bus/platform/devices
ls /sys/bus/platform/drivers
```

### Kiểm tra deferred probe

```bash
cat /sys/kernel/debug/devices_deferred
```

## 3.29. Lỗi thường gặp

| Lỗi | Hậu quả |
|---|---|
| `compatible` sai | Driver không match |
| `status = "disabled"` | Device không được tạo/probe |
| Sai `reg` | Map nhầm thanh ghi |
| Sai IRQ | Không nhận interrupt |
| Sai pinctrl | Không có tín hiệu chân |
| Thiếu clock/reset | Probe fail hoặc defer |
| Sai `#address-cells` | DTC cảnh báo hoặc resource sai |
| Bootloader sửa DTB | Source đúng nhưng runtime tree khác |

## 3.30. Luồng tổng hợp

```text
DTS/DTSI
  → DTC
  → DTB
  → Bootloader nạp và fixup
  → Kernel early scan
  → unflatten
  → tạo Linux device
  → match compatible
  → probe()
  → hardware hoạt động
```

