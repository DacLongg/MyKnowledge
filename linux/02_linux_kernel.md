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

