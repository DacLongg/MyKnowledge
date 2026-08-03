# Kiến trúc khởi động Embedded Linux – Tài liệu tổng hợp

> Bản gộp của bốn chương: Bootloader, Linux Kernel, Device Tree và Root File System.

---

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


---

# 2. Linux Kernel trong Embedded Linux

## 2.1. Vai trò của kernel

Linux kernel là thành phần trung tâm giữa userspace và phần cứng.

Nhiệm vụ chính:

- Quản lý CPU và process/thread.
- Quản lý bộ nhớ vật lý và ảo.
- Xử lý interrupt và exception.
- Cung cấp system call.
- Quản lý filesystem thông qua VFS.
- Quản lý thiết bị thông qua driver model.
- Quản lý network, IPC, timer và power management.
- Mount root filesystem và chạy PID 1.

```text
Application
   ↓ system call
Linux Kernel
   ├── Scheduler
   ├── Memory Manager
   ├── VFS
   ├── Network Stack
   ├── Driver Model
   └── IPC
   ↓
Hardware
```

## 2.2. Kernel nhận gì từ bootloader?

Bootloader chuẩn bị:

- Kernel image trong RAM.
- DTB trong RAM.
- Initramfs nếu có.
- Kernel command line.
- CPU state đúng boot protocol.

Ví dụ ARM64:

```text
x0 = địa chỉ DTB
x1 = 0
x2 = 0
x3 = 0
PC = kernel entry point
```

Ví dụ bootargs:

```text
console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait rw earlycon loglevel=8
```

## 2.3. Entry assembly

Kernel không bắt đầu trực tiếp ở `start_kernel()`.

Các file thường gặp:

```text
ARM64:  arch/arm64/kernel/head.S
ARM32:  arch/arm/kernel/head.S
RISC-V: arch/riscv/kernel/head.S
x86:    arch/x86/boot/
```

Luồng:

```mermaid
flowchart TD
    A[Bootloader nhảy vào kernel] --> B[Entry assembly]
    B --> C[Lưu boot parameters]
    C --> D[Kiểm tra CPU và Exception Level]
    D --> E[Thiết lập stack và exception vector]
    E --> F[Tạo page table ban đầu]
    F --> G[Bật MMU]
    G --> H[Chuyển sang virtual address]
    H --> I[start_kernel]
```

## 2.4. MMU và virtual memory

MMU ánh xạ địa chỉ ảo sang địa chỉ vật lý:

```text
Virtual address
  → Page table
  → Physical address
```

Vai trò:

- Mỗi process có không gian địa chỉ riêng.
- Cách ly userspace và kernel.
- Kiểm soát quyền read/write/execute.
- Hỗ trợ demand paging và memory mapping.
- Cho phép kernel dùng layout địa chỉ thống nhất.

Ví dụ:

```text
Kernel virtual: 0xFFFF800000100000
                      ↓
Physical RAM:    0x40100000
```

## 2.5. `start_kernel()`

Hàm nằm trong:

```text
init/main.c
```

Luồng khái quát:

```text
start_kernel()
  ├── setup_arch()
  ├── parse command line
  ├── memory management
  ├── exception và IRQ
  ├── timer/timekeeping
  ├── scheduler
  ├── VFS
  ├── driver model
  └── rest_init()
```

## 2.6. `setup_arch()`

Nội dung phụ thuộc kiến trúc, thường gồm:

- Kiểm tra và đọc DTB.
- Xác định RAM.
- Reserve kernel, DTB, initramfs và secure memory.
- Thiết lập page table đầy đủ hơn.
- Nhận diện CPU feature.
- Thiết lập SMP cơ bản.
- Xác định kernel command line.

Early Device Tree scan:

```text
/chosen
  ├── bootargs
  ├── stdout-path
  ├── linux,initrd-start
  └── linux,initrd-end

/memory
  ├── base
  └── size

/reserved-memory
  └── vùng không được kernel dùng bình thường
```

## 2.7. Memory management

