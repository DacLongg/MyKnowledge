# Luong Build Tong Quat Cua Yocto/OpenBMC

> **Loại tài liệu: Case study.** File này giữ các path, machine và artifact của
> `lannister-qemu`. Để hiểu mô hình không phụ thuộc dự án, đọc
> [Nền tảng Yocto/OpenBMC](01_YOCTO_OPENBMC_FOUNDATION.vi.md) trước.

Tai lieu nay giai thich BitBake/Yocto build OpenBMC nhu the nao, tu luc go
`bitbake obmc-phosphor-image` den khi co file image de boot QEMU.

## 1. Cac Thanh Phan Chinh

Yocto build dua tren metadata, khong dua tren viec sua truc tiep source trong
`tmp/work`.

Cac thanh phan chinh:

```text
layer
  conf/
  recipes-*/*
  classes/
  files/patch/config

build directory
  conf/local.conf
  conf/bblayers.conf
  tmp/
  workspace/

BitBake
  parser
  task scheduler
  fetcher
  sstate cache
  package/image generator
```

Trong OpenBMC:

- `meta-phosphor` cung cap distro, image, service va recipe OpenBMC chung.
- `meta-aspeed` cung cap kernel/U-Boot/BSP cho AST platform.
- `meta-wistron/meta-lannister` bo sung machine, patch, config va tinh nang
  rieng cho Lannister.

## 2. `source oe-init-build-env` Lam Gi

Thuong chay:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
source oe-init-build-env build/lannister-qemu
```

Lenh nay:

- Tao hoac vao build directory `build/lannister-qemu`.
- Set bien moi truong de shell tim thay `bitbake`, `devtool`, script Yocto.
- Dat mot so bien nhu `BUILDDIR`.
- Chuyen current directory vao build dir.

Sau lenh nay, khi go:

```bash
bitbake obmc-phosphor-image
```

BitBake se doc config trong:

```text
build/lannister-qemu/conf/
```

Quan trong nhat:

- `bblayers.conf`: danh sach layer duoc tham gia build.
- `local.conf`: cau hinh build local, machine, download dir, sstate, v.v.

## 3. BitBake Parse Metadata Theo Thu Tu Nhu The Nao

Khi chay `bitbake obmc-phosphor-image`, BitBake lam cac buoc lon:

1. Doc build config:

   ```text
   build/lannister-qemu/conf/bblayers.conf
   build/lannister-qemu/conf/local.conf
   ```

2. Tu `bblayers.conf`, BitBake biet cac layer can load.

3. Voi moi layer, BitBake doc:

   ```text
   <layer>/conf/layer.conf
   ```

4. Tu `layer.conf`, BitBake biet:

   - Them gi vao `BBPATH`.
   - Tim `.bb` va `.bbappend` o dau qua `BBFILES`.
   - Layer collection ten gi.
   - Layer co compatible voi release hien tai khong.

5. BitBake scan toan bo `.bb` va `.bbappend` trong cac layer.

6. BitBake parse recipe `.bb`, roi apply cac `.bbappend` match voi recipe do.

7. BitBake parse class `.bbclass` duoc `inherit`.

8. BitBake tao datastore cuoi cung cho moi recipe sau khi tinh:

   - variable assignment.
   - `:append`, `:prepend`, `:remove`.
   - override theo machine/distro/class.
   - dependency.
   - task.

9. BitBake tao dependency graph cho target can build.

10. BitBake chay task theo graph.

Tom tat:

```text
bblayers.conf
   -> layer.conf
      -> BBFILES scan .bb/.bbappend
         -> parse recipe/class/config
            -> apply override
               -> task graph
                  -> execute tasks
```

## 4. Vi Du Layer Lannister

`meta-wistron/meta-lannister/conf/layer.conf`:

```bitbake
BBPATH .= ":${LAYERDIR}"

BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
            ${LAYERDIR}/recipes-*/*/*.bbappend"

BBFILE_COLLECTIONS += "lannister"
BBFILE_PATTERN_lannister = "^${LAYERDIR}/"
LAYERSERIES_COMPAT_lannister = "wrynose whinlatter"
LANNISTER_LAYERDIR := "${LAYERDIR}"
```

Y nghia:

- `BBPATH`: cho phep `require`, `include`, `inherit` tim file trong layer.
- `BBFILES`: noi BitBake scan `.bb` va `.bbappend`.
- `BBFILE_COLLECTIONS`: dat ten collection cho layer.
- `BBFILE_PATTERN_lannister`: gan file trong path nay vao collection
  `lannister`.
- `LAYERSERIES_COMPAT_lannister`: khai bao release Yocto/OpenBMC layer ho tro.
- `LANNISTER_LAYERDIR`: bien rieng de cac config khac tro ve root layer.

## 5. Machine Config Anh Huong Build Nhu The Nao

`lannister-qemu.conf`:

```bitbake
require conf/machine/lannister.conf

MACHINEOVERRIDES .= ":lannister"

OBMC_IMAGE_EXTRA_INSTALL:append = " lannister-qemu-power-state lannister-thermal-control"

UBOOT_SIGN_ENABLE = "1"
UBOOT_SIGN_KEYDIR = "${LANNISTER_SECURE_BOOT_KEYDIR}"
UBOOT_SIGN_KEYNAME = "lannister_fit"
```

Y nghia:

- `require conf/machine/lannister.conf`: ke thua cau hinh machine Lannister
  goc.
- `MACHINEOVERRIDES .= ":lannister"`: them override `lannister`, giup cac bien
  dang `:lannister` co hieu luc.
- `OBMC_IMAGE_EXTRA_INSTALL`: them package vao image OpenBMC.
- Cac bien `UBOOT_SIGN_*`: anh huong recipe U-Boot/FIT signing.

Machine config khong truc tiep compile code. No dat bien. Cac recipe/class doc
bien do de quyet dinh build/install gi.

## 6. Task Flow Cua Mot Recipe

Moi recipe thuong di qua cac task:

```text
do_fetch
do_unpack
do_patch
do_configure
do_compile
do_install
do_package
do_packagedata
do_package_write_*
do_populate_sysroot
do_build
```

Y nghia tung task:

### 6.1. do_fetch

Lay source va file tu `SRC_URI`.

Vi du:

```bitbake
SRC_URI = "file://pam_lannister_rate_limit.cpp"
```

Neu `SRC_URI` co git URL, BitBake clone/download git. Neu co `file://`, BitBake
lay file trong layer thong qua `FILESPATH`.

### 6.2. do_unpack

Giai nen/copy source vao workdir.

Cac path hay gap:

```text
WORKDIR: thu muc lam viec cua recipe
UNPACKDIR: noi file:// duoc unpack/copy vao
S: source directory dung de build
B: build directory neu build out-of-tree
```

Vi du recipe local module:

```bitbake
S = "${UNPACKDIR}"
```

Nghia la source nam truc tiep trong thu muc unpack.

### 6.3. do_patch

Apply patch trong `SRC_URI`.

Vi du:

```bitbake
SRC_URI += "file://0001-add-API-test.patch"
```

Patch duoc apply vao source tree cua recipe. Neu patch sua `redfish.cpp` cua
`bmcweb`, BitBake khong sua repo upstream; no sua ban source nam trong workdir
cua build.

### 6.4. do_configure

Chay configure step:

- Autotools: `./configure`.
- CMake: configure CMake.
- Meson: `meson setup`.
- Kernel/U-Boot: merge defconfig/config fragment.

Vi du U-Boot config fragment:

```text
lannister-autoboot-password.cfg
lannister-qemu-rsa-software-verify.cfg
```

Duoc merge vao `.config` cua U-Boot trong giai doan configure.

### 6.5. do_compile

Compile source.

Vi du recipe Meson:

```bitbake
inherit meson
```

`meson.bbclass` tao task configure/compile dung Meson/Ninja.

Vi du recipe compile thu cong:

```bitbake
do_compile() {
    ${CXX} ${CXXFLAGS} ${CPPFLAGS} -std=c++20 -fPIC -shared \
        -o pam_lannister_rate_limit.so \
        pam_lannister_rate_limit.cpp \
        ${LDFLAGS} -lpam
}
```

### 6.6. do_install

Install file vao staging root cua package:

```text
${D}
```

Vi du:

```bitbake
install -d ${D}${systemd_system_unitdir}
install -m 0644 ${UNPACKDIR}/lannister-thermal-control.service \
    ${D}${systemd_system_unitdir}/lannister-thermal-control.service
```

Luu y:

- `do_install` khong install vao may host.
- No install vao `${D}`, sau nay moi duoc package va dua vao image.

### 6.7. do_package

Chia file trong `${D}` thanh package.

Bien lien quan:

```bitbake
FILES:${PN}
RDEPENDS:${PN}
PACKAGES
```

Vi du:

```bitbake
FILES:${PN} = "${base_libdir}/security/pam_lannister_rate_limit.so"
```

Noi voi BitBake file `.so` thuoc package chinh `${PN}`.

### 6.8. do_rootfs Va do_image

Image recipe nhu `obmc-phosphor-image` se:

1. Lay danh sach package can cai.
2. Giai dependency package.
3. Cai package vao rootfs tam.
4. Chay postprocess.
5. Dong rootfs thanh cac image artifact.

Vi du deploy output:

```text
build/lannister-qemu/tmp/deploy/images/lannister-qemu/
|-- obmc-phosphor-image-lannister-qemu.static.mtd
|-- fitImage
|-- u-boot.dtb
`-- ...
```

## 7. Sstate Cache La Gi

Sstate la cache task output cua Yocto.

Khi thay:

```text
Sstate summary: Wanted 147 Local 147 Mirrors 0 Missed 0 Current 472
```

Nghia la BitBake kiem tra task nao co output cache hop le. Neu co, no dung lai
cache thay vi build lai.

Y nghia:

- Build nhanh hon rat nhieu.
- Neu metadata/source/input thay doi, hash task thay doi, task do se rebuild.
- Neu BitBake bao "didn't need to be rerun", co the vi input hash khong doi.

Khi can ep task chay lai:

```bash
bitbake -C unpack -c patch u-boot-aspeed-sdk
bitbake -c cleansstate <recipe>
bitbake -f -c <task> <recipe>
```

Dung can than voi `cleansstate`, vi no xoa cache cua recipe.

## 8. Image Duoc Ghep Nhu The Nao

Image khong lay binary truc tiep tu source tree. Image lay package.

Flow:

```text
recipe do_install -> ${D}
        |
        v
do_package -> .ipk/.rpm/.deb package
        |
        v
image recipe do_rootfs installs packages
        |
        v
rootfs
        |
        v
do_image / do_generate_static
        |
        v
.static.mtd / tar / fitImage / deploy artifacts
```

Trong Lannister:

```bitbake
OBMC_IMAGE_EXTRA_INSTALL:append = " lannister-qemu-power-state lannister-thermal-control"
```

Nghia la image se cai them package:

```text
lannister-qemu-power-state
lannister-thermal-control
```

Neu recipe moi build thanh cong nhung khong them vao image, target se khong co
binary/service do.

## 9. Cac Thu Muc Build Quan Trong

```text
build/lannister-qemu/tmp/work/
```

Chua workdir cua tung recipe. Vi du:

```text
tmp/work/armv7ahf-vfpv4d16-openbmc-linux-gnueabi/bmcweb/...
tmp/work/lannister_qemu-openbmc-linux-gnueabi/u-boot-aspeed-sdk/...
```

```text
build/lannister-qemu/tmp/deploy/images/lannister-qemu/
```

Chua output image de flash/boot.

```text
build/lannister-qemu/workspace/
```

Chua source khi dung `devtool modify`. Day la workspace phat trien tam thoi,
khong phai noi luu thay doi lau dai.

## 10. Vi Sao Khong Sua Truc Tiep tmp/work

Co the sua truc tiep file trong:

```text
build/lannister-qemu/tmp/work/.../sources/...
```

Nhung day la cach nguy hiem.

Ly do:

- `tmp/work` la output cua BitBake.
- Task `do_unpack`, `do_patch`, `do_clean` co the tao lai source va xoa sua doi.
- Thu muc build thuong bi `.gitignore`.
- Sang may khac khong co thay doi do.

Dung dung:

- Thu nghiem nhanh: `devtool modify <recipe>`.
- Luu lai lau dai: `devtool finish <recipe> <layer>` de tao patch/bbappend.
- Neu code la module rieng: tao recipe `.bb` va file source trong layer.

## 11. Checklist Build

Build full image:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
source oe-init-build-env build/lannister-qemu
bitbake obmc-phosphor-image
```

Build rieng mot recipe:

```bash
bitbake bmcweb
bitbake u-boot-aspeed-sdk
bitbake lannister-thermal-control
bitbake pam-lannister-rate-limit
```

Kiem tra patch apply:

```bash
bitbake -C unpack -c patch bmcweb
bitbake -C unpack -c patch u-boot-aspeed-sdk
```

Chay QEMU voi image moi:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
meta-wistron/meta-lannister/scripts/run-qemu-lannister.sh --reset \
  build/lannister-qemu/tmp/deploy/images/lannister-qemu/obmc-phosphor-image-lannister-qemu.static.mtd
```
