# Nền tảng Yocto và OpenBMC

## 1. Mục tiêu chương

Chương này giải thích mô hình build tổng quát của Yocto/OpenBMC: BitBake tìm
metadata ở đâu, biến metadata thành task graph như thế nào, và vì sao một
binary chỉ xuất hiện trong image sau khi đã đi qua package.

## 2. Các thành phần chính

### OpenBMC

OpenBMC là một Linux distribution dành cho Baseboard Management Controller
(BMC). Một sản phẩm thường kết hợp:

- Thành phần chung của OpenBMC: D-Bus interface, bmcweb, phosphor services.
- BSP của SoC: kernel, U-Boot, device tree và driver.
- Layer của board/vendor: machine config, policy, inventory, sensor và patch.

### Yocto Project và BitBake

Yocto cung cấp mô hình tạo Linux distribution có thể lặp lại. BitBake là
engine đọc metadata, giải dependency và chạy task.

```text
source code + layer metadata + build configuration
                       │
                       ▼
                BitBake task graph
                       │
                       ▼
              packages + SDK + images
```

### Layer

Layer là đơn vị tổ chức metadata. Cấu trúc phổ biến:

```text
meta-product/
├── conf/
│   ├── layer.conf
│   └── machine/
├── recipes-bsp/
├── recipes-core/
├── recipes-extended/
├── recipes-phosphor/
├── classes/
└── files hoặc thư mục theo tên recipe
```

Layer chỉ tham gia build khi được liệt kê trong `<build-dir>/conf/bblayers.conf`.
Mỗi layer dùng `conf/layer.conf` để khai báo collection, pattern file và khả
năng tương thích với release.

## 3. Metadata cơ bản

| Loại | Vai trò |
|---|---|
| `.bb` | Recipe gốc: source, dependency, task build, install và package. |
| `.bbappend` | Bổ sung hoặc thay đổi recipe nằm ở layer khác. |
| `.bbclass` | Logic dùng chung được nạp bằng `inherit`. |
| `.inc`/`.conf` | Cấu hình hoặc metadata được chia sẻ. |
| `.patch` | Thay đổi source sau `do_unpack`, trước khi compile. |
| Config/data | Service unit, JSON, YAML, certificate, device config, fragment. |
| Machine config | Đặc tả phần cứng và policy theo machine. |

### Recipe và append

Recipe `example_1.0.bb` tạo package từ một nguồn cụ thể. File
`example_%.bbappend` có thể bổ sung cho nhiều phiên bản của recipe `example`.

Tên append phải khớp tên/version recipe. Kiểm tra bằng:

```bash
bitbake-layers show-recipes | rg '<recipe>'
bitbake-layers show-appends | rg '<recipe>'
```

### `SRC_URI`, `FILESPATH` và `FILESEXTRAPATHS`

`SRC_URI` mô tả input của recipe: Git repository, tarball, patch hoặc file
local. Với `file://`, BitBake tìm file qua `FILESPATH`.

Mẫu thường gặp trong `.bbappend`:

```bitbake
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"

SRC_URI:append = " \
    file://0001-change-behavior.patch \
    file://product.cfg \
"
```

`THISDIR` là thư mục chứa append; `PN` thường là tên package chính. Có thể xem
giá trị sau khi parse bằng:

```bash
bitbake -e <recipe> | rg '^SRC_URI=|^FILESPATH='
```

## 4. Quá trình parse metadata

```text
bblayers.conf
   ↓
conf/layer.conf của từng layer
   ↓
BBFILES quét .bb và .bbappend
   ↓
parse recipe, class, include và config
   ↓
áp dụng override và phép biến đổi biến
   ↓
tạo dependency/task graph
   ↓
thực thi task cần thiết
```

BitBake không xử lý metadata như một shell script chạy tuần tự. Nó tạo một
datastore cho từng context rồi tính giá trị cuối cùng của biến.

Các phép gán phổ biến:

```bitbake
VAR = "value"
VAR ?= "default-if-unset"
VAR += " token"
VAR:append = " raw-append"
VAR:prepend = "prefix "
VAR:remove = "token-to-remove"
VAR:append:<override> = " conditional-value"
```

Với `:append`, cần tự quản lý khoảng trắng khi biến là một danh sách.

## 5. Override và phạm vi cấu hình

Override cho phép metadata chỉ có hiệu lực trong một context như machine,
distro hoặc class:

```bitbake
SRC_URI:append:<machine> = " file://machine-only.cfg"
```

Đây là cách nên dùng để tách cấu hình emulator khỏi phần cứng thật. Không nên
vô tình áp dụng workaround của QEMU cho toàn bộ board chỉ vì chúng dùng chung
một recipe.

Kiểm tra override thực tế:

```bash
bitbake -e <recipe> | rg '^OVERRIDES='
```

## 6. Task flow của recipe

Luồng điển hình:

```text
do_fetch
   ↓
do_unpack
   ↓
do_patch
   ↓
do_configure
   ↓
do_compile
   ↓
do_install
   ↓
do_package
   ↓
do_package_write_*
```

- `do_fetch`: lấy source và file trong `SRC_URI`.
- `do_unpack`: giải nén/copy input vào work directory.
- `do_patch`: áp dụng patch vào source tree làm việc.
- `do_configure`: chạy Meson/CMake/Autotools hoặc merge config fragment.
- `do_compile`: cross-compile cho target.
- `do_install`: cài vào `${D}`, không cài vào máy host.
- `do_package`: chia file trong `${D}` thành package.
- `do_package_write_*`: tạo package feed như IPK/RPM/DEB.

Các thư mục/biến cần biết:

| Biến | Ý nghĩa |
|---|---|
| `WORKDIR` | Khu vực làm việc của recipe. |
| `UNPACKDIR` | Nơi input được unpack trong các release mới. |
| `S` | Source directory. |
| `B` | Build directory. |
| `D` | Staging root dùng bởi `do_install`. |
| `DEPLOY_DIR_IMAGE` | Artifact cuối cho machine. |

Không giả định layout tuyệt đối của `tmp/work`; layout thay đổi theo release,
tune, multiconfig và recipe.

## 7. Từ package đến image

Build thành công một recipe chưa có nghĩa binary đã nằm trong firmware:

```text
do_install → ${D}
      ↓
do_package → package
      ↓
IMAGE_INSTALL / packagegroup / dependency
      ↓
do_rootfs
      ↓
do_image và các task deploy
```

Package có thể vào image qua:

- `IMAGE_INSTALL` hoặc biến mở rộng image của distribution.
- Packagegroup.
- `RDEPENDS` của package khác.
- Machine/distro feature kéo dependency tương ứng.

Kiểm tra thay vì đoán:

```bash
bitbake -e <image> | rg '^IMAGE_INSTALL=|<package-name>'
oe-pkgdata-util find-pkg <path-or-package>
```

## 8. Sstate và tính lặp lại

Shared state cache lưu output task theo signature của input. Khi metadata,
source, dependency hoặc cấu hình liên quan thay đổi, task signature thay đổi và
BitBake chạy lại task cần thiết.

Các lệnh ép build lại nên dùng có chủ đích:

```bash
bitbake -f -c <task> <recipe>
bitbake -C <task> <recipe>
bitbake -c cleansstate <recipe>
```

`cleansstate` làm mất cache của recipe và hiếm khi là bước debug đầu tiên.
Trước hết nên kiểm tra metadata cuối cùng và task log để tìm đúng input chưa
thay đổi.

## 9. Quy tắc cốt lõi

- Không sửa `tmp/work` như một thay đổi lâu dài.
- Không hardcode đường dẫn của một máy phát triển vào metadata.
- Dùng biến chuẩn của Yocto cho compiler, flags, install path và sysroot.
- Giới hạn thay đổi theo machine bằng override khi cần.
- Luôn phân biệt “recipe build được” và “package có trong image”.
- Lưu patch, recipe, config và policy trong layer có version control.