### 2.7.1. Memblock

Dùng trong early boot để:

- Ghi nhận RAM.
- Reserve kernel image.
- Reserve DTB/initramfs.
- Reserve CMA, framebuffer, secure memory.
- Cấp phát page table sớm.

### 2.7.2. Buddy allocator

Quản lý page vật lý theo order:

```text
Order 0 = 1 page
Order 1 = 2 pages
Order 2 = 4 pages
...
```

Nếu page 4 KiB:

```text
Order 0 = 4 KiB
Order 1 = 8 KiB
Order 2 = 16 KiB
```

### 2.7.3. SLAB/SLUB

Chia page thành object nhỏ cho:

- `task_struct`.
- `inode`.
- `file`.
- `socket`.
- `device`.

API thường dùng:

```c
kmalloc();
kzalloc();
kcalloc();
kfree();
```

## 2.8. Exception và interrupt

Các exception:

- System call.
- Hardware interrupt.
- Page fault.
- Undefined instruction.
- Alignment fault.
- Debug exception.

Luồng IRQ:

```text
Thiết bị tạo IRQ
  → Interrupt controller
  → CPU exception vector
  → Generic IRQ subsystem
  → IRQ handler của driver
  → Deferred work nếu cần
  → Khôi phục context
```

Driver thường đăng ký:

```c
request_irq();
request_threaded_irq();
```

## 2.9. Hard IRQ, softirq và workqueue

### Hard IRQ

- Xử lý nhanh.
- Không được sleep.
- Clear interrupt và lấy dữ liệu tối thiểu.

### Softirq

- Xử lý trì hoãn nhưng vẫn ở interrupt context.
- Network stack sử dụng nhiều.

### Workqueue

- Chạy trong kernel thread.
- Có thể sleep và dùng mutex.

```text
IRQ handler
  → queue_work()
  → kworker thread
  → xử lý phần việc dài hơn
```

## 2.10. Timer và timekeeping

### Clocksource

Dùng đo thời gian đã trôi qua.

### Clock event device

Tạo sự kiện:

- Scheduler tick.
- Timeout.
- Wake-up.
- Timer callback.

```text
Timer IRQ
  ├── cập nhật timekeeping
  ├── kiểm tra timer hết hạn
  ├── đánh thức task
  └── yêu cầu reschedule
```

## 2.11. Scheduler

Scheduler chọn task chạy tiếp theo.

Trạng thái thường gặp:

```text
TASK_RUNNING
TASK_INTERRUPTIBLE
TASK_UNINTERRUPTIBLE
TASK_STOPPED
EXIT_ZOMBIE
```

Context switch:

```text
Task A
  → scheduler
  → lưu register/stack/MM context A
  → chọn Task B
  → nạp context B
  → Task B tiếp tục chạy
```

Scheduler được kích hoạt khi:

- Task sleep hoặc block I/O.
- Task gọi `schedule()`.
- Timer hoặc IRQ đánh thức task khác.
- Task có độ ưu tiên cao hơn trở thành runnable.
- Cần load balancing giữa CPU.

## 2.12. `rest_init()` và các task đầu tiên

```text
PID 0: idle task / swapper
PID 1: kernel_init → userspace init
PID 2: kthreadd
```

### PID 0

Khi không có task runnable:

```text
Idle task → WFI/WFE → chờ interrupt
```

### PID 2

`kthreadd` tạo các kernel thread như:

```text
kworker/*
ksoftirqd/*
rcu_*
watchdog/*
migration/*
```

## 2.13. Initcall

Các subsystem và driver đăng ký hàm khởi tạo bằng macro.

Ví dụ:

```c
static int __init my_driver_init(void)
{
    return platform_driver_register(&my_driver);
}
module_init(my_driver_init);
```

Mức initcall:

```text
early_initcall
pure_initcall
core_initcall
postcore_initcall
arch_initcall
subsys_initcall
fs_initcall
device_initcall
late_initcall
```

Mục tiêu: provider và subsystem được khởi tạo trước consumer.

