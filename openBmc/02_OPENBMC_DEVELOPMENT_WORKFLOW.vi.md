# Quy trình phát triển tính năng OpenBMC

## 1. Bắt đầu từ thiết kế thay đổi

Trước khi viết recipe hoặc patch, trả lời bốn câu hỏi:

1. Tính năng có bắt buộc chạy trong process/project hiện có không?
2. Project hiện có đã hỗ trợ cấu hình để đạt mục tiêu chưa?
3. Tính năng có thể tách thành service hoặc tool độc lập không?
4. Thay đổi áp dụng cho mọi machine hay chỉ một sản phẩm?

Kết quả quyết định cách tích hợp:

| Nhu cầu | Cách phù hợp |
|---|---|
| Sửa logic của project có sẵn | Patch qua `.bbappend`, ưu tiên upstream nếu dùng chung. |
| Thêm daemon/tool độc lập | Recipe mới, service unit và package riêng. |
| Thêm policy/config/data | `.bbappend` và file cấu hình. |
| Chỉ thay build flag/dependency | Điều chỉnh biến trong `.bbappend`. |
| Chọn package theo sản phẩm | Machine config, distro config hoặc packagegroup. |

## 2. Luồng A: sửa project có sẵn bằng patch

Mẫu cấu trúc:

```text
recipes-category/<recipe>_%.bbappend
recipes-category/<recipe>/0001-description.patch
```

Append tối thiểu:

```bitbake
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
SRC_URI:append = " file://0001-description.patch"
```

Phù hợp khi thay đổi phải nằm trong bmcweb, U-Boot, kernel hoặc daemon có sẵn.
Patch nên nhỏ, có commit message rõ, `Signed-off-by` nếu dự án yêu cầu và
`Upstream-Status` theo policy của layer.

Rủi ro chính:

- Upstream thay đổi làm patch không áp dụng.
- Patch lớn che giấu một subsystem mới đáng lẽ nên tách riêng.
- Nhiều layer sửa cùng vùng source gây xung đột thứ tự.

Kiểm tra:

```bash
bitbake -C unpack -c patch <recipe>
bitbake <recipe>
```

## 3. Luồng B: tạo recipe/service riêng

Mẫu cấu trúc:

```text
recipes-category/product-agent_1.0.bb
recipes-category/product-agent/
├── product-agent.cpp
├── meson.build
└── product-agent.service
```

Recipe khái niệm:

```bitbake
SUMMARY = "Product agent"
LICENSE = "<license>"

SRC_URI = " \
    file://product-agent.cpp \
    file://meson.build \
    file://product-agent.service \
"

S = "${UNPACKDIR}"

DEPENDS = "<build-time-dependencies>"
RDEPENDS:${PN} = "<runtime-dependencies>"

inherit meson pkgconfig systemd
SYSTEMD_SERVICE:${PN} = "product-agent.service"
```

Phù hợp khi tính năng có boundary rõ, giao tiếp bằng D-Bus/sysfs/file/API và có
thể được restart, test, update độc lập.

Phải kiểm tra ba lớp:

1. Recipe tạo binary/service trong `${D}`.
2. File được gán vào đúng package qua `FILES:*` nếu default không đủ.
3. Package được cài vào image hoặc packagegroup.

## 4. Luồng C: thêm config hoặc policy

Nếu chương trình đã hỗ trợ file cấu hình, không nên patch C/C++ chỉ để thay dữ
liệu. Dùng `.bbappend` để bổ sung:

- Sensor/inventory configuration.
- systemd unit hoặc drop-in.
- PAM policy.
- JSON/YAML mapping.
- Kernel/U-Boot config fragment.

Áp dụng override để ngăn config của emulator đi vào board thật:

```bitbake
SRC_URI:append:<machine> = " file://emulator-only.cfg"
```

## 5. Luồng D: compile thủ công

Recipe nhỏ có thể tự định nghĩa `do_compile` và `do_install`, nhưng vẫn phải
dùng toolchain/flags của Yocto:

```bitbake
do_compile() {
    ${CXX} ${CPPFLAGS} ${CXXFLAGS} -fPIC -shared \
        -o module.so module.cpp ${LDFLAGS} <libraries>
}

do_install() {
    install -d ${D}<target-directory>
    install -m 0755 module.so ${D}<target-directory>/module.so
}
```

Không gọi trực tiếp compiler của host như `g++`, và không bỏ qua
`${CPPFLAGS}`, `${CXXFLAGS}`, `${LDFLAGS}`.

## 6. Phát triển bằng `devtool`

`devtool` phù hợp để sửa source của recipe có sẵn trong workspace có quản lý:

```bash
source oe-init-build-env <build-dir>
devtool modify <recipe>
devtool build <recipe>
```

Sau khi kiểm thử:

```bash
cd <build-dir>/workspace/sources/<recipe>
git add <files>
git commit -s -m "subsystem: describe change"

cd <build-dir>
devtool finish <recipe> <target-layer>
```

`workspace/sources` vẫn là vùng phát triển tạm. Hoàn tất công việc chỉ khi
thay đổi đã được đưa về layer dưới dạng patch/metadata và build được khi không
còn workspace override.

## 7. Quy trình chuẩn từ yêu cầu đến bàn giao

```text
1. Xác định yêu cầu và threat/behavior model
2. Chọn integration pattern
3. Xác định layer, recipe, machine và image bị ảnh hưởng
4. Phát triển bằng devtool hoặc recipe local
5. Unit test / static check
6. Kiểm tra parse và do_patch/do_compile
7. Kiểm tra do_install và package contents
8. Build image
9. Test trên QEMU hoặc target
10. Test lỗi, rollback và recovery
11. Đưa thay đổi lâu dài về layer
12. Review tài liệu, key/config và secret exposure
```

## 8. Kiểm tra theo tầng

| Tầng | Câu hỏi | Công cụ gợi ý |
|---|---|---|
| Parse | Append/override có hiệu lực? | `bitbake-layers`, `bitbake -e`. |
| Patch | Patch áp dụng sạch? | `bitbake -C unpack -c patch`. |
| Compile | Đúng toolchain và dependency? | `bitbake <recipe>`, task log. |
| Install | File có trong `${D}`? | `bitbake -c install -f`, inspect image dir. |
| Package | File thuộc package nào? | `oe-pkgdata-util`, packages-split. |
| Image | Package/artifact có trong firmware? | manifest, rootfs, deploy dir. |
| Runtime | Service/API/boot flow hoạt động? | systemd, journal, functional test. |
| Security | Fail-closed và negative test? | image tamper, auth failure, recovery test. |

## 9. Definition of Done

Một thay đổi OpenBMC chỉ nên được coi là hoàn tất khi:

- Build sạch từ metadata được commit, không phụ thuộc `tmp/work`/workspace.
- Có scope machine/distro rõ ràng.
- Package và runtime dependency đầy đủ.
- Có positive test và negative test phù hợp.
- Không chứa private key, mật khẩu hoặc đường dẫn cá nhân.
- Có hướng dẫn cấu hình, kiểm thử và khôi phục.
- Các giới hạn của QEMU/demo được ghi rõ nếu chưa kiểm chứng trên phần cứng.

