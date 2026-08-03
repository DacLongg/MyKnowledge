# 1. Bootloader trong Embedded Linux – U-Boot

## 1.1. Vai trò của bootloader

Bootloader là phần mềm chạy trước Linux kernel. Nó đưa hệ thống từ trạng thái reset đến trạng thái đủ điều kiện để kernel chạy.

Các nhiệm vụ chính:

- Xác định nguồn boot.
- Khởi tạo clock, pinmux, UART và DDR.
- Nạp firmware hoặc boot stage tiếp theo.
- Nạp kernel, Device Tree và initramfs vào RAM.
- Xác thực image nếu Secure Boot được bật.
- Chuẩn bị kernel command line.
- Đưa CPU về trạng thái kernel yêu cầu.
- Nhảy đến kernel entry point.

```text
Reset → Boot ROM → SPL/TPL → U-Boot proper → Linux Kernel
```

## 1.2. Vì sao cần nhiều giai đoạn boot?

Khi SoC vừa reset, DDR chưa hoạt động. CPU thường chỉ truy cập được:

- Boot ROM.
- SRAM nội bộ.
- Một số thanh ghi clock/reset.
- Boot peripheral tối thiểu.

U-Boot đầy đủ thường quá lớn để chạy trong SRAM, vì vậy cần một loader nhỏ để khởi tạo DDR trước.

```mermaid
flowchart LR
    A[Boot ROM] --> B[SPL trong SRAM]
    B --> C[Khởi tạo DDR]
    C --> D[Nạp U-Boot proper vào DDR]
    D --> E[U-Boot proper]
```

Các tên thường gặp:

| Tên | Vai trò |
|---|---|
| Boot ROM / PBL | Code cố định trong SoC, chọn nguồn boot và nạp stage đầu |
| TPL | Loader rất nhỏ, có thể dùng trước SPL |
| SPL | Khởi tạo DDR và nạp U-Boot proper |
| FSBL | Tên gọi tương đương trên một số nền tảng |
| BL31 | Trusted Firmware-A chạy ở EL3 |
| BL32 | Secure payload, thường là OP-TEE |
| BL33 | Non-secure firmware, thường là U-Boot |

## 1.3. Giai đoạn Power-on và Reset

Luồng phần cứng cơ bản:

```text
Cấp nguồn
  → PMIC ổn định điện áp
  → Clock cơ bản hoạt động
  → Mạch reset nhả CPU
  → CPU lấy reset vector
  → CPU bắt đầu chạy Boot ROM
```

Tại thời điểm này chưa có:

- DDR usable.
- Heap hoàn chỉnh.
- Filesystem.
- Scheduler.
- Linux driver.

## 1.4. Boot ROM

Boot ROM là firmware được nhà sản xuất SoC ghi cố định trong silicon.

Boot ROM thường thực hiện:

1. Đọc boot strap pin, eFuse hoặc OTP.
2. Chọn eMMC, SD, SPI NOR, NAND, USB hoặc UART recovery.
3. Khởi tạo boot peripheral tối thiểu.
4. Tìm boot header theo định dạng vendor.
5. Kiểm tra magic, kích thước, load address và entry point.
6. Có thể kiểm tra hash hoặc chữ ký.
7. Copy SPL/FSBL vào SRAM.
8. Nhảy đến entry point của SPL.

Ví dụ boot header:

```text
+---------------------------+
| Magic / Vendor header     |
+---------------------------+
| Image size                |
+---------------------------+
| Load address              |
+---------------------------+
| Entry point               |
+---------------------------+
| Hash / Signature          |
+---------------------------+
| SPL binary                |
+---------------------------+
```

## 1.5. SPL/TPL/FSBL

### 1.5.1. Luồng khởi tạo SPL

```text
Entry assembly
  → Thiết lập CPU mode
  → Thiết lập stack trong SRAM
  → Xóa/chuẩn bị BSS
  → Khởi tạo clock sớm
  → Khởi tạo UART debug
  → Khởi tạo DDR controller và DDR PHY
  → Kiểm tra DDR
  → Nạp stage tiếp theo vào DDR
```

### 1.5.2. Khởi tạo DDR

SPL có thể phải cấu hình:

- DDR PLL và clock.
- DDR controller.
- DDR PHY.
- Data width, rank, bank, row, column.
- Timing: CAS, tRCD, tRP, tRAS.
- Drive strength và ODT.
- Read/write leveling.
- DQS gate training.
- Vref training.

```mermaid
flowchart TD
    A[Bật nguồn DDR] --> B[Bật clock DDR]
    B --> C[Reset DDR controller/PHY]
    C --> D[Nạp timing]
    D --> E[Chạy DDR training]
    E --> F[Kiểm tra vùng nhớ]
    F --> G[DDR sẵn sàng]
```

Nếu DDR sai, thường gặp:

- SPL treo.
- Watchdog reset lặp lại.
- `DRAM init failed`.
- U-Boot proper crash ngay sau khi chạy.
- Dữ liệu RAM không ổn định.

### 1.5.3. Nạp U-Boot proper

Sau khi DDR hoạt động:

1. SPL tìm U-Boot trong storage.
2. Đọc image header.
3. Xác định load address và entry point.
4. Kiểm tra hash/chữ ký nếu có.
5. Copy U-Boot vào DDR.
6. Có thể nạp TF-A hoặc OP-TEE.
7. Clean/invalidate cache nếu cần.
8. Chuyển quyền sang stage tiếp theo.

## 1.6. Trusted Firmware-A và OP-TEE trên ARM64

Luồng thường gặp:

```text
Boot ROM
  → SPL/BL2
      ├── Nạp BL31: Trusted Firmware-A
      ├── Nạp BL32: OP-TEE, tùy chọn
      └── Nạp BL33: U-Boot
  → BL31 tại EL3
  → OP-TEE tại Secure EL1, tùy chọn
  → U-Boot tại Non-secure EL2/EL1
  → Linux Kernel
```

Vai trò:

- **BL31**: secure monitor, PSCI, chuyển Secure/Non-secure.
- **BL32**: Trusted Execution Environment.
- **BL33**: bootloader non-secure.

## 1.7. U-Boot proper

### 1.7.1. Trước relocation

Luồng đại diện:

```text
_start
  → reset
  → board_init_f()
      ├── global_data
      ├── CPU/architecture init
      ├── timer và serial
      ├── xác định RAM
      ├── reserve memory
      └── tính relocation address
  → relocate_code()
```

`board_init_f()` chạy trong môi trường còn hạn chế. Một số cơ chế như heap và driver đầy đủ chưa sẵn sàng.

### 1.7.2. Relocation

U-Boot thường tự chuyển lên vùng cao của RAM để dành vùng thấp cho kernel, DTB và initramfs.

```text
DDR
0x40000000 +------------------------+
           | Kernel load area       |
0x48000000 +------------------------+
           | Initramfs / DTB        |
           |                        |
0x7E000000 +------------------------+
           | U-Boot heap/stack      |
0x7F000000 +------------------------+
           | U-Boot relocated       |
0x80000000 +------------------------+
```

### 1.7.3. Sau relocation

```text
board_init_r()
  ├── Heap allocator
  ├── Driver Model
  ├── Environment
  ├── MMC/eMMC/SD
  ├── SPI NOR/NAND
  ├── Ethernet/USB
  ├── Filesystem
  ├── Command shell
  └── Autoboot
       ↓
    main_loop()
```

## 1.8. U-Boot Environment

Các biến thường dùng:

| Biến | Ý nghĩa |
|---|---|
| `bootdelay` | Thời gian chờ dừng autoboot |
| `bootcmd` | Chuỗi lệnh boot tự động |
| `bootargs` | Kernel command line |
| `boot_targets` | Thứ tự thiết bị boot |
| `kernel_addr_r` | Địa chỉ nạp kernel |
| `fdt_addr_r` | Địa chỉ nạp DTB |
| `ramdisk_addr_r` | Địa chỉ nạp initramfs |
| `fdtfile` | Tên DTB |

Ví dụ:

```bash
setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait rw'
setenv bootcmd 'run boot_mmc'
saveenv
```

## 1.9. U-Boot tìm hệ điều hành

U-Boot có thể quét:

- MMC/eMMC/SD.
- USB.
- NVMe/SATA.
- SPI NOR/NAND.
- PXE/TFTP.

Các dạng cấu hình boot:

- `extlinux.conf`.
- `boot.scr`.
- EFI application.
- FIT image.
- Android boot image.

```text
bootcmd
  → scan boot target
  → tìm partition
  → tìm boot configuration
  → nạp image
  → xác thực
  → boot
```

## 1.10. Image U-Boot thường nạp

### Kernel

- `Image`: raw ARM64 kernel.
- `zImage`: ARM32 self-decompressing image.
- `uImage`: legacy U-Boot image.
- `fitImage` hoặc `.itb`: FIT image.
- `bzImage`: thường dùng trên x86.

### Device Tree

- `board.dtb`.

### Initramfs

- `rootfs.cpio.gz`.
- `initramfs.img`.

## 1.11. Load address và entry point

- **Load address**: vị trí copy image vào RAM.
- **Entry point**: địa chỉ lệnh đầu tiên CPU thực thi.

Hai địa chỉ có thể giống hoặc khác nhau.

```text
Storage image
  → copy tới load address
  → parse/decompress/relocate
  → nhảy đến entry point
```

Các vùng nhớ không được chồng lấn:

```text
Kernel
DTB
Initramfs
U-Boot relocated
Reserved memory
```

## 1.12. Ví dụ boot Linux từ eMMC/SD

### ARM64

```bash
setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait rw'
fatload mmc 0:1 ${kernel_addr_r} Image
fatload mmc 0:1 ${fdt_addr_r} board.dtb
booti ${kernel_addr_r} - ${fdt_addr_r}
```

### ARM32

```bash
fatload mmc 0:1 ${kernel_addr_r} zImage
fatload mmc 0:1 ${fdt_addr_r} board.dtb
bootz ${kernel_addr_r} - ${fdt_addr_r}
```

### FIT image

```bash
load mmc 0:1 ${loadaddr} fitImage
bootm ${loadaddr}
```

## 1.13. Handoff sang Linux Kernel

Trước khi nhảy vào kernel, bootloader cần:

- Bảo đảm kernel, DTB và initramfs nằm đúng địa chỉ.
- Cập nhật `/chosen/bootargs`.
- Dừng DMA có thể tiếp tục ghi RAM.
- Đưa interrupt, cache và MMU về trạng thái phù hợp.
- Đặt CPU ở đúng Exception Level.
- Đưa secondary CPU về trạng thái chờ phù hợp.

Trên ARM64:

```text
x0 = địa chỉ vật lý DTB
x1 = 0
x2 = 0
x3 = 0
PC = kernel entry point
```

U-Boot không gọi kernel như một hàm C thông thường. Nó đặt program counter tới kernel entry point và không quay lại.

## 1.14. Secure Boot

Chuỗi tin cậy điển hình:

```text
Root key trong eFuse/OTP
  → Boot ROM xác thực SPL
  → SPL xác thực TF-A/U-Boot
  → U-Boot xác thực FIT
      ├── Kernel
      ├── DTB
      └── Initramfs
  → Kernel xác thực module/rootfs nếu được cấu hình
```

DTB và boot script cũng cần được bảo vệ vì chúng có thể thay đổi bootargs, memory map hoặc image được boot.

## 1.15. Debug theo vị trí treo

| Hiện tượng | Khu vực nghi ngờ |
|---|---|
| Không có UART log | Power, reset, Boot ROM, boot strap, UART pinmux |
| Có SPL log, không có U-Boot | DDR, image offset, load address, signature |
| U-Boot chạy nhưng không thấy kernel | Partition, filesystem, tên file, `bootcmd` |
| Treo sau `Starting kernel...` | DTB, load address, cache/MMU/EL, UART console |
| `Bad magic` | Sai image format hoặc header |
| `Wrong Image Format` | Dùng sai lệnh `booti/bootz/bootm` |

## 1.16. Mã nguồn U-Boot nên đọc

```text
arch/<arch>/cpu/.../start.S
common/board_f.c
common/board_r.c
common/main.c
common/autoboot.c
boot/bootm.c
boot/image-fdt.c
common/spl/
drivers/ram/
drivers/mmc/
drivers/spi/
env/
```

Luồng nghiên cứu:

```text
_start
  → board_init_f()
  → relocation
  → board_init_r()
  → main_loop()
  → autoboot
  → bootcmd
  → booti/bootz/bootm
  → kernel entry
```

