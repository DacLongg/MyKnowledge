# 5. Lưu đồ thuật toán Kernel xử lý Device Tree và Driver

## 5.1. Mục tiêu và phạm vi

Tài liệu này mô tả chi tiết chuỗi xử lý:

```text
DTB trong RAM
  → kernel kiểm tra và đọc dữ liệu boot sớm
  → chuyển DTB thành live Device Tree
  → tạo Linux device
  → đăng ký driver
  → match device với driver
  → gọi probe()
  → driver lấy resource từ Device Tree
  → khởi tạo phần cứng
  → bind thành công hoặc deferred probe
```

> Tên hàm và vị trí gọi có thể thay đổi theo kiến trúc CPU và phiên bản kernel. Các lưu đồ dưới đây thể hiện cơ chế chung của Linux, với các tên hàm tiêu biểu trong mainline kernel.

---

## 5.2. Các đối tượng cần phân biệt

| Đối tượng | Ý nghĩa |
|---|---|
| `.dts`, `.dtsi` | Mã nguồn mô tả phần cứng |
| `.dtb` | Flattened Device Tree dạng nhị phân |
| `struct device_node` | Một node trong live Device Tree của kernel |
| `struct property` | Một property đã được kernel giải mã |
| `struct device` | Đối tượng chung trong Linux driver model |
| `struct platform_device` | Device trên platform bus, thường sinh từ node MMIO |
| `struct platform_driver` | Driver cho platform device |
| `struct i2c_client` | Device con trên I2C bus |
| `struct spi_device` | Device con trên SPI bus |
| `of_match_table` | Bảng `compatible` mà driver hỗ trợ |
| `probe()` | Hàm driver khởi tạo một instance phần cứng |

Quan hệ cốt lõi:

```text
DT node
   │
   │ tạo hoặc gắn vào
   ▼
Linux device
   │
   │ bus match
   ▼
Linux driver
   │
   │ probe()
   ▼
Hardware instance hoạt động
```

---

# Phần A — Kernel tiếp nhận và xử lý DTB

## 5.3. Lưu đồ tổng thể từ bootloader đến `probe()`

```mermaid
flowchart TD
    A[Bootloader nạp DTB vào RAM] --> B[Truyền địa chỉ DTB cho kernel]
    B --> C[Kernel entry lưu địa chỉ DTB]
    C --> D{FDT header hợp lệ?}
    D -- Không --> E[Không thể sử dụng DTB<br/>dừng boot hoặc dùng cơ chế khác]
    D -- Có --> F[Đặt initial_boot_params]
    F --> G[Early scan DTB]
    G --> G1[Đọc /chosen]
    G --> G2[Đọc root address-cells và size-cells]
    G --> G3[Đọc /memory]
    G --> G4[Đọc memreserve và /reserved-memory]
    G1 --> H[Thiết lập bootargs, initrd, console]
    G2 --> I[Thiết lập mô hình giải mã địa chỉ]
    G3 --> J[Đăng ký RAM vào memblock]
    G4 --> K[Reserve vùng RAM đặc biệt và vùng DTB]
    H --> L[unflatten_device_tree]
    I --> L
    J --> L
    K --> L
    L --> M[Tạo struct device_node và struct property]
    M --> N[Live Device Tree sẵn sàng]
    N --> O[Populate Linux devices]
    O --> P[Driver core match device và driver]
    P --> Q[Driver probe]
    Q --> R[Thiết bị hoạt động]
```

Điểm cần nhớ:

```text
Early scan sử dụng trực tiếp DTB dạng phẳng.
Driver chỉ sử dụng thuận tiện sau khi cây đã được unflatten.
```

---

## 5.4. Thuật toán kiểm tra và quét DTB sớm

### Pseudocode

