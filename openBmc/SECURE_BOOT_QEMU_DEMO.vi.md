# Huong Dan Phat Trien Va Demo Secure Boot Voi Lannister QEMU

> **Loại tài liệu: Demo/case study.** Nội dung chứng minh U-Boot Verified Boot
> cho OS FIT trên QEMU; nó không chứng minh chuỗi secure boot đầy đủ trên SoC.
> Đọc [Kiến trúc bảo mật OpenBMC](03_OPENBMC_SECURITY_ARCHITECTURE.vi.md) để đặt
> demo này đúng vị trí trong root of trust và threat model tổng thể.

Tai lieu nay mo ta cach trien khai demo secure boot cho machine
`lannister-qemu` trong OpenBMC.

Pham vi demo:

- BitBake ky FIT image bang RSA.
- U-Boot nhung public key va verify FIT khi boot.
- QEMU boot image hop le thanh cong.
- QEMU bi chan boot khi FIT bi sua data hoac signature.

Luu y quan trong:

- Day la demo U-Boot verified boot, khong phai hardware secure boot day du.
- QEMU khong mo phong day du AST2600 ROM/OTP secure boot chain.
- SPL trong demo nay khong verify U-Boot proper. U-Boot proper verify OS FIT.
- Voi board that, can them root of trust trong ROM/OTP/eFuse va quy trinh quan ly key rieng.

## 1. Cac File Lien Quan

```text
meta-wistron/meta-lannister/
├── conf/
│   ├── layer.conf
│   └── machine/lannister-qemu.conf
├── secure-boot/devkeys/
│   ├── lannister_fit.key
│   └── lannister_fit.crt
└── recipes-bsp/u-boot/
    ├── u-boot-aspeed-sdk_%.bbappend
    └── u-boot-aspeed-sdk/
        ├── lannister-qemu-rsa-software-verify.cfg
        ├── lannister-autoboot-password.cfg
        ├── 0002-lannister-password-protect-u-boot-shell.patch
        └── 0003-lannister-require-password-before-u-boot-cli.patch
```

Y nghia:

- `layer.conf`: tao bien `LANNISTER_LAYERDIR` de cac file khac tham chieu dung root cua layer.
- `lannister-qemu.conf`: bat signed FIT cho machine QEMU.
- `secure-boot/devkeys`: chua key demo dung de ky FIT.
- `u-boot-aspeed-sdk_%.bbappend`: dua config fragment va patch vao recipe U-Boot.
- `lannister-qemu-rsa-software-verify.cfg`: ep U-Boot QEMU dung software SHA/RSA.
- `0002` va `0003`: bao ve U-Boot prompt. Chi tiet nam trong tai lieu password rieng.

## 2. Khai Bao Duong Dan Layer

Trong `conf/layer.conf`:

```bitbake
LANNISTER_LAYERDIR := "${LAYERDIR}"
```

Y nghia:

- `${LAYERDIR}` la duong dan layer hien tai.
- Machine config can duong dan nay de tro toi `secure-boot/devkeys`.
- Neu hardcode sai path hoac copy key vao sai vi tri, BitBake se bao loi khong tim thay `.key` hoac `.crt`.

## 3. Tao Va Luu Key Demo

Key demo hien co:

```text
meta-wistron/meta-lannister/secure-boot/devkeys/lannister_fit.key
meta-wistron/meta-lannister/secure-boot/devkeys/lannister_fit.crt
```

Y nghia:

- `lannister_fit.key`: private key, dung tai build host de ky FIT.
- `lannister_fit.crt`: certificate/public key, dung de nhung vao U-Boot DTB.
- `UBOOT_SIGN_KEYNAME = "lannister_fit"` lam BitBake tim cap file:
  - `lannister_fit.key`
  - `lannister_fit.crt`

Neu can tao lai dev key:

