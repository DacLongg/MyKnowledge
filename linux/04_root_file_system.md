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

