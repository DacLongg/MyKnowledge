# Cac Luong Phat Trien Trong Yocto/OpenBMC: Patch, Module Rieng, Config Rieng

> **Loại tài liệu: Case study.** File này giữ ví dụ triển khai Lannister. Bảng
> quyết định và quy trình dùng chung nằm trong
> [Quy trình phát triển OpenBMC](02_OPENBMC_DEVELOPMENT_WORKFLOW.vi.md).

Tai lieu nay tra loi cau hoi: khi phat trien OpenBMC, luc nao dung patch vao
source co san, luc nao tao module `.cpp` va recipe rieng, luc nao chi them file
config.

## 1. Ba Kieu Thay Doi Chinh

Trong layer Lannister hien co ba kieu thay doi pho bien:

```text
1. Patch vao source cua recipe co san
2. Them recipe/module rieng
3. Them config/data file cho recipe co san
```

Moi kieu co co che build khac nhau.

## 2. Kieu 1: Patch Vao Source Cua Project Co San

Dung khi ban can sua code trong mot project da co recipe.

Vi du:

- Them API vao `bmcweb`.
- Sua U-Boot de hoi password truoc `ast#`.
- Sua kernel DTS.
- Sua `phosphor-fan`.

File lien quan:

```text
recipes-phosphor/interfaces/bmcweb_%.bbappend
recipes-phosphor/interfaces/bmcweb/0001-add-API-test.patch

recipes-bsp/u-boot/u-boot-aspeed-sdk_%.bbappend
recipes-bsp/u-boot/u-boot-aspeed-sdk/0002-lannister-password-protect-u-boot-shell.patch
recipes-bsp/u-boot/u-boot-aspeed-sdk/0003-lannister-require-password-before-u-boot-cli.patch
```

## 3. Co Che Patch Hoat Dong Nhu The Nao

Recipe goc khai bao source, vi du source `bmcweb` tu git.

`.bbappend` them patch:

```bitbake
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
SRC_URI += "file://0001-add-API-test.patch"
```

BitBake build:

```text
do_fetch:
  fetch source goc cua bmcweb
  fetch patch tu layer Lannister

do_unpack:
  unpack source goc vao WORKDIR

do_patch:
  apply 0001-add-API-test.patch vao source goc

do_compile:
  compile bmcweb sau khi da patch

do_install/package:
  install/package binary bmcweb moi
```

Quan trong:

- Patch khong sua repo upstream.
- Patch sua ban source trong build workdir.
- Neu xoa build va build lai, patch lai duoc apply tu layer.
- Neu sang may khac, chi can layer co patch la build lai duoc.

## 4. Khi Nao Nen Dung Patch

Nen dung patch khi:

- Can sua file da ton tai trong source project upstream.
- Tinh nang nam dung trong process/project do.
- Can thay doi behavior cua binary co san.
- Vi du API Redfish moi phai nam trong `bmcweb`.
- Vi du U-Boot CLI password phai sua `common/autoboot.c` va `common/cli.c`.

Khong nen dung patch khi:

- Tinh nang co the tach thanh service doc lap.
- Khong can sua source upstream.
- Chi can doc D-Bus/sysfs va thuc hien action rieng.

Vi du dieu khien fan theo nhiet do co the la service rieng, khong nhat thiet
patch `phosphor-fan`.

## 5. Uu Va Nhuoc Diem Cua Patch

Uu diem:

- Can thiet khi thay doi logic ben trong project co san.
- Giu source upstream sach, layer chua patch rieng.
- De review bang diff.
- BitBake tu apply lai moi lan build.

Nhuoc diem:

- Patch co the fail khi upstream doi code.
- Patch lon kho maintain.
- De xung dot neu nhieu layer patch cung file.
- Can biet source goc de viet patch dung context.

Khi patch fail, thuong debug bang:

```bash
bitbake -C unpack -c patch <recipe>
```

## 6. Luong Devtool Cho Patch

`devtool` giup sua source recipe theo cach co kiem soat.

Flow:

```bash
source oe-init-build-env build/lannister-qemu
devtool modify bmcweb
```

Y nghia:

- BitBake lay source cua `bmcweb`.
- Source duoc dat vao:

  ```text
  build/lannister-qemu/workspace/sources/bmcweb
  ```

- Devtool tao workspace layer tam thoi.
- Recipe `bmcweb` tam thoi build tu source trong workspace, thuong qua co che
  `externalsrc`.

Sua code:

```bash
cd build/lannister-qemu/workspace/sources/bmcweb
```

Build nhanh:

```bash
devtool build bmcweb
```

Neu muon deploy nhanh sang target:

```bash
devtool deploy-target bmcweb root@<target-ip>
```

Khi da on, commit trong source workspace:

```bash
cd build/lannister-qemu/workspace/sources/bmcweb
git status
git add <file>
git commit -s -m "redfish: add Lannister demo API"
```