```c
void kernel_receive_dtb(phys_addr_t dtb_pa)
{
    void *fdt;

    if (dtb_pa == 0)
        handle_missing_device_tree();

    fdt = early_map(dtb_pa);

    if (fdt_check_header(fdt) != 0)
        handle_invalid_device_tree();

    initial_boot_params = fdt;

    scan_chosen_node(fdt);       /* bootargs, stdout, initrd */
    scan_root_node(fdt);         /* #address-cells, #size-cells */
    scan_memory_nodes(fdt);      /* usable RAM */
    reserve_fdt_itself(fdt);     /* không cho allocator ghi đè DTB */
    scan_reserved_memory(fdt);   /* /memreserve/ và /reserved-memory */
}
```

### Lưu đồ

```mermaid
flowchart TD
    A[Nhận physical address của DTB] --> B{Địa chỉ bằng 0?}
    B -- Có --> C[Xử lý trường hợp không có DTB]
    B -- Không --> D[Map DTB để kernel truy cập]
    D --> E[fdt_check_header]
    E --> F{Magic, version, totalsize hợp lệ?}
    F -- Không --> G[Thông báo invalid FDT]
    F -- Có --> H[Lưu initial_boot_params]
    H --> I[Scan /chosen]
    I --> I1[bootargs]
    I --> I2[stdout-path]
    I --> I3[linux,initrd-start và end]
    H --> J[Scan node gốc]
    J --> J1[#address-cells]
    J --> J2[#size-cells]
    H --> K[Scan /memory]
    K --> K1[memblock_add RAM]
    H --> L[Reserve DTB và reserved memory]
    L --> M[Tiếp tục setup_arch]
```

### Tại sao phải reserve DTB?

Kernel vẫn cần DTB để unflatten. Nếu vùng RAM chứa DTB bị allocator cấp phát cho page table hoặc cấu trúc khác trước đó, dữ liệu DTB sẽ bị ghi đè và quá trình boot có thể lỗi rất sớm.

---

## 5.5. Thuật toán `unflatten_device_tree()`

DTB là một blob liên tục gồm header, reservation block, structure block và strings block. Driver không làm việc trực tiếp với các token nhị phân này. Kernel chuyển nó thành cây object trong RAM.

### Cơ chế hai lượt

```mermaid
flowchart TD
    A[DTB dạng flattened] --> B[Kiểm tra FDT header lần nữa]
    B --> C{Hợp lệ?}
    C -- Không --> D[Trả lỗi]
    C -- Có --> E[Lượt 1: duyệt token để tính kích thước cần cấp phát]
    E --> F{Kích thước lớn hơn 0?}
    F -- Không --> D
    F -- Có --> G[Cấp phát một vùng memory liên tục]
    G --> H[Lượt 2: duyệt lại DTB]
    H --> I[Gặp FDT_BEGIN_NODE]
    I --> J[Tạo struct device_node]
    H --> K[Gặp FDT_PROP]
    K --> L[Tạo struct property và gắn value]
    H --> M[Gặp FDT_END_NODE]
    M --> N[Hoàn thành quan hệ parent, child, sibling]
    J --> O[Thiết lập full_name, name, phandle, flags]
    L --> O
    N --> O
    O --> P[Đảo lại child list nếu cần để giữ thứ tự DTS]
    P --> Q[of_root trỏ đến live tree]
```

### Kết quả

```text
Trước unflatten:

DTB blob
  FDT_BEGIN_NODE
  FDT_PROP
  FDT_BEGIN_NODE
  FDT_PROP
  FDT_END_NODE
  FDT_END_NODE

Sau unflatten:

struct device_node /
  ├── struct property compatible
  ├── struct device_node soc
  │     ├── struct property compatible
  │     └── struct device_node serial@10000000
  └── struct device_node chosen
```

Live tree cho phép kernel và driver gọi các API:

```c
of_find_node_by_path();
of_find_compatible_node();
of_property_read_u32();
of_property_read_string();
of_parse_phandle();
of_device_is_available();
```

---

# Phần B — Từ Device Tree node thành Linux device

## 5.6. Không phải mọi DT node đều trở thành `platform_device`

Quy tắc tổng quát:

```text
Node MMIO dưới root hoặc simple-bus
  → thường trở thành platform_device

Node con của I2C controller
  → được I2C core tạo thành i2c_client

Node con của SPI controller
  → được SPI core tạo thành spi_device

Node PHY dưới MDIO
  → được MDIO/PHY core tạo thành phy_device

PCIe endpoint
  → thường được PCI core tự enumerate, không tạo trực tiếp từ DT node
```