```bash
mkdir -p meta-wistron/meta-lannister/secure-boot/devkeys

openssl genrsa \
  -out meta-wistron/meta-lannister/secure-boot/devkeys/lannister_fit.key \
  2048

openssl req -batch -new -x509 \
  -key meta-wistron/meta-lannister/secure-boot/devkeys/lannister_fit.key \
  -out meta-wistron/meta-lannister/secure-boot/devkeys/lannister_fit.crt \
  -subj "/CN=Lannister FIT Demo/"
```

Khong dung key demo nay cho production. Private key production khong nen commit
vao repo dung chung.

## 4. Bat Signed FIT Cho Machine QEMU

Trong `conf/machine/lannister-qemu.conf`:

```bitbake
LANNISTER_SECURE_BOOT_KEYDIR = "${LANNISTER_LAYERDIR}/secure-boot/devkeys"

UBOOT_SIGN_ENABLE = "1"
UBOOT_SIGN_KEYDIR = "${LANNISTER_SECURE_BOOT_KEYDIR}"
UBOOT_SIGN_KEYNAME = "lannister_fit"

FIT_GENERATE_KEYS = "0"
FIT_HASH_ALG = "sha256"
FIT_SIGN_ALG = "rsa2048"
FIT_SIGN_NUMBITS = "2048"
FIT_SIGN_INDIVIDUAL = "0"

SOCSEC_SIGN_ENABLE = "0"
```

Y nghia tung bien:

- `UBOOT_SIGN_ENABLE = "1"`: bat flow ky FIT va nhung public key vao U-Boot.
- `UBOOT_SIGN_KEYDIR`: thu muc chua key.
- `UBOOT_SIGN_KEYNAME`: ten key, khong co duoi `.key` hoac `.crt`.
- `FIT_GENERATE_KEYS = "0"`: khong tu sinh key moi, dung key trong layer.
- `FIT_HASH_ALG = "sha256"`: hash payload bang SHA256.
- `FIT_SIGN_ALG = "rsa2048"`: ky bang RSA 2048 bit.
- `FIT_SIGN_NUMBITS = "2048"`: do dai RSA key.
- `FIT_SIGN_INDIVIDUAL = "0"`: ky FIT configuration, public key trong U-Boot co `required = "conf"`.
- `SOCSEC_SIGN_ENABLE = "0"`: tat Aspeed SOCSEC signing vi QEMU khong verify ROM/OTP.

## 5. Ep QEMU Dung Software RSA Verify

Trong `recipes-bsp/u-boot/u-boot-aspeed-sdk_%.bbappend`:

```bitbake
SRC_URI:append:lannister-qemu = " \
    file://lannister-qemu-rsa-software-verify.cfg \
"
```

Trong `lannister-qemu-rsa-software-verify.cfg`:

```text
# CONFIG_ASPEED_HACE is not set
# CONFIG_ASPEED_HACE_V1 is not set
# CONFIG_ASPEED_ACRY is not set
# CONFIG_SHA_HW_ACCEL is not set
# CONFIG_SHA_PROG_HW_ACCEL is not set
# CONFIG_SPL_FIT_SIGNATURE is not set
# CONFIG_SPL_RSA is not set
CONFIG_RSA_SOFTWARE_EXP=y
```

Y nghia:

- U-Boot tren AST2600 co the dung hardware crypto engine HACE/ACRY.
- QEMU khong mo phong du phan crypto engine nay cho demo verified boot.
- Neu de hardware crypto, verify co the treo hoac dung tai dong:

  ```text
  Verifying Hash Integrity ... sha256,rsa2048:lannister_fit
  ```

- Tat hardware accel buoc U-Boot dung software SHA/RSA, phu hop cho QEMU.
- Tat `CONFIG_SPL_FIT_SIGNATURE` va `CONFIG_SPL_RSA` de tranh SPL vuot size trong demo QEMU.

## 6. Co Che Hardware RSA Va Software RSA

Trong demo nay, "hardware RSA" va "software RSA" khong phai hai kieu secure
boot khac nhau. Chung la hai cach thuc thi cung mot phep verify chu ky RSA.