## 2.14. Driver model và `probe()`

Luồng tổng quát:

```text
Device được đăng ký
  → Driver được đăng ký
  → Driver core match
  → Gọi probe()
```

Ví dụ platform driver:

```c
static int my_probe(struct platform_device *pdev)
{
    /* lấy reg, IRQ, clock, reset, GPIO */
    /* cấu hình phần cứng */
    /* đăng ký với subsystem */
    return 0;
}
```

## 2.15. Deferred probe

Nếu driver phụ thuộc provider chưa sẵn sàng:

```text
Consumer probe
  → yêu cầu clock/regulator/PHY
  → provider chưa probe
  → trả -EPROBE_DEFER
  → kernel thử lại sau
```

Log thường gặp:

```text
supplier not ready
deferred probe pending
error -517
```

## 2.16. VFS

VFS cung cấp giao diện chung:

```text
open/read/write/ioctl
       ↓
      VFS
       ├── ext4
       ├── UBIFS
       ├── SquashFS
       ├── NFS
       ├── procfs
       └── sysfs
```

Cấu trúc quan trọng:

| Cấu trúc | Vai trò |
|---|---|
| `super_block` | Filesystem đã mount |
| `inode` | Metadata file/thư mục |
| `dentry` | Tên và vị trí trong cây |
| `file` | File đang được mở |

## 2.17. Mount root filesystem

### Mount trực tiếp

```text
Kernel probe MMC
  → /dev/mmcblk0p2
  → mount ext4 tại /
  → exec /sbin/init
```

Các driver root storage và filesystem phải build-in nếu không có initramfs.

### Qua initramfs

```text
Kernel giải nén initramfs
  → chạy /init
  → load module/chọn slot/mount root thật
  → switch_root
  → chạy /sbin/init
```

## 2.18. System call

Ứng dụng gọi:

```c
read(fd, buffer, size);
```

Luồng:

```text
Application
  → libc wrapper
  → syscall instruction, ví dụ SVC
  → CPU chuyển user mode sang kernel mode
  → syscall entry
  → VFS/driver
  → trả kết quả
  → quay lại user mode
```

## 2.19. Ví dụ đọc cảm biến I2C

```text
Application read()
  → system call
  → character driver
  → I2C subsystem
  → I2C controller driver
  → hardware transaction
  → IRQ completion
  → wake_up task
  → read() trả dữ liệu
```

Khi chờ I/O:

```text
Task A sleep
  → scheduler chạy Task B
  → IRQ hoàn tất I2C
  → Task A trở lại runqueue
```

## 2.20. PID 1

Kernel thử chạy:

```text
/sbin/init
/etc/init
/bin/init
/bin/sh
```

Có thể debug bằng:

```text
init=/bin/sh
```

PID 1 có thể là:

- systemd.
- BusyBox init.
- SysV init.
- OpenRC.
- Chương trình riêng của sản phẩm.

## 2.21. Debug kernel boot

| Hiện tượng | Nguyên nhân thường gặp |
|---|---|
| Treo sau `Starting kernel...` | Sai DTB, load address, EL, cache/MMU, console |
| Không có early log | Sai UART, thiếu `earlycon` |
| Driver không probe | `compatible`, `status`, kernel config, dependency |
| `Waiting for root device` | Storage driver hoặc Device Tree sai |
| `VFS: Unable to mount root fs` | Thiếu filesystem driver, sai partition |
| `No working init found` | Thiếu init, sai ABI, thiếu dynamic linker |

Bootargs debug:

```text
earlycon ignore_loglevel loglevel=8 initcall_debug
```

## 2.22. Mã nguồn kernel nên đọc

```text
arch/arm64/kernel/head.S
arch/arm/kernel/head.S
init/main.c
drivers/of/fdt.c
drivers/of/platform.c
drivers/base/
kernel/sched/
kernel/irq/
mm/
fs/
init/do_mounts.c
init/initramfs.c
```

Luồng nghiên cứu:

```text
head.S
  → start_kernel()
  → setup_arch()
  → rest_init()
  → kernel_init()
  → do_initcalls()
  → probe driver
  → mount root
  → exec PID 1
```


---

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


---

# 4. Root File System – Rootfs

## 4.1. Rootfs là gì?

Root File System là filesystem được mount tại:

```text
/
```

Nó chứa userspace:

- PID 1: systemd hoặc BusyBox init.
- Shell và command.
- Shared library và dynamic linker.
- File cấu hình.
- Service và application.
- Kernel module và firmware.

```text
Linux Kernel
  → mount Rootfs tại /
  → exec /sbin/init
  → userspace hoạt động
```

Kernel và rootfs là hai thành phần khác nhau:

- Kernel quản lý phần cứng và tài nguyên.
- Rootfs cung cấp môi trường chạy phần mềm userspace.

## 4.2. Ba nghĩa của rootfs

### Cây thư mục

```text
rootfs/
├── bin
├── etc
├── lib
├── sbin
└── usr
```

### Filesystem image

```text
rootfs.ext4
rootfs.squashfs
rootfs.ubifs
rootfs.cpio.gz
rootfs.tar
```

### Filesystem đang chạy

```bash
findmnt /
```

Ví dụ:

```text
/  /dev/mmcblk0p2  ext4  rw
```

## 4.3. Luồng mount rootfs trực tiếp

Bootargs:

```text
console=ttyS0,115200 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait rw
```

Luồng:

```mermaid
flowchart TD
    A[Kernel khởi tạo clock/reset/pinctrl] --> B[MMC driver probe]
    B --> C[eMMC được phát hiện]
    C --> D[/dev/mmcblk0 và partition]
    D --> E[Kernel xử lý root=]
    E --> F[ext4 đọc superblock]
    F --> G[Mount tại /]
    G --> H[exec /sbin/init]
```

Nếu không dùng initramfs, driver storage và filesystem phải build-in:

```text
CONFIG_MMC=y
CONFIG_MMC_BLOCK=y
CONFIG_MMC_<SOC>=y
CONFIG_EXT4_FS=y
```

Không thể để driver cần đọc rootfs chỉ tồn tại dưới `/lib/modules` của chính rootfs chưa mount.

## 4.4. Kernel command line cho rootfs

| Tham số | Ý nghĩa |
|---|---|
| `root=` | Root device |
| `rootfstype=` | Loại filesystem |
| `rootflags=` | Mount options |
| `rootwait` | Chờ đến khi root device xuất hiện |
| `rootdelay=N` | Chờ cố định N giây |
| `ro` | Mount read-only |
| `rw` | Mount read-write |
| `init=` | Chương trình init trên rootfs cuối |
| `rdinit=` | Chương trình init trong initramfs |

Ví dụ ổn định hơn bằng PARTUUID:

```text
root=PARTUUID=72fa2c3e-02 rootwait rw
```

## 4.5. VFS và root mount

VFS cung cấp giao diện chung:

```text
Application
  → open/read/write
  → VFS
      ├── ext4
      ├── SquashFS
      ├── UBIFS
      ├── NFS
      └── tmpfs
```

Khi mount:

```text
Tìm filesystem type
  → mở block device/UBI volume
  → đọc metadata
  → tạo super_block
  → tìm root inode
  → tạo root dentry
  → gắn mount tại /
```

Cấu trúc:

| Cấu trúc | Vai trò |
|---|---|
| `file_system_type` | Một loại filesystem |
| `super_block` | Một filesystem đã mount |
| `inode` | Metadata file/thư mục |
| `dentry` | Tên và vị trí trong cây |
| `mount` | Một lần mount |

## 4.6. Initramfs

Initramfs là archive `cpio`, thường được nén:

```text
rootfs.cpio
rootfs.cpio.gz
rootfs.cpio.xz
```

Có thể:

- Nhúng vào kernel.
- Được bootloader nạp riêng.

Kernel giải nén vào RAM và chạy:

```text
/init
```

Cấu trúc tối thiểu:

```text
initramfs/
├── init
├── bin/busybox
├── dev
├── proc
├── sys
├── run
├── newroot
└── lib
```

Ví dụ `/init`:

```sh
#!/bin/sh
mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devtmpfs devtmpfs /dev
mount -t ext4 /dev/mmcblk0p2 /newroot
exec switch_root /newroot /sbin/init
```

## 4.7. Vai trò initramfs

- Load module trước khi mount root.
- Load firmware.
- Chờ storage.
- Attach UBI volume.
- Unlock dm-crypt.
- Chọn slot A/B.
- Recovery/factory reset.
- Mount NFS root.

Luồng:

```text
Kernel
  → giải nén initramfs
  → chạy /init
  → chuẩn bị root thật
  → mount tại /newroot
  → switch_root
  → chạy /sbin/init
```

## 4.8. `switch_root`

```bash
exec switch_root /newroot /sbin/init
```

Điều kiện:

- `/newroot` là mount point.
- `/newroot/sbin/init` tồn tại.
- Process hiện tại là PID 1.

`switch_root` thay root cũ bằng root mới và giải phóng phần initramfs không còn dùng.

## 4.9. Cấu trúc thư mục rootfs

```text
/
├── bin     Command thiết yếu
├── sbin    Công cụ quản trị và init
├── lib     Shared library và dynamic linker
├── etc     Cấu hình
├── dev     Device nodes
├── proc    procfs
├── sys     sysfs
├── run     Runtime state
├── tmp     File tạm
├── usr     Chương trình và dữ liệu chính
├── var     Log/cache/database
├── home    Dữ liệu user
└── data    Dữ liệu persistent của sản phẩm, tùy thiết kế
```

### `/proc`, `/sys`, `/dev`

Các thư mục này là mount point, dữ liệu không nằm sẵn trong image.

```bash
mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devtmpfs devtmpfs /dev
```

## 4.10. Rootfs tối thiểu

Cần có:

1. `/sbin/init` hoặc `/init`.
2. Shell hoặc application chính.
3. Dynamic linker và library nếu binary dynamic.
4. `/dev/console` hoặc devtmpfs.
5. Mount point `/proc`, `/sys`, `/dev`.
6. Permission và owner đúng.

Ví dụ BusyBox:

```text
rootfs/
├── bin/busybox
├── bin/sh -> busybox
├── sbin/init -> ../bin/busybox
├── etc/inittab
├── etc/init.d/rcS
├── dev/console
├── proc
└── sys
```

## 4.11. Static và dynamic binary

### Static

- Không cần shared library ngoài.
- Dễ dùng trong initramfs.
- File lớn hơn.

### Dynamic

Cần:

- Dynamic linker.
- libc.
- Các shared library phụ thuộc.

Kiểm tra:

```bash
file /sbin/init
readelf -l /sbin/init | grep interpreter
```

Nếu thiếu interpreter, có thể báo `No such file or directory` dù file init tồn tại.

## 4.12. ABI phải khớp

Phải khớp:

- CPU architecture.
- 32/64-bit.
- Endianness.
- Floating-point ABI.
- libc.
- Dynamic linker path.

Kiểm tra:

```bash
file rootfs/sbin/init
readelf -h rootfs/sbin/init
```

## 4.13. Quản lý `/dev`

### Device node tĩnh

```bash
mknod -m 600 dev/console c 5 1
mknod -m 666 dev/null c 1 3
```

### devtmpfs

```text
CONFIG_DEVTMPFS=y
CONFIG_DEVTMPFS_MOUNT=y
```

### mdev/udev

- BusyBox `mdev` cho hệ thống nhỏ.
- `systemd-udevd` cho hệ thống lớn.

## 4.14. Các filesystem phổ biến

### ext4

Dùng cho block device:

- eMMC.
- SD.
- SSD/NVMe.
- SATA/USB storage.

Ưu điểm:

- Read-write.
- Journaling.
- Tool hỗ trợ tốt.