Device Tree mô tả topology bus; driver của bus cha thường chịu trách nhiệm tạo các device con đúng kiểu bus.

---

## 5.7. Lưu đồ populate platform device

```mermaid
flowchart TD
    A[Live Device Tree sẵn sàng] --> B[of_platform_populate hoặc default populate]
    B --> C[Duyệt node con từ root hoặc bus node]
    C --> D{Node available?}
    D -- Không<br/>status disabled, fail... --> E[Bỏ qua node]
    D -- Có --> F{Node thuộc vùng cần tạo platform device?}
    F -- Không --> G[Để subsystem hoặc bus driver khác xử lý]
    F -- Có --> H[of_device_alloc hoặc tương đương]
    H --> I[Tạo struct platform_device]
    I --> J[Gắn pdev.dev.of_node = DT node]
    J --> K[Giải mã reg thành IORESOURCE_MEM]
    K --> L[Giải mã interrupts thành IRQ resource]
    L --> M[Thiết lập DMA mask, NUMA, parent, fwnode]
    M --> N[platform_device_add]
    N --> O[device_add]
    O --> P[Thêm device vào platform bus và sysfs]
    P --> Q[Driver core thử tìm driver phù hợp]
    Q --> R{Node là bus cần recurse?}
    R -- Có --> C
    R -- Không --> S[Tiếp tục node kế tiếp]
    E --> S
    G --> S
```

### Pseudocode đơn giản hóa

```c
void populate_bus(struct device_node *bus, struct device *parent)
{
    struct device_node *child;

    for_each_child_of_node(bus, child) {
        struct platform_device *pdev;

        if (!of_device_is_available(child))
            continue;

        if (!node_should_be_platform_device(child))
            continue;

        pdev = create_platform_device_from_node(child, parent);
        if (IS_ERR(pdev))
            continue;

        if (node_is_populatable_bus(child))
            populate_bus(child, &pdev->dev);
    }
}
```

---

## 5.8. Nhánh platform, I2C và SPI

```mermaid
flowchart TD
    A[DT node được duyệt] --> B{Node nằm ở đâu?}

    B -- Root hoặc simple-bus --> C[Tạo platform_device]
    C --> C1[Platform bus match platform_driver]
    C1 --> C2[platform_driver.probe]

    B -- Con của I2C controller --> D[Chưa tạo i2c_client ở populate platform]
    D --> D1[I2C controller platform driver probe]
    D1 --> D2[Đăng ký i2c_adapter]
    D2 --> D3[I2C core duyệt child nodes]
    D3 --> D4[Tạo i2c_client]
    D4 --> D5[I2C bus match i2c_driver]
    D5 --> D6[i2c_driver.probe]

    B -- Con của SPI controller --> E[Chưa tạo spi_device ở populate platform]
    E --> E1[SPI controller platform driver probe]
    E1 --> E2[Đăng ký spi_controller]
    E2 --> E3[SPI core duyệt child nodes]
    E3 --> E4[Tạo spi_device]
    E4 --> E5[SPI bus match spi_driver]
    E5 --> E6[spi_driver.probe]

    B -- PCI endpoint --> F[PCI host controller được tạo và probe]
    F --> F1[PCI core scan configuration space]
    F1 --> F2[Tạo pci_dev]
    F2 --> F3[Match pci_driver]
```

Điểm quan trọng:

> `compatible` không tự gọi driver. Trước tiên phải có một `struct device` thuộc đúng bus.

---

# Phần C — Driver core match device với driver

## 5.9. Có hai thời điểm có thể kích hoạt matching

### Trường hợp 1: Device được đăng ký trước

```text
device_add()
  → device nằm trên bus
  → duyệt các driver đã đăng ký
  → tìm driver match
```

### Trường hợp 2: Driver được đăng ký sau

```text
driver_register()
  → driver nằm trên bus
  → duyệt các device chưa bind
  → tìm device match
```

