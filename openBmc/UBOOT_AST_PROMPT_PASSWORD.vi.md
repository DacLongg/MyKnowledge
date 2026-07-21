# Huong Dan Phat Trien Tinh Nang Nhap Password De Vao ast#

> **Loại tài liệu: Demo/case study.** Đây là một cách bảo vệ U-Boot console cho
> cấu hình cụ thể, không phải policy production mặc định. Các lựa chọn tổng quát
> về console, environment và recovery nằm trong
> [Kiến trúc bảo mật OpenBMC](03_OPENBMC_SECURITY_ARCHITECTURE.vi.md).

Tai lieu nay mo ta cach bao ve U-Boot command prompt `ast#` tren
`lannister-qemu`.

Muc tieu:

- Van giu flow `Hit any key to stop autoboot`.
- Sau khi bam phim bat ky, user phai nhap password moi vao duoc `ast#`.
- User co the nhap `exit` tai password prompt cua autoboot de boot tiep.
- Neu boot command fail, vi du secure boot fail, U-Boot cung phai hoi password
  truoc khi cho vao `ast#`.

## 1. Van De Can Giai Quyet

Neu chi bat secure boot nhung de U-Boot prompt mo, user co serial console co the:

```text
setenv verify no
run bootcmd
```

Dieu nay lam yeu demo secure boot, vi user co the tat verify FIT trong U-Boot.

Co hai duong vao `ast#` can bao ve:

- Duong 1: user bam phim trong countdown `Hit any key to stop autoboot`.
- Duong 2: `bootcmd` fail, U-Boot quay ve CLI, vi du FIT signature sai.

Patch `0002` xu ly duong 1. Patch `0003` xu ly duong 2.

## 2. Cac File Lien Quan

```text
meta-wistron/meta-lannister/recipes-bsp/u-boot/
├── u-boot-aspeed-sdk_%.bbappend
└── u-boot-aspeed-sdk/
    ├── lannister-autoboot-password.cfg
    ├── 0002-lannister-password-protect-u-boot-shell.patch
    └── 0003-lannister-require-password-before-u-boot-cli.patch
```

Y nghia:

- `lannister-autoboot-password.cfg`: bat U-Boot autoboot password va luu hash password.
- `0002-lannister-password-protect-u-boot-shell.patch`: doi flow autoboot interruption.
- `0003-lannister-require-password-before-u-boot-cli.patch`: chan moi duong vao `cli_loop()`.
- `u-boot-aspeed-sdk_%.bbappend`: them config va patch vao recipe U-Boot.

## 3. Cau Hinh Password Trong U-Boot

Trong `lannister-autoboot-password.cfg`:

```text
CONFIG_BOOTDELAY=5
CONFIG_AUTOBOOT_KEYED=y
CONFIG_AUTOBOOT_PROMPT="Hit any key to stop autoboot: %2d "
CONFIG_AUTOBOOT_ENCRYPTION=y
CONFIG_AUTOBOOT_STOP_STR_SHA256="5d953a0f660e3c5db5223eebeaa47a10432c2f8bf4829278d0bfa1effefe4d02"
```

Y nghia:

- `CONFIG_BOOTDELAY=5`: countdown 5 giay truoc khi chay `bootcmd`.
- `CONFIG_AUTOBOOT_KEYED=y`: bat logic stop autoboot co xac thuc.
- `CONFIG_AUTOBOOT_PROMPT`: hien prompt quen thuoc.
- `CONFIG_AUTOBOOT_ENCRYPTION=y`: dung hash thay vi plaintext password.
- `CONFIG_AUTOBOOT_STOP_STR_SHA256`: SHA256 cua password.

Password demo:

```text
0penBmc
```

Hash password moi:

```bash
printf %s 'mat_khau_moi' | sha256sum
```

Lay cot dau tien cua output va thay vao `CONFIG_AUTOBOOT_STOP_STR_SHA256`.

## 4. Dua Config Va Patch Vao Recipe

Trong `u-boot-aspeed-sdk_%.bbappend`:

```bitbake
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"

SRC_URI:append = " \
    file://0001-smbios-include-timestamp-for-U_BOOT_DMI_DATE.patch \
    file://0002-lannister-password-protect-u-boot-shell.patch \
    file://0003-lannister-require-password-before-u-boot-cli.patch \
    file://lannister-autoboot-password.cfg \
"
```

Y nghia:

- `FILESEXTRAPATHS`: them thu muc chua patch/config vao search path cua BitBake.
- `SRC_URI:append`: yeu cau BitBake lay them cac file nay vao recipe U-Boot.
- Patch duoc apply trong `do_patch`.
- Config fragment duoc merge trong `do_configure`.