Ket qua bao mat mong doi giong nhau:

- FIT image duoc ky bang private key tai build host.
- U-Boot chi giu public key.
- Khi boot, U-Boot dung public key de verify signature trong FIT.
- Neu data hoac signature bi sua, verify fail va U-Boot khong boot kernel.

Khac nhau nam o noi thuc hien phep tinh:

- Hardware RSA: U-Boot day mot phan cong viec SHA/RSA xuong crypto engine cua SoC.
- Software RSA: CPU chay code C trong U-Boot de tinh SHA/RSA.

### 6.1. U-Boot Verify FIT Nhu The Nao

Flow verified boot cua FIT trong U-Boot:

1. U-Boot doc FIT image tu flash vao RAM.

2. U-Boot chon configuration, vi du:

   ```text
   conf-aspeed-ast2600-evb.dtb
   ```

3. U-Boot doc cac node hash va signature trong FIT:

   ```text
   /images/kernel-1/hash-1
   /images/ramdisk-1/hash-1
   /images/fdt-aspeed-ast2600-evb.dtb/hash-1
   /configurations/conf-aspeed-ast2600-evb.dtb/signature-1
   ```

4. U-Boot tinh lai hash cua payload:

   ```text
   sha256(kernel data)
   sha256(ramdisk data)
   sha256(fdt data)
   ```

5. U-Boot verify signature cua configuration bang public key trong U-Boot DTB:

   ```text
   /signature/key-lannister_fit
   ```

6. Neu verify thanh cong:

   ```text
   Verifying Hash Integrity ... sha256,rsa2048:lannister_fit+ OK
   ```

   U-Boot load kernel, ramdisk va device tree.

7. Neu hash hoac signature sai:

   ```text
   Bad Data Hash
   ERROR: can't get kernel image!
   ```

   U-Boot dung boot.

Y nghia:

- Private key khong nam tren BMC image.
- BMC/U-Boot chi can public key de verify.
- Sua bat ky byte nao trong payload hoac signature deu lam verify fail, neu
  `verify=yes`.

### 6.2. RSA Verify Thuc Chat Lam Gi

Khi build, tool tao FIT tinh hash roi ky hash bang private key.

Khi boot, U-Boot verify bang public key. Voi RSA, buoc nang nhat la phep tinh
so lon:

```text
signature^public_exponent mod modulus
```

Sau phep tinh nay, U-Boot kiem tra padding va hash ben trong chu ky co khop voi
hash vua tinh lai tu FIT khong.

Noi ngan gon:

- SHA256 tra loi cau hoi: data hien tai co dung voi hash trong FIT khong.
- RSA verify tra loi cau hoi: hash/signature nay co duoc tao boi private key
  tuong ung public key trong U-Boot khong.

### 6.3. Hardware RSA La Gi

Tren AST2600, SoC co cac khoi crypto hardware. Trong context U-Boot/Aspeed:

- HACE thuong duoc dung cho hash/crypto acceleration.
- ACRY thuong duoc dung cho asymmetric crypto acceleration, gom cac phep tinh
  so lon can cho RSA.

Khi bat hardware acceleration, U-Boot driver se:

1. Chuan bi input trong RAM, vi du hash buffer, signature, modulus, exponent.
2. Cau hinh register cua crypto engine.
3. Yeu cau hardware chay phep tinh.
4. Cho hardware bao hoan thanh bang polling hoac interrupt.
5. Doc ket qua ve va tiep tuc so sanh verify.

Uu diem:

- Nhanh hon software, nhat la voi RSA key lon.
- Giam CPU time trong bootloader.
- Phu hop board that neu driver va hardware duoc khoi tao dung.

Han che:

- Phu thuoc clock/reset/register/DMA cua SoC.
- Phu thuoc driver U-Boot cho dung revision hardware.
- Tren emulator nhu QEMU, neu crypto engine khong duoc mo phong day du, U-Boot
  co the treo khi cho hardware tra ket qua.