Cả hai đường đều hội tụ tại logic:

```text
bus->match(device, driver)
  → probe
  → bind
```

---

## 5.10. Lưu đồ device-driver binding

```mermaid
flowchart TD
    A{Sự kiện nào xảy ra?}
    A -- device_add --> B[Duyệt driver trên bus]
    A -- driver_register --> C[Duyệt device trên bus]
    B --> D[Chọn một cặp device và driver]
    C --> D
    D --> E[bus match callback]
    E --> F{Match thành công?}
    F -- Không --> G[Thử cặp tiếp theo]
    G --> D
    F -- Có --> H[Kiểm tra supplier và dependency]
    H --> I{Đủ điều kiện probe?}
    I -- Chưa --> J[Chờ supplier hoặc defer]
    I -- Có --> K[Chuẩn bị pinctrl, PM, DMA và devres context]
    K --> L[Gọi driver probe]
    L --> M{Giá trị trả về}
    M -- 0 --> N[Đặt dev.driver]
    N --> O[Tạo liên kết driver-device trong sysfs]
    O --> P[Device đã bind]
    M -- -EPROBE_DEFER --> Q[Đưa vào deferred probe list]
    Q --> R[Probe lại khi supplier xuất hiện hoặc trigger xảy ra]
    R --> H
    M -- Lỗi khác --> S[Giải phóng resource đã cấp]
    S --> T[Device vẫn unbound]
```

---

## 5.11. Thuật toán match trên platform bus

Một platform device có thể được match bằng nhiều cơ chế. Với thiết bị sinh từ Device Tree, `of_match_table` là nhánh quan trọng nhất.

```mermaid
flowchart TD
    A[platform_match dev, drv] --> B{Có driver_override?}
    B -- Có --> C[So sánh chính xác với tên driver]
    C --> Z{Khớp?}
    B -- Không --> D{Device có OF node và driver có of_match_table?}
    D -- Có --> E[of_driver_match_device]
    E --> Z
    D -- Không --> F{Có ACPI companion?}
    F -- Có --> G[ACPI match]
    G --> Z
    F -- Không --> H{Driver có platform id_table?}
    H -- Có --> I[So sánh platform_device_id]
    I --> Z
    H -- Không --> J[So sánh device name với driver name]
    J --> Z
    Z -- Có --> K[Cho phép gọi probe]
    Z -- Không --> L[Không bind driver này]
```

### Match bằng `compatible`

Device Tree:

```dts
uart0: serial@10000000 {
    compatible = "vendor,soc-uart-v2", "vendor,soc-uart";
    reg = <0x10000000 0x1000>;
    interrupts = <0 32 4>;
    clocks = <&clk 5>;
    resets = <&rst 2>;
    status = "okay";
};
```

Driver:

```c
static const struct of_device_id my_uart_of_match[] = {
    { .compatible = "vendor,soc-uart-v2", .data = &uart_v2_data },
    { .compatible = "vendor,soc-uart",    .data = &uart_v1_data },
    { }
};
MODULE_DEVICE_TABLE(of, my_uart_of_match);

static struct platform_driver my_uart_driver = {
    .probe = my_uart_probe,
    .remove = my_uart_remove,
    .driver = {
        .name = "my-uart",
        .of_match_table = my_uart_of_match,
    },
};
```

Khi một entry khớp, `.data` có thể cung cấp cấu hình riêng cho từng phiên bản IP:

```c
const struct uart_soc_data *data;

data = device_get_match_data(&pdev->dev);
```

---

# Phần D — Driver lấy resource từ Device Tree

## 5.12. Mapping từ property sang API kernel

