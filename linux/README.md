# Bộ tài liệu kiến trúc khởi động Embedded Linux

## Mục tiêu

Bộ tài liệu này trình bày chuỗi khởi động của một hệ thống Embedded Linux từ lúc SoC được cấp nguồn đến khi ứng dụng userspace hoạt động. Nội dung được chia thành bốn thành phần chính:

1. **Bootloader**, lấy U-Boot làm ví dụ.
2. **Linux Kernel**.
3. **Device Tree**.
4. **Root File System – Rootfs**.

## Cấu trúc tài liệu

| Tài liệu | Nội dung |
|---|---|
| [01_bootloader_uboot.md](01_bootloader_uboot.md) | Boot ROM, SPL/TPL, U-Boot proper, relocation, boot image và handoff sang kernel |
| [02_linux_kernel.md](02_linux_kernel.md) | Entry assembly, MMU, `start_kernel()`, scheduler, interrupt, driver, VFS và PID 1 |
| [03_device_tree.md](03_device_tree.md) | DTS/DTSI/DTB, phandle, provider-consumer, kernel parsing, device-driver matching |
| [04_root_file_system.md](04_root_file_system.md) | Rootfs, initramfs, mount root, PID 1, ext4, SquashFS, UBIFS, OverlayFS và A/B update |

## Luồng tổng thể

```mermaid
flowchart TD
    A[Power-on / Reset] --> B[SoC Boot ROM]
    B --> C[SPL / TPL / FSBL]
    C --> D[Trusted Firmware / OP-TEE - tùy chọn]
    D --> E[U-Boot proper]
    C --> E
    E --> F[Linux Kernel]
    E --> G[Device Tree Blob]
    E --> H[Initramfs - tùy chọn]
    G --> F
    H --> F
    F --> I[Mount Rootfs]
    I --> J[PID 1: systemd / BusyBox init]
    J --> K[Services và ứng dụng]
```

## Quan hệ giữa bốn thành phần

```text
Bootloader
  ├── Khởi tạo phần cứng tối thiểu
  ├── Nạp Kernel
  ├── Nạp Device Tree
  ├── Có thể nạp initramfs
  └── Chuyển quyền điều khiển cho Kernel

Linux Kernel
  ├── Khởi tạo CPU, MMU, memory, IRQ, scheduler
  ├── Đọc Device Tree
  ├── Probe driver và tạo thiết bị
  ├── Mount Rootfs
  └── Chạy PID 1

Device Tree
  ├── Mô tả phần cứng
  ├── Địa chỉ thanh ghi, IRQ, clock, reset, GPIO
  └── Liên kết thiết bị với driver qua compatible

Rootfs
  ├── Cung cấp userspace
  ├── Chứa init, shell, library, service, application
  └── Có thể là ext4, SquashFS, UBIFS, NFS hoặc initramfs
```

## Trình tự nghiên cứu đề xuất

1. Đọc toàn bộ `README.md` để hiểu chuỗi boot.
2. Nghiên cứu Bootloader và thực hành U-Boot shell.
3. Nghiên cứu Kernel boot log từ `Starting kernel...` đến khi PID 1 chạy.
4. So sánh file DTS với cây thực tế tại `/sys/firmware/devicetree/base`.
5. Tạo một rootfs BusyBox tối thiểu và boot bằng initramfs.
6. Sau đó chuyển sang rootfs ext4 hoặc SquashFS + OverlayFS.

## Bài thực hành tổng hợp

- Build U-Boot và dừng ở U-Boot shell.
- Nạp `Image`, `board.dtb` và `rootfs.cpio.gz` thủ công.
- Boot với `earlycon loglevel=8`.
- Sửa một node UART trong Device Tree và quan sát driver probe.
- Tạo rootfs BusyBox tối thiểu.
- Boot rootfs trực tiếp từ eMMC/SD.
- Tạo rootfs SquashFS read-only kết hợp OverlayFS.