### SquashFS

- Read-only.
- Nén.
- Phù hợp firmware immutable.

### EROFS

- Read-only.
- Hướng tới image hệ thống nén và hiệu suất đọc tốt.

### UBIFS

Dùng cho raw NAND qua UBI:

```text
Raw NAND → MTD → UBI → UBIFS
```

Ví dụ bootargs:

```text
ubi.mtd=rootfs root=ubi0:rootfs rootfstype=ubifs rw
```

### JFFS2

Phù hợp raw NOR/NAND nhỏ; không tối ưu bằng UBIFS trên flash lớn.

### NFS root

```text
Target board → Ethernet → NFS server
```

Bootargs:

```text
root=/dev/nfs nfsroot=192.168.1.10:/srv/nfs/rootfs,v3,tcp ip=dhcp
```

Rất thuận tiện khi phát triển.

## 4.15. Lựa chọn filesystem theo storage

| Storage | Filesystem phù hợp |
|---|---|
| eMMC/SD/SSD/NVMe | ext4, SquashFS, EROFS |
| Raw NAND | UBI + UBIFS |
| Raw NOR nhỏ | JFFS2 hoặc read-only image |
| RAM/recovery | initramfs |
| Phát triển qua mạng | NFS root |

Lưu ý: eMMC dùng giao diện block device, không dùng UBIFS trực tiếp.

## 4.16. SquashFS/EROFS + OverlayFS

Kiến trúc:

```text
Lower: SquashFS/EROFS read-only
Upper: ext4/UBIFS read-write
Work: cùng filesystem với upper
Merged: /
```

Mount:

```bash
mount -t squashfs /dev/mmcblk0p2 /lower
mount -t ext4 /dev/mmcblk0p3 /data
mkdir -p /data/upper /data/work
mount -t overlay overlay \
  -o lowerdir=/lower,upperdir=/data/upper,workdir=/data/work \
  /newroot
exec switch_root /newroot /sbin/init
```

### Copy-up

Khi sửa file ở lower:

```text
Đọc từ lower
  → copy file lên upper
  → sửa bản upper
```

### Whiteout

Khi xóa file chỉ tồn tại ở lower, OverlayFS tạo dấu hiệu che file thay vì sửa lower.

## 4.17. Rootfs read-only và data partition

Kiến trúc ổn định:

```text
/       → SquashFS/EROFS read-only
/run    → tmpfs
/tmp    → tmpfs
/var    → tmpfs hoặc partition riêng
/data   → ext4/UBIFS persistent
```

Phân loại dữ liệu:

```text
Firmware hệ thống → rootfs read-only
Config user        → /data/config
Database           → /data/database
Log persistent     → /data/log
Runtime state      → /run
Temporary file     → /tmp
```

## 4.18. A/B update

Partition ví dụ:

```text
p1 boot
p2 rootfs_a
p3 rootfs_b
p4 data
```

Luồng:

```text
Đang chạy A
  → ghi firmware mới vào B
  → xác thực B
  → boot thử B
      ├── thành công: xác nhận B
      └── lỗi: rollback A
```

Thường kết hợp:

- Boot count.
- Watchdog.
- Health check.
- Secure Boot.
- Read-only image.

## 4.19. Tạo rootfs BusyBox tối thiểu

```bash
make menuconfig
make CROSS_COMPILE=aarch64-linux-gnu-
make CROSS_COMPILE=aarch64-linux-gnu- install
```

Tạo thư mục:

```bash
mkdir -p rootfs/{dev,etc/init.d,proc,sys,tmp,run,mnt,root,var}
chmod 1777 rootfs/tmp
cp -a busybox/_install/* rootfs/
```

Tạo device node:

```bash
sudo mknod -m 600 rootfs/dev/console c 5 1
sudo mknod -m 666 rootfs/dev/null c 1 3
```

Đóng gói initramfs:

```bash
cd rootfs
find . -print0 | cpio --null -ov --format=newc | gzip -9 > ../rootfs.cpio.gz
```