| Property trong DT | Ý nghĩa | API thường dùng trong driver |
|---|---|---|
| `compatible` | Chọn driver và variant | `device_get_match_data()` |
| `reg` | Địa chỉ và kích thước MMIO | `devm_platform_ioremap_resource()` |
| `interrupts` | Interrupt specifier | `platform_get_irq()` |
| `clocks` | Clock provider và ID | `devm_clk_get()` hoặc `devm_clk_get_enabled()` |
| `resets` | Reset provider và ID | `devm_reset_control_get_*()` |
| `*-supply` | Regulator cấp nguồn | `devm_regulator_get()` |
| `*-gpios` | GPIO consumer | `devm_gpiod_get()` |
| `pinctrl-*` | Pinmux và pin configuration | pinctrl core hoặc `devm_pinctrl_get()` |
| `dmas` | DMA channel | `dma_request_chan()` |
| `phys` | PHY provider | `devm_phy_get()` |
| `power-domains` | Power domain | generic PM domain/core |
| `iommus` | IOMMU mapping | IOMMU/DMA core |
| property số/string riêng | Tham số hardware | `device_property_read_*()` hoặc `of_property_read_*()` |

Driver nên ưu tiên các subsystem API thay vì tự parse phandle và tự điều khiển provider.

---

## 5.13. Lưu đồ `probe()` chi tiết

```mermaid
flowchart TD
    A[Driver probe bắt đầu] --> B[Cấp phát private data]
    B --> C[Đọc match data theo compatible]
    C --> D[Map MMIO từ reg]
    D --> E{Map thành công?}
    E -- Không --> X[Trả lỗi]
    E -- Có --> F[Lấy IRQ]
    F --> G{IRQ hợp lệ?}
    G -- Không --> X
    G -- Có --> H[Lấy regulator, clock, reset, GPIO, PHY, DMA]
    H --> I{Supplier đã sẵn sàng?}
    I -- Không --> Y[Trả -EPROBE_DEFER càng sớm càng tốt]
    I -- Có --> J[Bật nguồn hoặc regulator]
    J --> K[Enable clock]
    K --> L[Deassert reset]
    L --> M[Chọn pinctrl state phù hợp]
    M --> N[Đọc hardware ID và kiểm tra thiết bị]
    N --> O{Hardware đúng và phản hồi?}
    O -- Không --> W[Rollback clock, reset, nguồn]
    W --> X
    O -- Có --> P[Clear pending status]
    P --> Q[Đăng ký IRQ handler]
    Q --> R[Khởi tạo thanh ghi và buffer]
    R --> S[Đăng ký với subsystem]
    S --> S1[UART core hoặc TTY]
    S --> S2[net_device]
    S --> S3[MMC host]
    S --> S4[I2C adapter hoặc SPI controller]
    S --> T[Enable hardware interrupt và operation]
    T --> U[Lưu drvdata]
    U --> V[Trả 0]
    V --> Z[Driver-device bind thành công]
```

Thứ tự cụ thể phụ thuộc IP. Nguyên tắc chung:

1. Lấy dependency trước khi thay đổi phần cứng sâu.
2. Trả `-EPROBE_DEFER` sớm nếu supplier chưa sẵn sàng.
3. Không bật interrupt phần cứng trước khi IRQ handler và trạng thái driver đã sẵn sàng.
4. Khi lỗi, phải unwind theo thứ tự ngược.
5. Dùng API `devm_*` để driver core tự giải phóng nhiều resource khi probe lỗi hoặc remove.

---

## 5.14. Pseudocode driver hoàn chỉnh