Config lien quan:

```text
CONFIG_ASPEED_HACE
CONFIG_ASPEED_ACRY
CONFIG_SHA_HW_ACCEL
CONFIG_SHA_PROG_HW_ACCEL
```

### 6.4. Software RSA La Gi

Software RSA la viec U-Boot tu tinh toan bang CPU, khong day cong viec xuong
crypto hardware.

Trong flow nay:

1. U-Boot doc FIT vao RAM nhu binh thuong.
2. U-Boot tinh SHA256 bang code software neu hardware SHA bi tat.
3. U-Boot thuc hien RSA modular exponentiation bang code software.
4. U-Boot so sanh ket qua voi hash cua FIT.

Config quan trong:

```text
CONFIG_RSA_SOFTWARE_EXP=y
```

Trong demo QEMU, ta tat cac hardware crypto config:

```text
# CONFIG_ASPEED_HACE is not set
# CONFIG_ASPEED_ACRY is not set
# CONFIG_SHA_HW_ACCEL is not set
# CONFIG_SHA_PROG_HW_ACCEL is not set
CONFIG_RSA_SOFTWARE_EXP=y
```

Y nghia:

- U-Boot khong goi hardware crypto engine.
- Viec verify chay hoan toan bang CPU emulated cua QEMU.
- Cham hon hardware nhung on dinh hon trong QEMU.
- Ket qua verify ve mat bao mat van la cung mot phep RSA/SHA.

### 6.5. Vi Sao QEMU Can Software RSA

QEMU `ast2600-evb` mo phong du nhieu phan de boot OpenBMC, nhung khong dam bao
mo phong day du tat ca hanh vi cua AST2600 HACE/ACRY theo cach U-Boot driver
mong doi.

Neu U-Boot dung hardware RSA/SHA trong QEMU, co the gap hien tuong:

```text
Verifying Hash Integrity ... sha256,rsa2048:lannister_fit
```

Sau do boot dung lai.

Giai thich:

- U-Boot da vao buoc verify FIT.
- Driver gui cong viec xuong crypto engine.
- QEMU khong tra ket qua nhu hardware that.
- U-Boot tiep tuc cho engine hoan thanh, nen nhin nhu bi treo.

Khi ep software RSA:

```text
CONFIG_RSA_SOFTWARE_EXP=y
```

U-Boot khong can hardware engine, nen QEMU verify duoc:

```text
Verifying Hash Integrity ... sha256,rsa2048:lannister_fit+ OK
```

### 6.6. Hardware RSA Co Bao Mat Hon Software RSA Khong

Trong demo FIT verified boot nay, cau tra loi thuc dung la: khong mac dinh.

Ly do:

- Private key nam tren build host, khong nam trong BMC.
- U-Boot chi co public key, public key khong can giu bi mat.
- Hardware hay software cung verify cung mot signature bang cung public key.
- Neu input, key va thuat toan giong nhau, ket qua accept/reject phai giong nhau.

Hardware acceleration chu yeu giup:

- Tang toc.
- Giam CPU time.
- Phu hop boot production tren board that.

Bao mat production den tu:

- Public key duoc bao ve/chot trong root of trust dung cach.
- ROM/SPL/U-Boot chain khong bi thay the.
- Environment va command nguy hiem trong U-Boot bi khoa.
- Private key production duoc quan ly ngoai repo.

Vi vay, dung software RSA trong QEMU khong lam demo "kem secure" ve logic verify
FIT. No chi khac backend tinh toan.

### 6.7. Y Nghia Cua Viec Tat SPL RSA Trong Demo

Trong config QEMU:

```text
# CONFIG_SPL_FIT_SIGNATURE is not set
# CONFIG_SPL_RSA is not set
```

Y nghia:

- SPL khong verify U-Boot proper trong demo nay.
- U-Boot proper verify OS FIT.
- Ly do chinh la size cua SPL QEMU/demo bi gioi han; bat software RSA trong SPL
  co the lam SPL vuot size.

