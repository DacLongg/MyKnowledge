# Bộ tài liệu kỹ thuật Yocto/OpenBMC

## Mục tiêu

Bộ tài liệu này trình bày cách hiểu, phát triển, bảo mật và kiểm thử một hệ
thống OpenBMC được xây dựng bằng Yocto Project. Nội dung chính được viết theo
hướng tổng quát, không phụ thuộc vào một bo mạch, nhà sản xuất hoặc thư mục
build cụ thể.

Các ví dụ dùng tên như `<machine>`, `<recipe>`, `<layer>` và `<build-dir>`.
Khi áp dụng, thay chúng bằng giá trị của dự án. Những lệnh dành riêng cho
`lannister-qemu` được giữ trong nhóm **case study** ở cuối mục lục.

## Đối tượng đọc

- Kỹ sư mới bắt đầu với Yocto/OpenBMC.
- Người cần thêm recipe, patch, service hoặc cấu hình vào một layer riêng.
- Người triển khai Verified Boot, bảo vệ U-Boot console hoặc kiểm soát đăng nhập.
- Người cần một quy trình kiểm thử có thể lặp lại trên QEMU và phần cứng thật.

## Cấu trúc tài liệu

| Thứ tự | Tài liệu | Nội dung chính |
|---|---|---|
| 1 | [Nền tảng Yocto/OpenBMC](01_YOCTO_OPENBMC_FOUNDATION.vi.md) | Kiến trúc layer, metadata, task graph, package và image. |
| 2 | [Quy trình phát triển](02_OPENBMC_DEVELOPMENT_WORKFLOW.vi.md) | Chọn patch, recipe, config; dùng `devtool`; đưa thay đổi vào image. |
| 3 | [Kiến trúc bảo mật](03_OPENBMC_SECURITY_ARCHITECTURE.vi.md) | Chuỗi tin cậy, Verified Boot, khóa ký, U-Boot console và PAM. |
| 4 | [Kiểm thử và xử lý sự cố](04_VALIDATION_AND_TROUBLESHOOTING.vi.md) | Kiểm thử theo tầng, truy vết metadata, artifact và lỗi runtime. |
| 5 | [Thuật ngữ và quy ước](05_GLOSSARY_AND_CONVENTIONS.vi.md) | Thuật ngữ chung và placeholder dùng trong tài liệu. |

Nên đọc tuần tự lần đầu. Khi đã quen, có thể dùng bảng quyết định trong chương
2 và ma trận kiểm thử trong chương 4 như tài liệu tra cứu nhanh.

## Mô hình tổng thể

```text
Yêu cầu sản phẩm
      │
      ▼
Thiết kế thay đổi
  ├── patch project có sẵn
  ├── recipe/service mới
  ├── config/data mới
  └── thay đổi policy hoặc image
      │
      ▼
Layer và metadata Yocto
      │
      ▼
BitBake: fetch → unpack → patch → configure → compile → install → package
      │
      ▼
Image: bootloader + firmware/kernel + rootfs
      │
      ▼
Kiểm thử build → artifact → boot → chức năng → bảo mật → recovery
```

## Hai phạm vi bảo mật cần phân biệt

Tài liệu dùng hai thuật ngữ có liên quan nhưng không đồng nhất:

- **UEFI Secure Boot**: cơ chế chuẩn UEFI dùng cơ sở dữ liệu khóa/chứng thư
  (`PK`, `KEK`, `db`, `dbx`) để kiểm tra phần mềm UEFI.
- **U-Boot Verified Boot**: U-Boot xác minh chữ ký của FIT image, kernel,
  ramdisk hoặc device tree bằng public key được neo trong thành phần tin cậy.

Cả hai đều dùng hash và chữ ký số để bảo vệ tính toàn vẹn/xác thực, nhưng định
dạng image, nơi lưu khóa và chuỗi tin cậy khác nhau. Tài liệu tổng quát về UEFI
nằm tại [Secure Boot](../SecureBoot.md); chương bảo mật OpenBMC tập trung vào
Verified Boot và cách nối nó vào toàn bộ boot chain.

## Case study triển khai

Các file dưới đây ghi lại chi tiết của một cấu hình cụ thể. Chúng hữu ích để
tham khảo lệnh thực tế, nhưng không nên được xem là thiết kế mặc định cho mọi
sản phẩm:

| Case study | Phạm vi |
|---|---|
| [Build flow Lannister](YOCTO_BITBAKE_BUILD_FLOW.vi.md) | Đường dẫn, machine và artifact cụ thể. |
| [BitBake tìm metadata](YOCTO_METADATA_FILE_DISCOVERY.vi.md) | Ví dụ `.bbappend`, override và recipe cụ thể. |
| [Các luồng patch/module](YOCTO_DEVELOPMENT_FLOWS_PATCH_MODULE.vi.md) | Ví dụ bmcweb, thermal control và PAM. |
| [Verified Boot trên QEMU](SECURE_BOOT_QEMU_DEMO.vi.md) | Signed FIT RSA và fault injection. |
| [Bảo vệ U-Boot prompt](UBOOT_AST_PROMPT_PASSWORD.vi.md) | Patch bảo vệ các đường vào `ast#`. |
| [Giới hạn đăng nhập](LOGIN_RATE_LIMIT.vi.md) | PAM module và policy demo. |

## Nguyên tắc sử dụng tài liệu

1. Bắt đầu từ yêu cầu và threat model, không bắt đầu từ một patch có sẵn.
2. Tách **nguyên tắc chung** khỏi **giá trị cấu hình của sản phẩm**.
3. Không sửa trực tiếp `tmp/work`; thay đổi lâu dài phải nằm trong layer.
4. Không đưa private key production hoặc mật khẩu mẫu vào source control.
5. Mỗi thay đổi phải được kiểm tra ở cả metadata, package/image và runtime.
6. Thử nghiệm QEMU không thay thế kiểm thử root of trust trên phần cứng thật.