```c
static int my_uart_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;
    const struct uart_soc_data *soc;
    struct my_uart *uart;
    int ret;

    uart = devm_kzalloc(dev, sizeof(*uart), GFP_KERNEL);
    if (!uart)
        return -ENOMEM;

    soc = device_get_match_data(dev);
    if (!soc)
        return dev_err_probe(dev, -EINVAL, "missing match data\n");

    uart->base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(uart->base))
        return PTR_ERR(uart->base);

    uart->irq = platform_get_irq(pdev, 0);
    if (uart->irq < 0)
        return uart->irq;

    uart->vdd = devm_regulator_get_optional(dev, "vdd");
    if (IS_ERR(uart->vdd))
        return dev_err_probe(dev, PTR_ERR(uart->vdd),
                             "failed to get regulator\n");

    uart->clk = devm_clk_get(dev, NULL);
    if (IS_ERR(uart->clk))
        return dev_err_probe(dev, PTR_ERR(uart->clk),
                             "failed to get clock\n");

    uart->rst = devm_reset_control_get_optional_exclusive(dev, NULL);
    if (IS_ERR(uart->rst))
        return dev_err_probe(dev, PTR_ERR(uart->rst),
                             "failed to get reset\n");

    ret = regulator_enable(uart->vdd);
    if (ret)
        return ret;

    ret = clk_prepare_enable(uart->clk);
    if (ret)
        goto err_disable_regulator;

    ret = reset_control_deassert(uart->rst);
    if (ret)
        goto err_disable_clock;

    ret = my_uart_check_hardware_id(uart, soc);
    if (ret)
        goto err_assert_reset;

    ret = devm_request_irq(dev, uart->irq, my_uart_irq,
                           0, dev_name(dev), uart);
    if (ret)
        goto err_assert_reset;

    platform_set_drvdata(pdev, uart);

    ret = my_uart_register_port(uart);
    if (ret)
        goto err_assert_reset;

    my_uart_enable(uart);
    return 0;

err_assert_reset:
    reset_control_assert(uart->rst);
err_disable_clock:
    clk_disable_unprepare(uart->clk);
err_disable_regulator:
    regulator_disable(uart->vdd);
    return ret;
}
```

Đây là skeleton minh họa. Driver thực tế cần xử lý optional resource, runtime PM, clock rate, DMA, cleanup và locking theo binding và subsystem tương ứng.

---

# Phần E — Provider, consumer và deferred probe

## 5.15. Cơ chế phân giải phandle

Ví dụ:

```dts
clk: clock-controller@20000000 {
    compatible = "vendor,clock-controller";
    #clock-cells = <1>;
};

uart@10000000 {
    compatible = "vendor,my-uart";
    clocks = <&clk 5>;
};
```

Kernel giải mã:

```text
&clk
  → phandle
  → tìm clock-controller device_node
  → tìm clock provider đã đăng ký

5
  → argument theo #clock-cells = 1
  → clock ID 5
```

---

## 5.16. Lưu đồ provider-consumer

```mermaid
flowchart TD
    A[Consumer probe gọi devm_clk_get] --> B[Đọc property clocks]
    B --> C[Parse phandle và argument]
    C --> D[Tìm supplier device_node]
    D --> E{Supplier Linux device đã được tạo?}
    E -- Không --> F[Resource chưa sẵn sàng]
    E -- Có --> G{Supplier driver đã bind và đăng ký provider?}
    G -- Không --> F
    G -- Có --> H[Framework trả clock handle]
    H --> I[Consumer tiếp tục probe]
    F --> J[Trả -EPROBE_DEFER]
    J --> K[Driver core ghi deferred reason]
    K --> L[Consumer nằm trong deferred probe list]
    L --> M[Supplier probe thành công]
    M --> N[Trigger deferred probe]
    N --> A
```

Các supplier phổ biến:

```text
Clock controller
Reset controller
Regulator
GPIO controller
Power domain
PHY
DMA controller
IOMMU
Interrupt controller
```

Kernel hiện đại còn có thể tạo device links từ quan hệ firmware/Device Tree để hỗ trợ thứ tự probe, suspend/resume và shutdown giữa supplier với consumer.

---

## 5.17. Thuật toán xử lý giá trị trả về từ `probe()`

```mermaid
flowchart TD
    A[probe trả ret] --> B{ret bằng 0?}
    B -- Có --> C[Giữ resource]
    C --> D[Thiết lập driver binding]
    D --> E[Device active]

    B -- Không --> F{ret bằng -EPROBE_DEFER?}
    F -- Có --> G[Giải phóng devres của lần probe]
    G --> H[Đưa device vào deferred list]
    H --> I[Lưu lý do defer nếu dùng dev_err_probe]
    I --> J[Chờ supplier hoặc trigger]
    J --> K[Probe lại từ đầu]

    F -- Không --> L[Giải phóng resource]
    L --> M[Ghi lỗi phù hợp]
    M --> N[Device unbound]
```

Lưu ý:

- Không nên trả `-EPROBE_DEFER` sau khi đã tạo child device; hãy kiểm tra dependency càng sớm càng tốt.
- `dev_err_probe()` giúp log đúng mức và lưu lý do defer.
- Có thể xem danh sách thiết bị đang defer tại:

```bash
cat /sys/kernel/debug/devices_deferred
```

---

# Phần F — Ví dụ end-to-end với UART

## 5.18. Device Tree

```dts
uart0: serial@10000000 {
    compatible = "vendor,my-uart-v2", "vendor,my-uart";
    reg = <0x10000000 0x1000>;
    interrupts = <0 32 4>;
    clocks = <&clk 5>;
    resets = <&rst 2>;
    pinctrl-names = "default", "sleep";
    pinctrl-0 = <&uart0_default_pins>;
    pinctrl-1 = <&uart0_sleep_pins>;
    status = "okay";
};
```

## 5.19. Lưu đồ UART hoàn chỉnh

```mermaid
flowchart TD
    A[DTB chứa serial@10000000] --> B[Kernel unflatten]
    B --> C[device_node UART]
    C --> D[of_platform_populate]
    D --> E[platform_device 10000000.serial]
    E --> F[Device gắn platform bus]

    G[my_uart_driver được đăng ký] --> H[platform bus match]
    F --> H
    H --> I[So sánh compatible]
    I --> J{vendor,my-uart-v2 khớp?}
    J -- Không --> K[Không bind]
    J -- Có --> L[my_uart_probe]

    L --> M[Map 0x10000000 size 0x1000]
    M --> N[Map DT interrupt sang Linux IRQ]
    N --> O[Lấy clock ID 5]
    O --> P[Lấy reset ID 2]
    P --> Q[Pinctrl default]
    Q --> R{Clock và reset provider sẵn sàng?}
    R -- Không --> S[-EPROBE_DEFER]
    S --> T[Probe lại sau]
    T --> O
    R -- Có --> U[Enable clock và deassert reset]
    U --> V[Đọc hardware ID]
    V --> W[Request IRQ]
    W --> X[Đăng ký UART port với serial core]
    X --> Y[Tạo tty device]
    Y --> Z[/dev/tty... xuất hiện]
```

### Dữ liệu đi qua các lớp

```text
DTS property
   │
   ▼
struct property trong device_node
   │
   ▼
resource hoặc provider handle
   │
   ▼
platform_device / struct device
   │
   ▼
driver probe
   │
   ▼
UART subsystem
   │
   ▼
TTY core
   │
   ▼
/dev/tty...
```

---

# Phần G — Lưu đồ debug

## 5.20. Driver không được gọi `probe()`

```mermaid
flowchart TD
    A[Không thấy log probe] --> B{Node có trong running DT?}
    B -- Không --> C[Kiểm tra DTB được bootloader nạp]
    C --> C1[Kiểm tra overlay hoặc bootloader fixup]
    B -- Có --> D{status là okay hoặc không khai báo?}
    D -- Không --> E[Sửa status]
    D -- Có --> F{Driver đã được build hoặc load?}
    F -- Không --> G[Kiểm tra CONFIG và module]
    F -- Có --> H{Linux device đã được tạo?}
    H -- Không --> I[Kiểm tra parent bus và populate]
    I --> I1[Platform, I2C, SPI hay MDIO?]
    H -- Có --> J{compatible có khớp of_match_table?}
    J -- Không --> K[Sửa compatible hoặc match table]
    J -- Có --> L{Device đang deferred?}
    L -- Có --> M[Đọc devices_deferred và kiểm tra supplier]
    L -- Không --> N[Kiểm tra driver_override, bus match và lỗi binding]
```

Lệnh kiểm tra:

```bash
# Cây DT kernel thực nhận
dtc -I fs -O dts /sys/firmware/devicetree/base > running.dts

# Device trên platform bus
ls -l /sys/bus/platform/devices/

# Driver đã đăng ký
ls -l /sys/bus/platform/drivers/

# Device đã bind driver chưa
readlink /sys/bus/platform/devices/<device>/driver

# Deferred probe
cat /sys/kernel/debug/devices_deferred

# Kernel log
dmesg | grep -i -E 'probe|defer|supplier|clock|reset|pinctrl|regulator'
```