Finish ve layer:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc/build/lannister-qemu
devtool finish bmcweb ../../meta-wistron/meta-lannister
```

Y nghia:

- Devtool tao patch tu commit.
- Devtool copy patch vao layer.
- Devtool update `.bbappend` neu can.
- Thay doi thoat khoi workspace va tro thanh metadata lau dai.

Neu `devtool finish` bao source tree not clean:

```text
ERROR: Source tree is not clean
```

Nghia la source workspace co file modified/untracked chua commit. Can commit
hoac dung `-f` neu that su muon force.

## 7. Kieu 2: Them Recipe/Module Rieng

Dung khi tinh nang co the la binary/service rieng.

Vi du:

```text
recipes-phosphor/fans/lannister-thermal-control_1.0.bb
recipes-phosphor/fans/lannister-thermal-control/lannister-thermal-control.cpp
recipes-phosphor/fans/lannister-thermal-control/lannister-thermal-control.service
recipes-phosphor/fans/lannister-thermal-control/meson.build
```

Recipe:

```bitbake
SUMMARY = "Lannister thermal fan control demo"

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

Co che:

```text
do_unpack:
  copy cpp, meson.build, service tu layer vao UNPACKDIR

do_configure:
  meson setup

do_compile:
  ninja build binary

do_install:
  install binary/service vao ${D}

do_package:
  tao package lannister-thermal-control

image:
  cai package vao rootfs neu package nam trong image install list
```

## 8. Khi Nao Nen Them Module Rieng

Nen them module rieng khi:

- Tinh nang doc lap voi project co san.
- Co the giao tiep qua D-Bus, sysfs, REST API, file config.
- Muon restart/debug service rieng.
- Muon vong doi phat trien doc lap.

Vi du fan control demo:

- Doc sensor temperature qua D-Bus/sysfs.
- Tinh target RPM.
- Set fan target.
- Chay nhu service systemd.

Khong can patch `bmcweb` hay `phosphor-fan` neu logic co the nam ngoai.

## 9. Dua Module Rieng Vao Image

Recipe build thanh cong chua du de target co binary. Package phai duoc cai vao
image.

Trong `lannister-qemu.conf`:

```bitbake
OBMC_IMAGE_EXTRA_INSTALL:append = " lannister-qemu-power-state lannister-thermal-control"
```

Y nghia:

- Image `lannister-qemu` cai them package `lannister-thermal-control`.
- Neu bo dong nay, `bitbake lannister-thermal-control` van build duoc, nhung
  image QEMU khong co service do.

Build:

```bash
bitbake lannister-thermal-control
bitbake obmc-phosphor-image
```

Kiem tra rootfs:

```bash
find build/lannister-qemu/tmp/work -path '*/rootfs/*lannister-thermal-control*' -print
```

## 10. Kieu 3: Module Rieng Nhung Khong Dung Meson

Vi du PAM module:

```text
recipes-extended/pam/pam-lannister-rate-limit_1.0.bb
recipes-extended/pam/pam-lannister-rate-limit/pam_lannister_rate_limit.cpp
```

Recipe compile thu cong:

```bitbake
do_compile() {
    ${CXX} ${CXXFLAGS} ${CPPFLAGS} -std=c++20 -fPIC -shared \
        -Wl,-soname,pam_lannister_rate_limit.so \
        -o pam_lannister_rate_limit.so \
        pam_lannister_rate_limit.cpp \
        ${LDFLAGS} -lpam
}

do_install() {
    install -d ${D}${base_libdir}/security
    install -m 0755 pam_lannister_rate_limit.so \
        ${D}${base_libdir}/security/pam_lannister_rate_limit.so
}
```

Y nghia:

- Khong dung `inherit meson`.
- Recipe tu viet command compile.
- Van phai ton trong bien compiler/linker cua Yocto:
  - `${CXX}`
  - `${CXXFLAGS}`
  - `${CPPFLAGS}`
  - `${LDFLAGS}`
- Khong goi truc tiep `g++` cua host.

Day la cross compile. `${CXX}` la compiler target ARM OpenBMC, khong phai compiler host.

## 11. Dua Module PAM Vao Image

`pam-lannister-rate-limit` la package rieng. De `libpam-runtime` keo no vao
image, dung `.bbappend`:

```bitbake
RDEPENDS:${PN}-runtime:append = " pam-lannister-rate-limit"
```

Y nghia:

- Khi image cai `libpam-runtime`, dependency se keo them
  `pam-lannister-rate-limit`.
- Module `.so` co mat trong rootfs.

Dong thoi override `common-auth` de PAM goi module:

```text
recipes-extended/pam/libpam/pam.d/common-auth
```

Neu chi cai `.so` ma khong sua PAM config, module co trong image nhung khong
duoc goi.

## 12. Kieu 4: Them Config/Data File Cho Recipe Co San

Khong phai moi thay doi deu can C++.

Vi du sensor config:

```text
recipes-phosphor/sensors/phosphor-hwmon_%.bbappend
recipes-phosphor/sensors/phosphor-hwmon/obmc/hwmon/.../tmp105@48.conf
```

`.bbappend`:

```bitbake
FILESEXTRAPATHS:prepend:lannister-qemu := "${THISDIR}/${PN}:"

SYSTEMD_ENVIRONMENT_FILE:${PN}:append:lannister-qemu = " \
    obmc/hwmon/ahb/apb/bus@1e78a000/i2c@200/tmp105@48.conf \
"
```

Y nghia:

- Khong patch code.
- Khong tao binary moi.
- Chi them file config de recipe `phosphor-hwmon` install vao image.
- Override `:lannister-qemu` dam bao config chi ap dung cho QEMU.

Nen dung kieu nay khi:

- Them sensor config.
- Them inventory YAML.
- Them systemd drop-in.
- Them JSON association.
- Them certificate/config static.

## 13. So Sanh Cac Luong

```text
Patch vao recipe co san
  Dung khi: can sua logic/source upstream
  Vi du: bmcweb API, U-Boot prompt, kernel DTS
  Build task quan trong: do_patch, do_compile
  Rui ro: patch fail khi upstream doi code

Recipe/module rieng
  Dung khi: tinh nang co the tach thanh binary/service rieng
  Vi du: lannister-thermal-control
  Build task quan trong: do_compile, do_install, do_package
  Rui ro: quen them package vao image

Config/data file
  Dung khi: package co san da ho tro load config
  Vi du: phosphor-hwmon config
  Build task quan trong: do_install cua recipe goc
  Rui ro: path config sai, override sai machine

bbappend variable tweak
  Dung khi: chi can doi flag/bien recipe
  Vi du: CXXFLAGS:append = " -Wno-error=null-dereference"
  Build task quan trong: tuy bien anh huong task nao
  Rui ro: bien append sai override hoac thieu space
```

## 14. Luong Test Nhanh

### Sua project co san

```bash
source oe-init-build-env build/lannister-qemu
devtool modify bmcweb
devtool build bmcweb
```

Neu da co target dang chay:

```bash
devtool deploy-target bmcweb root@127.0.0.1
```

Sau khi on:

```bash
devtool finish bmcweb ../../meta-wistron/meta-lannister
```

### Sua recipe/module rieng

```bash
bitbake lannister-thermal-control
bitbake pam-lannister-rate-limit
```

Neu can test image:

```bash
bitbake obmc-phosphor-image
meta-wistron/meta-lannister/scripts/run-qemu-lannister.sh --reset \
  build/lannister-qemu/tmp/deploy/images/lannister-qemu/obmc-phosphor-image-lannister-qemu.static.mtd
```

### Sua U-Boot/kernel/image artifact

```bash
bitbake -C unpack -c patch u-boot-aspeed-sdk
bitbake u-boot-aspeed-sdk
bitbake obmc-phosphor-image
```

Can build image lai vi QEMU boot tu `.static.mtd`, khong boot truc tiep tu
binary U-Boot moi trong workdir.

## 15. Quy Tac Chon Luong Phat Trien

Hoi cac cau nay:

1. Tinh nang co can sua binary/project co san khong?

   Co -> patch recipe co san.

2. Tinh nang co the chay nhu service/tool rieng khong?

   Co -> tao recipe rieng.

3. Package co san da ho tro config file chua?

   Co -> them config/data qua `.bbappend`.

4. Thay doi chi la flag build hoac bien recipe?

   Co -> `.bbappend` sua variable.

5. Dang thu nghiem source cua recipe co san?

   Dung `devtool`.

6. Muon thay doi song qua build clean, sang may khac van co?

   Phai dua vao layer: patch, recipe, config, `.bbappend`.

## 16. Vi Du Tong Hop Tu Lannister

```text
Them Redfish API:
  recipe co san: bmcweb
  cach lam: patch bmcweb
  file: recipes-phosphor/interfaces/bmcweb/0001-add-API-test.patch

Secure boot + U-Boot prompt password:
  recipe co san: u-boot-aspeed-sdk
  cach lam: patch U-Boot + config fragment
  file: recipes-bsp/u-boot/u-boot-aspeed-sdk/*.patch

Fan control theo nhiet do:
  module rieng
  cach lam: recipe moi + service systemd
  file: recipes-phosphor/fans/lannister-thermal-control_1.0.bb

Login rate limit:
  module PAM rieng + sua PAM config cua libpam
  cach lam: recipe moi pam-lannister-rate-limit + libpam bbappend
  file: recipes-extended/pam/

Sensor QEMU:
  config data cho phosphor-hwmon
  cach lam: bbappend + hwmon .conf
  file: recipes-phosphor/sensors/phosphor-hwmon_%.bbappend
```

## 17. Dieu Can Nho

Yocto build co tinh lap lai. Moi thay doi can nam trong metadata.

Neu thay doi nam o:

```text
meta-wistron/meta-lannister/
```

thi co the commit, review, share, build lai.

Neu thay doi chi nam o:

```text
build/lannister-qemu/tmp/work/
build/lannister-qemu/workspace/sources/
```

thi do moi chi la thay doi tam thoi. Can bien no thanh patch/recipe/config trong
layer truoc khi coi la hoan tat.