He qua:

- Demo nay chung minh U-Boot verified boot cho kernel/ramdisk/DTB.
- Demo nay khong chung minh full chain ROM -> SPL -> U-Boot -> kernel.

Voi board that, neu muc tieu la secure boot day du, can xu ly them:

- ROM/OTP hoac SoC secure boot verify SPL/U-Boot.
- SPL verify U-Boot proper neu chain yeu cau.
- U-Boot verify FIT kernel.
- Khoa U-Boot environment/prompt theo security policy.

## 7. Them Config Va Patch Vao U-Boot Recipe

Trong `recipes-bsp/u-boot/u-boot-aspeed-sdk_%.bbappend`:

```bitbake
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"

SRC_URI:append = " \
    file://0001-smbios-include-timestamp-for-U_BOOT_DMI_DATE.patch \
    file://0002-lannister-password-protect-u-boot-shell.patch \
    file://0003-lannister-require-password-before-u-boot-cli.patch \
    file://lannister-autoboot-password.cfg \
"

SRC_URI:append:lannister-qemu = " \
    file://lannister-qemu-rsa-software-verify.cfg \
"
```

Y nghia:

- `FILESEXTRAPATHS`: cho BitBake tim file trong thu muc `u-boot-aspeed-sdk/`.
- `SRC_URI:append`: dua patch/config vao recipe goc.
- Patch C duoc apply trong `do_patch`.
- Config fragment duoc merge vao `.config` trong `do_configure`.
- `SRC_URI:append:lannister-qemu`: chi ap dung software RSA workaround cho QEMU, khong ap dung mac dinh cho board that.

## 8. Build Va Kiem Tra Patch

Tu repo root:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
source oe-init-build-env build/lannister-qemu
```

Kiem tra patch U-Boot apply sach:

```bash
bitbake -C unpack -c patch u-boot-aspeed-sdk
```

Y nghia:

- `-C unpack`: ep BitBake chay lai tu task `do_unpack`, tao source sach.
- `-c patch`: chi chay den task apply patch.
- Buoc nay bat loi patch sai context, thieu `Upstream-Status`, fuzz hoac hunk count sai.

Build U-Boot:

```bash
bitbake u-boot-aspeed-sdk
```

Y nghia:

- Kiem tra patch C build duoc.
- Deploy U-Boot moi vao `tmp/deploy/images/lannister-qemu/`.

Build lai image:

```bash
bitbake obmc-phosphor-image
```

Y nghia:

- Tao lai `.static.mtd` chua U-Boot moi va FIT moi.
- Neu chi build U-Boot ma khong build lai image, QEMU co the van dung flash image cu.

## 9. Kiem Tra FIT Da Duoc Ky

Tro lai repo root neu dang o trong build dir:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
```

Tim `dumpimage`:

```bash
find build/lannister-qemu/tmp/work -path '*/tools/dumpimage' -type f
```

Xem thong tin FIT:

```bash
DUMPIMAGE=build/lannister-qemu/tmp/work/lannister_qemu-openbmc-linux-gnueabi/u-boot-aspeed-sdk/v2019.04+git/sources/build/tools/dumpimage

$DUMPIMAGE -l build/lannister-qemu/tmp/deploy/images/lannister-qemu/fitImage
```

Ket qua mong doi co signature, vi du:

```text
Sign algo: sha256,rsa2048:lannister_fit
```

Neu `mkimage -l` bao `verify_header failed`, dung `dumpimage -l` de inspect FIT.

## 10. Kiem Tra Public Key Trong U-Boot DTB

Dung `fdtget`:

```bash
FDT=build/lannister-qemu/tmp/sysroots-components/x86_64/dtc-native/usr/bin

$FDT/fdtget \
  build/lannister-qemu/tmp/deploy/images/lannister-qemu/u-boot.dtb \
  /signature/key-lannister_fit required
```