## 5. Patch 0002: Bao Ve Duong Stop Autoboot

U-Boot goc voi `CONFIG_AUTOBOOT_KEYED` yeu cau user go dung stop string ngay
trong countdown. Flow nay khong phu hop muc tieu demo, vi ta muon:

1. Bam phim bat ky de dung countdown.
2. Sau do moi hoi password.
3. Cho phep `exit` de boot tiep.

Patch `0002-lannister-password-protect-u-boot-shell.patch` sua
`common/autoboot.c`.

Logic chinh:

```c
static int passwd_abort(uint64_t etime)
{
    int abort = 0;

    do {
        if (tstc()) {
            (void)getc();
            abort = 1;
        }
    } while (!abort && get_ticks() <= etime);

    if (!abort)
        return 0;

    puts("\nAutoboot interrupted. Authentication required.\n");

    return password_prompt_abort();
}
```

Y nghia:

- `tstc()` kiem tra co phim duoc bam khong.
- `getc()` doc va bo ky tu do.
- Neu khong bam phim, tra `0`, U-Boot boot binh thuong.
- Neu bam phim, goi `password_prompt_abort()`.

`password_prompt_abort()`:

- Hoi `U-Boot password (or 'exit' to boot):`.
- Neu nhap `exit`, tra `0`, boot tiep.
- Neu nhap sai, hoi lai.
- Neu nhap dung, tra `1`, U-Boot vao CLI.

## 6. Patch 0003: Bao Ve Moi Duong Vao cli_loop()

Sau khi test secure boot, phat hien mot bypass:

```text
Error loading kernel FIT image
ast#
```

Ly do:

- Secure boot fail khong di qua flow stop autoboot.
- U-Boot quay ve `cli_loop()` truc tiep.
- Patch `0002` khong bao ve duong nay.

Patch `0003-lannister-require-password-before-u-boot-cli.patch` them:

```text
common/lannister_shell_auth.c
include/lannister_shell_auth.h
```

Va sua:

```text
common/Makefile
common/autoboot.c
common/cli.c
```

### 6.1. Them Helper Auth Chung

`common/lannister_shell_auth.c` chua:

- `password_matches_sha256()`: hash password user nhap va so voi
  `CONFIG_AUTOBOOT_STOP_STR_SHA256`.
- `lannister_shell_auth_prompt()`: hoi password theo mode.
- `lannister_shell_auth_mark_unlocked()`: danh dau session U-Boot da auth.

Y nghia cua bien in-RAM:

```c
static int shell_unlocked;
```

- Neu user da nhap dung password trong flow stop autoboot, vao `cli_loop()`
  khong bi hoi lai lan hai.
- Bien nay chi song trong RAM cua phien U-Boot hien tai.
- Reboot se mat trang thai authenticated.

### 6.2. Sua common/autoboot.c

Sau khi password dung:

```c
lannister_shell_auth_mark_unlocked();
```

Y nghia:

- Duong stop autoboot da authenticate.
- Khi U-Boot vao `cli_loop()`, helper biet shell da unlocked.
- Tranh trai nghiem bi hoi password hai lan lien tiep.

### 6.3. Sua common/cli.c

Trong `cli_loop()`:

```c
void cli_loop(void)
{
    lannister_shell_auth_prompt(0);

#ifdef CONFIG_HUSH_PARSER
    parse_file_outer();
```

Y nghia:

- Bat cu duong nao vao U-Boot CLI deu phai qua password gate.
- `allow_exit_boot = 0` nghia la khong hien option `exit`.
- Trong boot fail path, user khong the go `exit` de bypass vao shell.
- Chi khi password dung moi tiep tuc vao parser va hien `ast#`.

## 7. Build Va Verify

Tu repo root:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
source oe-init-build-env build/lannister-qemu
```

Kiem tra patch:

```bash
bitbake -C unpack -c patch u-boot-aspeed-sdk
```

Build U-Boot:

```bash
bitbake u-boot-aspeed-sdk
```

Build lai image:

```bash
bitbake obmc-phosphor-image
```

Y nghia:

- `do_patch`: bat loi patch khong apply.
- `u-boot-aspeed-sdk`: compile U-Boot va deploy binary moi.
- `obmc-phosphor-image`: tao `.static.mtd` moi chua U-Boot moi.

Kiem tra config:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc

rg -n "CONFIG_BOOTDELAY|CONFIG_AUTOBOOT_KEYED|CONFIG_AUTOBOOT_PROMPT|CONFIG_AUTOBOOT_ENCRYPTION|CONFIG_AUTOBOOT_STOP_STR_SHA256" \
  build/lannister-qemu/tmp/work/lannister_qemu-openbmc-linux-gnueabi/u-boot-aspeed-sdk/v2019.04+git/sources/build/.config
```

