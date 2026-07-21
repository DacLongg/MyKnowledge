# BitBake Tim File, Parse Recipe Va Apply Metadata Nhu The Nao

> **Loại tài liệu: Case study.** Các ví dụ bên dưới minh họa metadata của một
> layer cụ thể. Nguyên tắc tổng quát và placeholder được chuẩn hóa trong
> [Nền tảng Yocto/OpenBMC](01_YOCTO_OPENBMC_FOUNDATION.vi.md).

Tai lieu nay tap trung vao cau hoi: vi sao `.bbappend`, patch, config fragment
hoac file `.cpp` nam trong layer lai duoc BitBake tim thay va dua vao build.

## 1. Layer La Don Vi Mo Rong Build

Mot layer thuong co cau truc:

```text
meta-wistron/meta-lannister/
|-- conf/layer.conf
|-- conf/machine/*.conf
|-- recipes-bsp/
|-- recipes-phosphor/
|-- recipes-extended/
`-- docs/
```

BitBake chi biet layer nay neu no nam trong:

```text
build/lannister-qemu/conf/bblayers.conf
```

Sau do BitBake doc:

```text
meta-wistron/meta-lannister/conf/layer.conf
```

## 2. BBFILES: BitBake Scan .bb Va .bbappend O Dau

Trong `layer.conf`:

```bitbake
BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
            ${LAYERDIR}/recipes-*/*/*.bbappend"
```

Y nghia:

- BitBake scan `.bb` va `.bbappend` theo pattern nay.
- Recipe phai nam dung do sau path.

Vi du duoc scan:

```text
recipes-phosphor/fans/lannister-thermal-control_1.0.bb
recipes-extended/pam/pam-lannister-rate-limit_1.0.bb
recipes-phosphor/interfaces/bmcweb_%.bbappend
recipes-bsp/u-boot/u-boot-aspeed-sdk_%.bbappend
```

Neu dat recipe sau hon hoac khac pattern, BitBake co the khong thay.

## 3. .bb Va .bbappend Khac Nhau The Nao

`.bb` la recipe goc, dinh nghia mot package build.

Vi du:

```text
recipes-phosphor/fans/lannister-thermal-control_1.0.bb
```

No tao package moi:

```text
lannister-thermal-control
```

`.bbappend` la file bo sung vao recipe da ton tai o layer khac.

Vi du:

```text
recipes-phosphor/interfaces/bmcweb_%.bbappend
```

No bo sung vao recipe `bmcweb` goc trong `meta-phosphor`.

Ky tu `%` nghia la match nhieu version:

```text
bmcweb_%.bbappend
```

co the append vao:

```text
bmcweb_git.bb
bmcweb_1.0.bb
```

tuy cach recipe goc dat ten.

## 4. BitBake Match .bbappend Voi .bb Nhu The Nao

Ten file append phai match recipe name va version.

Vi du:

```text
bmcweb_%.bbappend
```

match recipe co `PN = "bmcweb"`.

```text
u-boot-aspeed-sdk_%.bbappend
```

match recipe `u-boot-aspeed-sdk`.

Neu ten sai, BitBake co the bao:

```text
No recipes available for ...
```

hoac append khong co tac dung.

Kiem tra append nao dang ap vao recipe:

```bash
source oe-init-build-env build/lannister-qemu
bitbake-layers show-appends | rg 'bmcweb|u-boot-aspeed-sdk|libpam'
```

## 5. FILESEXTRAPATHS Va file://

Khi recipe co:

```bitbake
SRC_URI += "file://0001-add-API-test.patch"
```

BitBake can biet file `0001-add-API-test.patch` nam o dau.

Thuong `.bbappend` them:

```bitbake
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
```

Y nghia:

- `${THISDIR}` la thu muc chua file `.bbappend`.
- `${PN}` la package name/recipe name.
- Voi `bmcweb_%.bbappend`, `${PN}` la `bmcweb`.
- BitBake them thu muc sau vao search path:

  ```text
  meta-wistron/meta-lannister/recipes-phosphor/interfaces/bmcweb/
  ```

Sau do `file://0001-add-API-test.patch` se tim thay:

```text
meta-wistron/meta-lannister/recipes-phosphor/interfaces/bmcweb/0001-add-API-test.patch
```

## 6. SRC_URI Co Vai Tro Gi

`SRC_URI` la danh sach input source/file cua recipe.

No co the chua:

- Git repo.
- Tarball.
- Patch.
- Config fragment.
- File local.
- Service unit.
- JSON/YAML/config.

Vi du patch vao `bmcweb`:

```bitbake
SRC_URI += "file://0001-add-API-test.patch"
```

Y nghia:

- `do_fetch`: lay patch tu layer.
- `do_unpack`: copy patch vao workdir.
- `do_patch`: apply patch vao source bmcweb.

Vi du module rieng:

```bitbake
SRC_URI = " \
    file://lannister-thermal-control.cpp \
    file://lannister-thermal-control.service \
    file://meson.build \
    "
```

Y nghia:

- Day la source cua recipe moi.
- `do_unpack` copy cac file nay vao `${UNPACKDIR}`.
- `S = "${UNPACKDIR}"` noi build system build tu do.

## 7. Override Theo Machine

Yocto dung `OVERRIDES` de ap dung metadata theo dieu kien.

Vi du:

```bitbake
SRC_URI:append:lannister-qemu = " \
    file://lannister-qemu-rsa-software-verify.cfg \
"
```

Y nghia:

- Chi append file nay khi override `lannister-qemu` dang active.
- Khi build machine khac, file nay khong duoc them vao `SRC_URI`.

Trong `lannister-qemu.conf`:

```bitbake
MACHINEOVERRIDES .= ":lannister"
```

Y nghia:

- Ngoai override `lannister-qemu`, BitBake cung co the ap dung cac bien
  `:lannister`.

Vi du `phosphor-hwmon_%.bbappend`:

```bitbake
FILESEXTRAPATHS:prepend:lannister-qemu := "${THISDIR}/${PN}:"

SYSTEMD_ENVIRONMENT_FILE:${PN}:append:lannister-qemu = " \
    obmc/hwmon/ahb/apb/bus@1e78a000/i2c@200/tmp105@48.conf \
"
```

Y nghia:

- Sensor config QEMU chi cai vao image `lannister-qemu`.
- Physical Lannister image khong bi cai nham config sensor QEMU.

## 8. Parse Va Expansion Bien

BitBake khong doc file theo kieu shell script tu tren xuong duoi roi chay ngay.
No parse metadata vao datastore.

Cac cach gan bien hay gap:

```bitbake
VAR = "value"
VAR ?= "default if unset"
VAR += " append with space"
VAR:append = " raw append"
VAR:prepend = " raw prepend"
VAR:remove = " remove token"
VAR:append:lannister-qemu = " only when override active"
```

Luu y:

- `+=` thuong them space.
- `:append` khong tu them space, nen string phai tu co space neu can.
- Override duoc tinh dua tren context recipe/machine/distro.

Vi du:

```bitbake
OBMC_IMAGE_EXTRA_INSTALL:append = " lannister-qemu-power-state lannister-thermal-control"
```

Co space dau chuoi de noi vao danh sach package hien co.

## 9. inherit, include, require

### inherit

Dung de nap class build logic.

Vi du:

```bitbake
inherit meson pkgconfig systemd
```

Y nghia:

- `meson`: tao task configure/compile/install theo Meson.
- `pkgconfig`: ho tro dependency qua pkg-config.
- `systemd`: package va enable/install systemd service.

### require

Dung de nap file bat buoc ton tai.

Vi du:

```bitbake
require conf/machine/lannister.conf
```

Neu file khong ton tai, parse fail.

### include

Giong `require` nhung mem hon trong mot so context. Thuong dung khi file optional.

## 10. Vi Du: bmcweb Patch Duoc Tim Va Apply Nhu The Nao

File append:

```text
recipes-phosphor/interfaces/bmcweb_%.bbappend
```

Noi dung:

```bitbake
CXXFLAGS:append = " -Wno-error=null-dereference"
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"

SRC_URI += "file://0001-add-API-test.patch"
```

Flow:

```text
BitBake parse recipe bmcweb goc
        |
        v
Apply bmcweb_%.bbappend
        |
        v
Them CXXFLAGS
        |
        v
Them path recipes-phosphor/interfaces/bmcweb vao FILESPATH
        |
        v
SRC_URI co file://0001-add-API-test.patch
        |
        v
do_patch apply patch vao source bmcweb trong workdir
        |
        v
do_compile build bmcweb co API moi
```

## 11. Vi Du: U-Boot Patch Va Config Fragment

File append:

```text
recipes-bsp/u-boot/u-boot-aspeed-sdk_%.bbappend
```

Noi dung:

```bitbake
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"

SRC_URI:append = " \
    file://0002-lannister-password-protect-u-boot-shell.patch \
    file://0003-lannister-require-password-before-u-boot-cli.patch \
    file://lannister-autoboot-password.cfg \
"

SRC_URI:append:lannister-qemu = " \
    file://lannister-qemu-rsa-software-verify.cfg \
"
```

Flow:

```text
do_patch:
  apply 0002, 0003 vao source U-Boot

do_configure:
  merge lannister-autoboot-password.cfg
  merge lannister-qemu-rsa-software-verify.cfg neu MACHINE=lannister-qemu

do_compile:
  build U-Boot voi code va config moi

do_deploy:
  deploy u-boot, u-boot.dtb, cac artifact lien quan
```

## 12. Vi Du: Recipe Module Rieng

Recipe:

```text
recipes-phosphor/fans/lannister-thermal-control_1.0.bb
```

Noi dung chinh:

```bitbake
SRC_URI = " \
    file://lannister-thermal-control.cpp \
    file://lannister-thermal-control.service \
    file://meson.build \
    "

S = "${UNPACKDIR}"

DEPENDS = "sdbusplus"
RDEPENDS:${PN} = "phosphor-hwmon"

inherit meson pkgconfig systemd

SYSTEMD_SERVICE:${PN} = "lannister-thermal-control.service"
```

Flow:

```text
do_fetch/do_unpack:
  copy cpp, service, meson.build tu layer vao UNPACKDIR

do_configure/do_compile:
  meson build binary

do_install:
  install binary va service vao ${D}

do_package:
  tao package lannister-thermal-control

image:
  package di vao image neu duoc them vao IMAGE_INSTALL/OBMC_IMAGE_EXTRA_INSTALL
```

## 13. Debug BitBake Tim File

Kiem tra recipe duoc parse:

```bash
bitbake-layers show-recipes | rg 'bmcweb|lannister-thermal-control|pam-lannister'
```

Kiem tra append:

```bash
bitbake-layers show-appends | rg 'bmcweb|u-boot-aspeed-sdk|libpam'
```

In gia tri bien:

```bash
bitbake -e bmcweb | rg '^SRC_URI=|^FILESPATH='
bitbake -e u-boot-aspeed-sdk | rg '^SRC_URI=|^FILESPATH=|^OVERRIDES='
bitbake -e obmc-phosphor-image | rg '^OBMC_IMAGE_EXTRA_INSTALL=|^IMAGE_INSTALL='
```

Kiem tra patch apply:

```bash
bitbake -C unpack -c patch bmcweb
bitbake -C unpack -c patch u-boot-aspeed-sdk
```

Kiem tra source sau patch:

```bash
find build/lannister-qemu/tmp/work -path '*bmcweb*' -type d | head
find build/lannister-qemu/tmp/work -path '*u-boot-aspeed-sdk*' -type d | head
```

## 14. Loi Thuong Gap

### Patch file not found

Nguyen nhan:

- Thieu `FILESEXTRAPATHS`.
- File dat sai thu muc.
- Ten file trong `SRC_URI` sai.

Cach kiem:

```bash
bitbake -e <recipe> | rg '^FILESPATH='
```

### .bbappend khong co tac dung

Nguyen nhan:

- Ten `.bbappend` khong match recipe.
- Layer chua nam trong `bblayers.conf`.
- Pattern `BBFILES` khong scan toi file.

Cach kiem:

```bash
bitbake-layers show-appends | rg '<recipe-name>'
```

### Override khong chay

Nguyen nhan:

- Dang build machine khac.
- Ten override sai.
- Thieu `MACHINEOVERRIDES`.

Cach kiem:

```bash
bitbake -e <recipe> | rg '^OVERRIDES='
```

### File build duoc nhung khong co trong image

Nguyen nhan:

- Recipe build thanh cong nhung package khong duoc cai vao image.
- Thieu `IMAGE_INSTALL`, `OBMC_IMAGE_EXTRA_INSTALL`, hoac dependency package.

Cach kiem:

```bash
bitbake -e obmc-phosphor-image | rg 'lannister-thermal-control|pam-lannister'
```