Ket qua mong doi:

```text
conf
```

Y nghia:

- U-Boot DTB co node `/signature/key-lannister_fit`.
- Thuoc tinh `required = "conf"` yeu cau U-Boot verify signature tren FIT configuration.
- Neu signature sai va `verify=yes`, U-Boot phai chan boot.

## 11. Boot Image Hop Le Tren QEMU

Chay QEMU voi image moi:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
meta-wistron/meta-lannister/scripts/run-qemu-lannister.sh --reset \
  build/lannister-qemu/tmp/deploy/images/lannister-qemu/obmc-phosphor-image-lannister-qemu.static.mtd
```

Y nghia:

- `--reset`: copy image deploy vao QEMU flash state moi.
- Neu khong co `--reset`, QEMU co the tiep tuc dung flash state cu.

Ket qua mong doi:

```text
Verifying Hash Integrity ... sha256,rsa2048:lannister_fit+ OK
Starting kernel ...
```

Neu boot tiep vao Linux, demo signed FIT thanh cong.

## 12. Demo Boot Fail Khi Sua Kernel Data

Case nay sua payload that, nen hash cua kernel khong con khop.

Tao image loi:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc

cp build/lannister-qemu/tmp/deploy/images/lannister-qemu/obmc-phosphor-image-lannister-qemu.static.mtd \
  /tmp/lannister-secureboot-bad.mtd

printf '\x00' | dd of=/tmp/lannister-secureboot-bad.mtd \
  bs=1 seek=$((1024 * 1024 + 4096)) count=1 conv=notrunc
```

Chay QEMU:

```bash
meta-wistron/meta-lannister/scripts/run-qemu-lannister.sh --reset \
  /tmp/lannister-secureboot-bad.mtd
```

Ket qua mong doi:

```text
Verifying Hash Integrity ... sha256 error!
Bad hash value for 'hash-1' hash node in 'kernel-1' image node
Bad Data Hash
ERROR: can't get kernel image!
Error loading kernel FIT image
U-Boot password:
```

Y nghia:

- Payload kernel bi sua.
- FIT hash khong khop.
- U-Boot chan boot truoc khi Linux chay.
- Sau patch bao ve prompt, U-Boot khong roi thang vao `ast#`; no hoi password truoc.

Khong dung case nay de demo `verify=no`, vi kernel data da bi pha, neu bo verify
thi Linux co the treo.

## 13. Demo Boot Fail Khi Chi Sua Signature

Case nay giu payload nguyen, chi sua signature. Khi `verify=yes`, U-Boot phai
chan boot. Neu sau khi authenticate vao `ast#` va tam thoi `setenv verify no`,
payload van co the boot vi kernel data khong bi pha.

Tao FIT co signature sai:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc

cp build/lannister-qemu/tmp/deploy/images/lannister-qemu/obmc-phosphor-image-lannister-qemu.static.mtd \
  /tmp/lannister-badsig.mtd

cp build/lannister-qemu/tmp/deploy/images/lannister-qemu/fitImage \
  /tmp/fit-badsig.itb

FDT=build/lannister-qemu/tmp/sysroots-components/x86_64/dtc-native/usr/bin
NODE=/configurations/conf-aspeed-ast2600-evb.dtb/signature-1

sig=( $($FDT/fdtget -t bx /tmp/fit-badsig.itb $NODE value) )
sig[0]=00
$FDT/fdtput -t bx /tmp/fit-badsig.itb $NODE value "${sig[@]}"

dd if=/tmp/fit-badsig.itb of=/tmp/lannister-badsig.mtd \
  bs=1K seek=1024 conv=notrunc
```

Y nghia:

- Copy `.static.mtd` moi de giu U-Boot moi.
- Copy `fitImage` ra `/tmp/fit-badsig.itb`.
- Doc signature hien co bang `fdtget`.
- Doi byte dau cua signature thanh `00`.
- Ghi FIT da sua vao offset `1 MiB` cua static MTD, la partition `kernel`.

Chay QEMU:

```bash
meta-wistron/meta-lannister/scripts/run-qemu-lannister.sh --reset \
  /tmp/lannister-badsig.mtd