Ket qua mong doi:

```text
CONFIG_BOOTDELAY=5
CONFIG_AUTOBOOT_KEYED=y
CONFIG_AUTOBOOT_PROMPT="Hit any key to stop autoboot: %2d "
CONFIG_AUTOBOOT_ENCRYPTION=y
CONFIG_AUTOBOOT_STOP_STR_SHA256="5d953a0f660e3c5db5223eebeaa47a10432c2f8bf4829278d0bfa1effefe4d02"
```

## 8. Demo Duong Stop Autoboot

Chay QEMU:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
meta-wistron/meta-lannister/scripts/run-qemu-lannister.sh --reset \
  build/lannister-qemu/tmp/deploy/images/lannister-qemu/obmc-phosphor-image-lannister-qemu.static.mtd
```

Tai dong:

```text
Hit any key to stop autoboot:
```

Bam phim bat ky.

Ket qua:

```text
Autoboot interrupted. Authentication required.
U-Boot password (or 'exit' to boot):
```

Case `exit`:

```text
exit
Continuing autoboot.
```

Y nghia:

- User co the huy viec vao U-Boot shell va boot tiep.
- Khong can reboot neu bam nham phim.

Case sai password:

```text
bad
Invalid password.
U-Boot password (or 'exit' to boot):
```

Case dung password:

```text
0penBmc
Access granted.
ast#
```

## 9. Demo Duong Boot Fail Cung Bi Khoa

Tao bad signature image tu image moi:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc

cp build/lannister-qemu/tmp/deploy/images/lannister-qemu/obmc-phosphor-image-lannister-qemu.static.mtd \
  /tmp/lannister-badsig-cli-lock.mtd

cp build/lannister-qemu/tmp/deploy/images/lannister-qemu/fitImage \
  /tmp/fit-badsig-cli-lock.itb

FDT=build/lannister-qemu/tmp/sysroots-components/x86_64/dtc-native/usr/bin
NODE=/configurations/conf-aspeed-ast2600-evb.dtb/signature-1

sig=( $($FDT/fdtget -t bx /tmp/fit-badsig-cli-lock.itb $NODE value) )
sig[0]=00
$FDT/fdtput -t bx /tmp/fit-badsig-cli-lock.itb $NODE value "${sig[@]}"

dd if=/tmp/fit-badsig-cli-lock.itb of=/tmp/lannister-badsig-cli-lock.mtd \
  bs=1K seek=1024 conv=notrunc
```

Chay QEMU:

```bash
meta-wistron/meta-lannister/scripts/run-qemu-lannister.sh --reset \
  /tmp/lannister-badsig-cli-lock.mtd
```

Ket qua mong doi:

```text
Error loading kernel FIT image
U-Boot password:
```

Nhap sai:

```text
bad
Invalid password.
U-Boot password:
```

Nhap dung:

```text
0penBmc
Access granted.
ast#
```

Y nghia:

- Secure boot fail khong con lam U-Boot roi thang vao command prompt.
- Tat ca command nhu `setenv`, `printenv`, `sf read`, `bootm` deu bi chan den khi auth dung.

## 10. Luu Y Bao Mat

Han che cua demo hien tai:

- Password nhap bang `cli_readline()`, co the bi echo ra console.
- Hash password nam trong U-Boot config.
- U-Boot environment van co the co bien `bootstopkeysha256`.
- Sau khi da vao `ast#`, user authenticated van co the `setenv verify no`.

Neu lam production, nen can nhac:

- Nhap password khong echo.
- Khong cho override hash qua environment.
- Khoa hoac remove cac command nguy hiem nhu `setenv`, `saveenv`, `mw`, `sf`.
- Bat `CONFIG_ENV_IS_NOWHERE` hoac chinh policy environment phu hop.
- Gan secure boot enforcement vao hardware root of trust, khong chi U-Boot policy.

## 11. Checklist Nhanh

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
source oe-init-build-env build/lannister-qemu
bitbake -C unpack -c patch u-boot-aspeed-sdk
bitbake u-boot-aspeed-sdk
bitbake obmc-phosphor-image

cd /media/ddragon/longnd43/bmc_project/openbmc
meta-wistron/meta-lannister/scripts/run-qemu-lannister.sh --reset \
  build/lannister-qemu/tmp/deploy/images/lannister-qemu/obmc-phosphor-image-lannister-qemu.static.mtd
```

Ket qua can thay khi stop autoboot:

```text
U-Boot password (or 'exit' to boot):
```

Ket qua can thay khi secure boot fail:

```text
Error loading kernel FIT image
U-Boot password:
```
