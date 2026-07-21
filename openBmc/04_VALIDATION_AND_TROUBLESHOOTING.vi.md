# Kiểm thử và xử lý sự cố Yocto/OpenBMC

## 1. Nguyên tắc

Debug theo tầng từ metadata tới runtime. Không bắt đầu bằng cách xóa toàn bộ
cache vì thao tác đó vừa tốn thời gian vừa che mất nguyên nhân thật.

```text
Layer discovery
   ↓
Metadata expansion
   ↓
Task execution
   ↓
Install/package
   ↓
Image composition
   ↓
Boot artifact
   ↓
Runtime behavior
```

## 2. Kiểm tra layer và recipe

```bash
bitbake-layers show-layers
bitbake-layers show-recipes | rg '<recipe>'
bitbake-layers show-appends | rg '<recipe>'
```

Nếu append không xuất hiện, kiểm tra:

- Layer có trong `bblayers.conf`.
- `BBFILES` quét tới vị trí file.
- Tên `<recipe>_<version>.bbappend` khớp recipe.
- Layer tương thích với release đang dùng.

## 3. Kiểm tra giá trị metadata cuối cùng

```bash
bitbake -e <recipe> | rg '^OVERRIDES=|^SRC_URI=|^FILESPATH='
bitbake -e <image> | rg '^IMAGE_INSTALL=|<package>'
```

Khi một biến không đúng, kiểm tra lịch sử gán biến trong output `bitbake -e`
thay vì chỉ đọc một file `.bbappend`; nhiều layer có thể cùng thay đổi biến.

Các lỗi phổ biến:

- `:append` thiếu khoảng trắng.
- Override không active hoặc sai cú pháp cho release.
- `FILESEXTRAPATHS` trỏ sai thư mục.
- Assignment ở layer khác ghi đè giá trị dự kiến.

## 4. Kiểm tra task và log

```bash
bitbake -C unpack -c patch <recipe>
bitbake <recipe>
bitbake -c listtasks <recipe>
```

Đọc `log.do_<task>` và `run.do_<task>` trong workdir của recipe. Dùng:

```bash
bitbake -e <recipe> | rg '^WORKDIR=|^T='
```

để lấy path thực tế, tránh hardcode layout `tmp/work`.

## 5. Kiểm tra install, package và image

Ba câu hỏi khác nhau:

1. `do_install` có đưa file vào `${D}` không?
2. `do_package` gán file vào package nào?
3. Image có cài package đó không?

Công cụ hữu ích:

```bash
oe-pkgdata-util list-pkgs | rg '<name>'
oe-pkgdata-util list-pkg-files <package>
oe-pkgdata-util find-pkg <installed-path>
```

Kiểm tra image manifest trong deploy directory và rootfs staging khi cần.
Nếu recipe build được nhưng file không có trên target, nguyên nhân thường nằm ở
`FILES:*`, package split hoặc image dependency, không phải compiler.

## 6. Kiểm tra boot artifact

Xác nhận QEMU/board đang dùng artifact vừa build:

- So sánh timestamp, size, checksum hoặc build ID.
- Xóa/reset state của emulator theo cách script hỗ trợ.
- Không tạo bad image từ một `.mtd` cũ.
- Xác định đúng offset/partition trước khi fault injection.
- Giữ bản image gốc để recovery.

Với FIT image, dùng tool được build cùng U-Boot/BSP khi có thể:

```bash
dumpimage -l <fit-image>
fdtget <u-boot-dtb> /signature/<key-node> required
```

Tên node và tool path phụ thuộc BSP; inspect FIT/DTB trước khi viết script.

## 7. Ma trận kiểm thử Verified Boot

| Trường hợp | Thay đổi | Kết quả mong đợi |
|---|---|---|
| Image hợp lệ | Không | Signature hợp lệ, boot tiếp. |
| Payload bị sửa | Đổi byte trong kernel/ramdisk/FDT | Hash/signature fail, không boot payload. |
| Signature bị sửa | Đổi byte signature | Signature fail dù payload còn nguyên. |
| Sai key | Ký bằng private key khác | Không khớp root key, bị từ chối. |
| Thiếu signature | Xóa signature cần thiết | Bị từ chối nếu policy `required` đúng. |
| Boot fail | Gây lỗi load/verify | Không rơi vào console không bảo vệ. |
| Recovery | Boot image recovery hợp lệ | Chỉ recovery đã xác thực được chạy. |

Fault injection chỉ được thực hiện trên bản sao có path/size/offset đã xác nhận.
Trên board thật, chuẩn bị recovery trước khi ghi flash.

## 8. Ma trận kiểm thử bootloader console

- Không bấm phím: autoboot hoạt động bình thường.
- Bấm phím: yêu cầu xác thực hoặc thực hiện policy đã thiết kế.
- Nhập sai: không vào shell, không lộ secret.
- Nhập đúng: quyền được cấp đúng phạm vi.
- Boot command fail: vẫn không bypass vào CLI.
- Reboot: session unlock không tồn tại ngoài ý muốn.
- Environment: không thể đổi `verify`, key hoặc boot path trái policy.
- Recovery/debug build: có dấu hiệu nhận diện và lifecycle control rõ.

## 9. Ma trận kiểm thử PAM/rate limiting

Thực hiện trên từng service dùng PAM:

- Serial login.
- SSH.
- Web/API như bmcweb.
- LDAP/external provider nếu có.

Test tối thiểu:

1. Dưới threshold: login sai bị từ chối nhưng chưa lock.
2. Vượt threshold: preauth chặn trong đúng thời gian.
3. Hết hạn: được thử lại.
4. Login đúng: counter reset theo policy.
5. Request đồng thời: state không hỏng hoặc mất update.
6. User A bị lock không làm user B bị lock ngoài ý muốn.
7. Reboot: state volatile/persistent đúng thiết kế.
8. Disk/state lỗi: module fail theo policy đã định.
9. Có maximum delay/recovery path.
10. Log đủ điều tra nhưng không lộ password.

## 10. Triệu chứng và hướng điều tra

| Triệu chứng | Kiểm tra đầu tiên |
|---|---|
| Patch file not found | `FILESPATH`, `SRC_URI`, vị trí file. |
| Append không có tác dụng | `show-appends`, tên recipe/version, layer. |
| Override không chạy | `OVERRIDES`, machine hiện tại, cú pháp override. |
| Recipe build nhưng target thiếu file | `${D}`, `FILES:*`, package manifest, image install. |
| Build không chạy lại | Task signature/input và sstate, không xóa cache ngay. |
| QEMU treo khi crypto verify | Hardware acceleration/emulation và log U-Boot. |
| Image sửa vẫn boot | Enforcement, required key, artifact/offset thực tế. |
| Verify fail rồi có shell | Boot-failure path và console policy. |
| Rate limit chỉ tác dụng ở một service | PAM stack riêng của từng service. |
| Login đúng vẫn bị khóa | Thứ tự/control flag PAM và `authsucc` flow. |

## 11. Bằng chứng cần lưu cho mỗi lần kiểm thử

- Git revision của các layer.
- Machine, distro, image target và build configuration.
- Hash/build ID của artifact đã boot.
- Metadata quan trọng sau expansion.
- Log task lỗi hoặc boot/runtime log.
- Case test, input, expected result và actual result.
- Trạng thái QEMU hay board trước test.
- Giới hạn chưa kiểm chứng trên hardware.

Một test chỉ đáng tin khi có thể xác định chính xác code, metadata và artifact
nào đã được sử dụng.