## 4.20. Buildroot

Thư mục quan trọng:

```text
output/build   → source và build package
output/host    → host tools, cross compiler, sysroot
output/target  → cây rootfs gần hoàn chỉnh
output/images  → image để boot/flash
```

Các image:

```text
rootfs.ext4
rootfs.squashfs
rootfs.cpio
rootfs.ubifs
ubi.img
```

Nên dùng output trong `output/images` cho target cuối.

## 4.21. Yocto

Luồng:

```text
Recipe
  → package
  → install package vào IMAGE_ROOTFS
  → rootfs postprocess
  → do_image_*
  → filesystem image
```

Cấu hình:

```bitbake
IMAGE_INSTALL:append = " my-app openssh"
IMAGE_FSTYPES = "ext4 squashfs tar.gz"
```

## 4.22. Rootfs, sysroot và SDK

| Thành phần | Mục đích |
|---|---|
| Rootfs | Chạy trên target |
| Sysroot | Header/library để cross-compile |
| SDK | Cross compiler + sysroot + build tools |

```text
SDK
  ├── cross compiler
  └── sysroot
       → build application
       → package
       → đưa vào rootfs
```

## 4.23. Quan hệ với Device Tree

```text
Device Tree enable MMC
  → clock/reset/pinctrl đúng
  → MMC driver probe
  → /dev/mmcblk0 xuất hiện
  → kernel mount rootfs
```

Nếu Device Tree sai, có thể xuất hiện lỗi rootfs giả:

```text
Waiting for root device /dev/mmcblk0p2...
```

## 4.24. Kernel module và firmware

Module:

```text
/lib/modules/$(uname -r)/
```

Phiên bản module phải khớp kernel.

Firmware:

```text
/lib/firmware/
```

Nếu driver cần firmware trước khi rootfs chính sẵn sàng, firmware phải nằm trong initramfs hoặc được nhúng vào kernel.

## 4.25. Lỗi thường gặp

### `Waiting for root device`

- Sai `root=`.
- Storage driver chưa build-in.
- Device Tree sai.
- Thiếu clock/reset/pinctrl/regulator.

### `VFS: Cannot open root device`

- Root device không tồn tại.
- Sai partition.

### `VFS: Unable to mount root fs`

- Thiếu filesystem driver.
- Sai `rootfstype`.
- Filesystem hỏng.

### `No working init found`

- Thiếu `/sbin/init`.
- Sai permission.
- Sai architecture.
- Thiếu dynamic linker/library.

### `Exec format error`

- Binary sai architecture.
- Script thiếu shebang.

### `Read-only file system`

- Rootfs là SquashFS/EROFS.
- Filesystem được mount `ro`.

## 4.26. Lệnh debug

```bash
cat /proc/cmdline
findmnt /
lsblk -f
blkid
cat /proc/partitions
cat /proc/filesystems
df -hT
ps -p 1 -o pid,comm,args
file /sbin/init
readelf -l /sbin/init | grep interpreter
uname -r
ls /lib/modules/$(uname -r)
```

Trong initramfs có thể thử mount thủ công:

```bash
mount -t ext4 /dev/mmcblk0p2 /newroot
ls -l /newroot/sbin/init
exec switch_root /newroot /sbin/init
```

## 4.27. Luồng tổng hợp

```text
Build packages
  → tạo cây rootfs
  → thêm init/config/application/library
  → đóng gói image
  → ghi lên storage hoặc initramfs
  → kernel phát hiện root device
  → mount tại /
  → exec PID 1
  → start service
  → application hoạt động
```

## 4.28. Kiến trúc đề xuất cho sản phẩm embedded

```text
Boot/FIT partition
  + Rootfs A/B dạng SquashFS hoặc EROFS read-only
  + Data partition ext4/UBIFS read-write
  + tmpfs cho /run và /tmp
  + OverlayFS nếu cần sửa cây root
  + Secure Boot và image verification
  + Watchdog và rollback
```