---

## 5.21. `probe()` được gọi nhưng thất bại

```mermaid
flowchart TD
    A[probe được gọi nhưng trả lỗi] --> B{Mã lỗi là -EPROBE_DEFER?}
    B -- Có --> C[Dependency chưa sẵn sàng]
    C --> C1[Clock, reset, regulator, GPIO, PHY, DMA, power domain]
    C1 --> D[Kiểm tra supplier driver và DT phandle]

    B -- Không --> E{Lỗi map reg?}
    E -- Có --> F[Kiểm tra reg, ranges, address-cells, size-cells]
    E -- Không --> G{Lỗi IRQ?}
    G -- Có --> H[Kiểm tra interrupts, interrupt-parent và cells]
    G -- Không --> I{Không đọc được hardware ID?}
    I -- Có --> J[Kiểm tra nguồn, clock, reset và pinctrl]
    I -- Không --> K{Subsystem registration lỗi?}
    K -- Có --> L[Kiểm tra duplicate ID, resource conflict, cấu hình core]
    K -- Không --> M[Kiểm tra lỗi logic riêng của driver]
```

---

# Phần H — Call path tham khảo trong source kernel

## 5.22. Nhóm xử lý FDT

```text
drivers/of/fdt.c
  ├── early FDT verification và scanning
  ├── reserved memory processing
  ├── __unflatten_device_tree()
  └── of_fdt_unflatten_tree()
```

## 5.23. Nhóm populate device

```text
drivers/of/platform.c
include/linux/of_platform.h
  ├── of_platform_populate()
  ├── of_platform_default_populate()
  ├── of_platform_device_create()
  └── tạo platform device từ device_node
```

## 5.24. Nhóm driver model và binding

```text
drivers/base/bus.c
drivers/base/dd.c
drivers/base/platform.c
  ├── device_add()
  ├── driver_register()
  ├── bus match
  ├── platform_match()
  ├── driver_probe_device()
  └── really_probe() hoặc call path tương đương theo phiên bản
```

## 5.25. Nhóm API Device Tree

```text
include/linux/of.h
include/linux/of_device.h
include/linux/of_address.h
include/linux/of_irq.h
drivers/of/
```

## 5.26. Nhóm bus con

```text
drivers/i2c/
drivers/spi/
drivers/net/mdio/
drivers/pci/
```

---

# 5.27. Tóm tắt thuật toán toàn bộ

```text
1. Bootloader đặt DTB trong RAM và truyền địa chỉ cho kernel.
2. Kernel kiểm tra FDT header.
3. Kernel quét sớm /chosen, /memory và reserved memory.
4. Kernel bảo vệ vùng RAM chứa DTB.
5. Kernel unflatten DTB thành struct device_node và property.
6. Kernel populate các platform device thích hợp.
7. Driver của bus cha tạo device con I2C, SPI, MDIO hoặc bus khác.
8. Mỗi Linux device được gắn vào một bus_type.
9. Mỗi driver được đăng ký vào đúng bus_type.
10. Bus match callback so sánh device với driver.
11. Với Device Tree, compatible được so với of_match_table.
12. Khi khớp, driver core gọi probe().
13. probe lấy reg, IRQ, clock, reset, regulator, GPIO và tài nguyên khác.
14. Nếu supplier chưa sẵn sàng, probe trả -EPROBE_DEFER.
15. Driver core thử probe lại sau khi dependency sẵn sàng.
16. Nếu probe trả 0, device được bind với driver.
17. Driver đăng ký thiết bị với subsystem tương ứng.
18. Subsystem cung cấp giao diện cho kernel khác hoặc userspace.
```

Công thức tư duy ngắn gọn:

```text
DTB
 → Live tree
 → Linux device
 → Bus match
 → Driver probe
 → Resource acquisition
 → Hardware initialization
 → Subsystem registration
 → Userspace interface
```
