# Thuật ngữ và quy ước

## 1. Placeholder dùng trong tài liệu

| Placeholder | Thay bằng |
|---|---|
| `<repo-root>` | Thư mục gốc của source OpenBMC. |
| `<build-dir>` | Build directory đã khởi tạo. |
| `<layer>` | Layer chứa thay đổi của sản phẩm. |
| `<machine>` | Giá trị `MACHINE` đang build. |
| `<recipe>` | Tên recipe/`PN`. |
| `<image>` | Image target, ví dụ một OpenBMC image recipe. |
| `<package>` | Package runtime được tạo bởi recipe. |
| `<target>` | QEMU instance hoặc phần cứng thật. |

Lệnh có placeholder là mẫu khái niệm, không nên copy nguyên mà chưa thay giá trị.

## 2. Thuật ngữ Yocto/BitBake

| Thuật ngữ | Ý nghĩa ngắn |
|---|---|
| Layer | Tập hợp metadata theo một phạm vi chức năng/sản phẩm. |
| Recipe | Mô tả cách lấy source, build, install và package. |
| Append | Metadata bổ sung cho recipe ở layer khác. |
| Task | Đơn vị thực thi như fetch, patch, compile, install. |
| Override | Điều kiện làm metadata có hiệu lực theo machine/distro/context. |
| Workdir | Khu vực build tạm của một recipe. |
| Sstate | Cache output task theo signature input. |
| Package | Đơn vị phần mềm được cài vào rootfs. |
| Image | Firmware/rootfs/artifact được tạo từ package và task image. |
| BSP | Bootloader, kernel, driver và cấu hình nền tảng phần cứng. |

## 3. Thuật ngữ bảo mật

| Thuật ngữ | Ý nghĩa ngắn |
|---|---|
| Root of trust | Điểm tin cậy ban đầu không thể bị thay thế theo threat model. |
| Chain of trust | Chuỗi thành phần xác minh thành phần kế tiếp. |
| Hash | Dấu vân tay cố định của dữ liệu. |
| Private key | Khóa bí mật dùng tạo chữ ký. |
| Public key | Khóa dùng xác minh chữ ký. |
| Signature | Bằng chứng mật mã gắn nội dung với private key. |
| Secure Boot | Tên thường dùng cho boot có xác minh; chính xác hơn có thể chỉ UEFI. |
| Verified Boot | Xác minh tính toàn vẹn/xác thực của boot artifact. |
| FIT | Định dạng image tree của U-Boot. |
| OTP/eFuse | Vùng cấu hình/key một lần hoặc có lifecycle hạn chế trên SoC. |
| Fail-closed | Khi kiểm tra lỗi, hệ thống từ chối thay vì tiếp tục không an toàn. |
| Recovery | Luồng khôi phục có kiểm soát và được xác thực. |

## 4. Phân biệt một số khái niệm

### Build dependency và runtime dependency

- `DEPENDS`: thành phần cần khi compile/configure và populate sysroot.
- `RDEPENDS`: package cần có trên target khi chạy.

### `${D}` và rootfs

- `${D}`: staging root của riêng recipe trong `do_install`.
- Rootfs: filesystem tổng hợp của image sau khi package manager cài package.

### Hash và encryption

- Hash không có khóa và không đảo ngược để lấy dữ liệu gốc.
- Encryption bảo mật nội dung và có thao tác decrypt bằng khóa phù hợp.
- Signature bảo vệ tính xác thực/toàn vẹn, không che nội dung.

### UEFI Secure Boot và U-Boot Verified Boot

- UEFI Secure Boot dùng quy tắc/chứng thư và database chuẩn UEFI.
- U-Boot Verified Boot thường dùng FIT signature và public key trong control FDT.
- Nguyên lý mật mã giống nhau, cơ chế quản trị và định dạng không giống nhau.

## 5. Quy ước trạng thái tài liệu

- **Tài liệu chung**: mô tả nguyên lý và dùng placeholder.
- **Case study**: ghi lại một triển khai cụ thể, có thể chứa đường dẫn/tên machine.
- **Demo**: chứng minh một phần của cơ chế, không mặc nhiên đại diện production.
- **Production note**: yêu cầu cần đánh giá theo threat model và quy trình sản phẩm.