```

Ket qua mong doi:

```text
Verifying Hash Integrity ... sha256,rsa2048:lannister_fit-  error!
Failed to verify required signature 'key-lannister_fit'
Bad Data Hash
ERROR: can't get kernel image!
Error loading kernel FIT image
U-Boot password:
```

Chi sau khi nhap dung password U-Boot, prompt moi xuat hien:

```text
0penBmc
Access granted.
ast#
```

Neu muon demo bypass tam thoi:

```text
setenv verify no
run bootcmd
```

Y nghia:

- `verify=yes`: U-Boot enforce signature.
- `verify=no`: U-Boot bo qua verify o lan boot hien tai.
- Production khong nen cho phep nguoi dung de dang thay `verify`; can khoa env hoac loai bo duong tat nay.

## 14. Cac Loi Thuong Gap

### BitBake bao thieu Upstream-Status

```text
QA Issue: Missing Upstream-Status in patch
```

Cach sua:

```text
Upstream-Status: Inappropriate [Lannister-specific secure boot demo policy]
```

Them dong nay vao header cua moi patch noi bo.

### BitBake bao key khong ton tai

```text
lannister_fit.key or .crt does not exist
```

Kiem tra:

```bash
ls meta-wistron/meta-lannister/secure-boot/devkeys/lannister_fit.key
ls meta-wistron/meta-lannister/secure-boot/devkeys/lannister_fit.crt
```

Kiem tra machine config:

```bitbake
LANNISTER_SECURE_BOOT_KEYDIR = "${LANNISTER_LAYERDIR}/secure-boot/devkeys"
UBOOT_SIGN_KEYNAME = "lannister_fit"
```

Khong nen copy key vao duong dan BitBake bao loi neu root cause la config path
sai. Sua path de BitBake tim dung key trong layer.

### QEMU dung o dong verify

Neu dung tai:

```text
Verifying Hash Integrity ... sha256,rsa2048:lannister_fit
```

Kiem tra config software RSA:

```bash
rg -n "CONFIG_RSA_SOFTWARE_EXP|CONFIG_ASPEED_HACE|CONFIG_ASPEED_ACRY|CONFIG_SPL_RSA" \
  build/lannister-qemu/tmp/work/lannister_qemu-openbmc-linux-gnueabi/u-boot-aspeed-sdk/v2019.04+git/sources/build/.config
```

Mong doi:

```text
CONFIG_RSA_SOFTWARE_EXP=y
# CONFIG_ASPEED_HACE is not set
# CONFIG_ASPEED_ACRY is not set
# CONFIG_SPL_RSA is not set
```

### Bad image qua nho

```text
Unsupported flash size: 1052673 bytes
```

Nguyen nhan:

- Copy sai path image.
- `cp` fail nhung lenh `dd` van tao file moi nho trong `/tmp`.

Path dung:

```text
build/lannister-qemu/tmp/deploy/images/lannister-qemu/obmc-phosphor-image-lannister-qemu.static.mtd
```

Kich thuoc mong doi:

```bash
stat -c '%n %s bytes' /tmp/lannister-badsig.mtd
```

Ket qua phai la `67108864 bytes` voi flash 64 MiB.

### Da build lai nhung badsig van vao ast# khong can password

Nguyen nhan:

- `/tmp/lannister-badsig.mtd` duoc tao tu image cu, ben trong van co U-Boot cu.

Cach sua:

- Build lai image.
- Tao lai `/tmp/lannister-badsig.mtd` tu `.static.mtd` moi.

## 15. Checklist Nhanh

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

Ket qua image hop le:

```text
sha256,rsa2048:lannister_fit+ OK
Starting kernel ...
```

Ket qua image bi sua:

```text
Error loading kernel FIT image
U-Boot password:
```
