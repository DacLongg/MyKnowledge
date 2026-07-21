# Huong Dan Phat Trien Tinh Nang Gioi Han Dang Nhap Sai Lien Tuc

> **Loại tài liệu: Demo/case study.** Module và thông số bên dưới thuộc một
> policy thử nghiệm. Thiết kế PAM/rate limiting tổng quát, các rủi ro DoS và
> yêu cầu production nằm trong
> [Kiến trúc bảo mật OpenBMC](03_OPENBMC_SECURITY_ARCHITECTURE.vi.md).

Tai lieu nay mo ta cach trien khai tinh nang gioi han nhap sai password cho
OpenBMC tren `lannister-qemu`.

Muc tieu:

- Neu user nhap sai password qua 5 lan, lan tiep theo phai doi 30 giay.
- Moi lan sai tiep theo sau khi het khoa se tang them 15 giay.
- Khi dang nhap dung, counter reset ve 0.
- Ap dung cho cac dich vu dung PAM common-auth, gom serial login, SSH va bmcweb.

## 1. Kien Truc Tong Quan

Tinh nang nay duoc trien khai bang PAM module rieng:

```text
pam_lannister_rate_limit.so
```

PAM stack goi module nay o 3 thoi diem:

- `preauth`: truoc khi kiem tra password, de xem user dang bi khoa khong.
- `authfail`: sau khi password sai, de tang counter va tinh thoi gian khoa.
- `authsucc`: sau khi password dung, de reset counter.

Trang thai duoc luu theo user trong:

```text
/run/lannister-auth-rate-limit
```

Y nghia:

- `/run` la tmpfs, nen trang thai khoa mat sau reboot.
- Phu hop demo QEMU.
- Neu production muon lock ton tai qua reboot, can chuyen sang duong dan persistent va can nhac rui ro bi lockout dai han.

## 2. Cac File Lien Quan

```text
meta-wistron/meta-lannister/recipes-extended/pam/
├── pam-lannister-rate-limit_1.0.bb
├── pam-lannister-rate-limit/
│   └── pam_lannister_rate_limit.cpp
├── libpam_%.bbappend
└── libpam/
    └── pam.d/common-auth
```

Y nghia:

- `pam_lannister_rate_limit.cpp`: code PAM module.
- `pam-lannister-rate-limit_1.0.bb`: recipe build module thanh `.so`.
- `libpam_%.bbappend`: dua module vao dependency cua `libpam-runtime`.
- `libpam/pam.d/common-auth`: override PAM common-auth cua OpenBMC de chen module rate-limit.

## 3. Code PAM Module

File:

```text
recipes-extended/pam/pam-lannister-rate-limit/pam_lannister_rate_limit.cpp
```

Gia tri mac dinh:

```c++
constexpr int defaultThreshold = 5;
constexpr int defaultInitialDelaySec = 30;
constexpr int defaultDelayIncrementSec = 15;
constexpr const char* defaultStateDir = "/run/lannister-auth-rate-limit";
```

Y nghia:

- `threshold = 5`: 5 lan sai dau tien chua bi delay.
- `initial_delay = 30`: lan sai thu 6 tao lock 30 giay.
- `increment = 15`: moi lan sai tiep theo tang delay them 15 giay.
- `stateDir`: thu muc luu state theo user.

State luu hai gia tri:

```c++
struct State
{
    int failures = 0;
    time_t lockUntil = 0;
};
```

Y nghia:

- `failures`: so lan auth fail lien tuc cua user.
- `lockUntil`: thoi diem duoc phep thu lai.

## 4. Cach Tinh Delay

Logic:

```c++
int delayForFailures(const Options& options, int failures)
{
    if (failures <= options.threshold)
    {
        return 0;
    }

    return options.initialDelaySec +
           ((failures - options.threshold - 1) * options.delayIncrementSec);
}
```

Bang vi du voi `threshold=5 initial_delay=30 increment=15`:

```text
Sai lan 1  -> delay 0
Sai lan 2  -> delay 0
Sai lan 3  -> delay 0
Sai lan 4  -> delay 0
Sai lan 5  -> delay 0
Sai lan 6  -> delay 30s
Sai lan 7  -> delay 45s
Sai lan 8  -> delay 60s
Sai lan 9  -> delay 75s
```

Khi user dang nhap dung, file state bi xoa, counter quay ve 0.

## 5. Xu Ly preauth

Mode `preauth` chay truoc `pam_unix.so`.

Neu user dang bi khoa:

```text
Too many failed login attempts. Try again in N seconds.
```

Va tra `PAM_AUTH_ERR`.

Y nghia:

- Password chua duoc kiem tra.
- User khong the spam password trong thoi gian khoa.
- PAM stack dung som vi trong `common-auth` dung control flag `requisite`.

## 6. Xu Ly authfail

Mode `authfail` chay khi `pam_unix.so` va `pam_ldap.so` khong authenticate
thanh cong.

Hanh dong:

1. Lock state file cua user bang `flock`.
2. Doc state hien tai.
3. Tang `failures`.
4. Tinh delay.
5. Neu delay > 0, set `lockUntil = now + delay`.
6. Ghi state.
7. Tra `PAM_AUTH_ERR`.

Y nghia:

- Moi lan password sai deu tang counter.
- `flock` tranh race neu co nhieu login request cung luc.
- State theo user, nen user nay bi khoa khong anh huong user khac.

## 7. Xu Ly authsucc

Mode `authsucc` chay khi auth module truoc do thanh cong.

Hanh dong:

```c++
unlink(statePath);
```

Y nghia:

- Xoa state cua user.
- Lan dang nhap dung reset counter ve 0.
- Cac lan sai sau do bat dau lai tu dau.

## 8. Recipe Build PAM Module

File:

```text
recipes-extended/pam/pam-lannister-rate-limit_1.0.bb
```

Noi dung chinh:

```bitbake
SUMMARY = "Lannister PAM login rate limit module"
LICENSE = "Apache-2.0"

SRC_URI = "file://pam_lannister_rate_limit.cpp"

DEPENDS = "libpam"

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

- Build C++ thanh shared object PAM.
- Link voi `libpam`.
- Install vao `${base_libdir}/security`, la noi PAM tim module.
- Tren target, path thuong la:

  ```text
  /usr/lib/security/pam_lannister_rate_limit.so
  ```

## 9. Dua Module Vao Image

File:

```text
recipes-extended/pam/libpam_%.bbappend
```

Noi dung:

```bitbake
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"

RDEPENDS:${PN}-runtime:append = " pam-lannister-rate-limit"
```

Y nghia:

- `FILESEXTRAPATHS`: de BitBake uu tien lay file `pam.d/common-auth` trong layer Lannister.
- `RDEPENDS:${PN}-runtime`: dam bao package runtime cua libpam keo theo module moi.
- Khi image co `libpam-runtime`, module `pam-lannister-rate-limit` se duoc cai vao rootfs.

Luu y:

- `meta-phosphor/recipes-extended/pam/libpam_%.bbappend` da them
  `file://pam.d/common-auth` vao `SRC_URI`.
- Layer Lannister dat file cung path `libpam/pam.d/common-auth`, nen BitBake se lay ban override cua Lannister nho `FILESEXTRAPATHS:prepend`.

## 10. Chen Module Vao PAM common-auth

File:

```text
recipes-extended/pam/libpam/pam.d/common-auth
```

Phan Lannister chen vao:

```text
auth    requisite                       pam_lannister_rate_limit.so preauth threshold=5 initial_delay=30 increment=15

auth    [success=2 default=ignore]      pam_unix.so quiet
-auth   [success=1 default=ignore]      pam_ldap.so ignore_unknown_user ignore_authinfo_unavail

auth    [default=die]                   pam_lannister_rate_limit.so authfail threshold=5 initial_delay=30 increment=15
auth    sufficient                      pam_lannister_rate_limit.so authsucc threshold=5 initial_delay=30 increment=15
auth    requisite                       pam_deny.so
auth    required                        pam_permit.so
```

Y nghia control flow:

- `preauth requisite`: neu user dang bi khoa, dung ngay va fail.
- `pam_unix.so`: thu password local user.
- `pam_ldap.so`: thu LDAP neu co, dong bat dau bang `-auth` cho phep module missing ma khong fail toan stack.
- `authfail [default=die]`: chi chay khi cac auth module truoc do khong success; tang counter va fail.
- `authsucc sufficient`: chay khi auth module truoc do success; reset counter va tra success.
- `pam_deny.so`: fallback deny neu flow bat thuong.
- `pam_permit.so`: giu cau truc PAM common-auth goc.

## 11. Build Va Kiem Tra Package

Tu repo root:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
source oe-init-build-env build/lannister-qemu
```

Build module:

```bash
bitbake pam-lannister-rate-limit
```

Build libpam de kiem tra override `common-auth`:

```bash
bitbake libpam
```

Build image:

```bash
bitbake obmc-phosphor-image
```

Y nghia:

- `pam-lannister-rate-limit`: kiem tra module compile duoc.
- `libpam`: kiem tra file PAM config duoc lay va package duoc.
- `obmc-phosphor-image`: tao image QEMU co module va PAM config moi.

## 12. Kiem Tra Tren Rootfs Build

Sau build image, co the tim module trong rootfs/workdir:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc

find build/lannister-qemu/tmp/work -path '*/pam_lannister_rate_limit.so' -type f | rg '/(image|rootfs|packages-split)/'
```

Kiem tra `common-auth` trong package/image:

```bash
find build/lannister-qemu/tmp/work -path '*/image/etc/pam.d/common-auth' -type f
```

Neu QEMU da boot, kiem tra tren target:

```bash
ls -l /usr/lib/security/pam_lannister_rate_limit.so
sed -n '1,80p' /etc/pam.d/common-auth
```

## 13. Test Serial Login

Chay QEMU:

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
meta-wistron/meta-lannister/scripts/run-qemu-lannister.sh --reset \
  build/lannister-qemu/tmp/deploy/images/lannister-qemu/obmc-phosphor-image-lannister-qemu.static.mtd
```

Tai prompt:

```text
lannister-qemu login:
```

Nhap user:

```text
root
```

Nhap sai password nhieu lan.

Ket qua sau khi vuot threshold:

```text
Too many failed login attempts. Try again in 30 seconds.
```

Neu thu tiep trong thoi gian lock:

```text
Too many failed login attempts. Try again in 11 seconds.
```

So giay con lai giam dan theo thoi gian thuc.

Sau khi het 30 giay, neu tiep tuc nhap sai:

```text
Too many failed login attempts. Try again in 45 seconds.
```

Y nghia:

- Lan sai tiep theo sau khi het lock tang delay them 15 giay.
- Delay tiep theo se la 60 giay, 75 giay, ...

Dang nhap dung de reset:

```text
login: root
Password: 0penBmc
```

Sau khi login dung:

- State cua user `root` bi xoa.
- Lan sai sau bat dau lai tu 0.

## 14. Vi Sao Co Dong Maximum Number Of Tries Exceeded

Khi test serial login, co the thay:

```text
Maximum number of tries exceeded (5)
[  OK  ] Started Serial Getty on ttyS4.
```

Y nghia:

- Day la han muc cua chuong trinh `login`/`getty`, khong phai bug cua rate-limit.
- Sau mot so lan nhap sai trong cung mot phien login, process login thoat.
- systemd restart `serial-getty@ttyS4.service`, nen prompt login moi xuat hien.
- PAM state van nam trong `/run/lannister-auth-rate-limit`, nen lan login moi van bi preauth chan neu dang trong thoi gian khoa.

Vi vay log co the xen ke:

```text
Maximum number of tries exceeded (5)
Started Serial Getty on ttyS4
Too many failed login attempts. Try again in N seconds.
```

Day la behavior binh thuong.

## 15. Test SSH

Neu QEMU script map SSH ra host port `2223`, test tu host:

```bash
ssh -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -p 2223 root@127.0.0.1
```

Nhap sai password nhieu lan.

Y nghia:

- SSH cung di qua PAM.
- Counter dung chung theo user.
- Neu serial da lam user `root` bi lock, SSH root cung bi lock.

Neu dung port khac, xem tham so script QEMU hoac bien `SSH_PORT`.

## 16. Test bmcweb

bmcweb dung PAM cho local authentication, nen cung bi anh huong boi
`common-auth`.

Test sai password:

```bash
curl -k -u root:wrong \
  https://127.0.0.1:2443/redfish/v1/
```

Lap lai nhieu lan den khi vuot threshold.

Ket qua mong doi:

- HTTP request bi tu choi.
- Trong thoi gian lock, request dung password cung co the bi tu choi neu
  `preauth` dang chan user.
- Sau khi lock het han, dang nhap dung se reset counter.

Test dung password sau khi het lock:

```bash
curl -k -u root:0penBmc \
  https://127.0.0.1:2443/redfish/v1/
```

Luu y:

- Message `Too many failed login attempts...` co the khong hien ro tren HTTP response tuy cach bmcweb tra loi auth failure.
- De debug, xem journal cua bmcweb va PAM tren target.

## 17. Tuy Chinh Policy

Policy hien tai nam trong `common-auth`:

```text
threshold=5 initial_delay=30 increment=15
```

Vi du doi thanh khoa sau 3 lan sai, bat dau 60 giay, tang 30 giay:

```text
threshold=3 initial_delay=60 increment=30
```

Can sua ca 3 dong:

- `preauth`
- `authfail`
- `authsucc`

Nen giu 3 dong cung tham so de behavior nhat quan.

## 18. Reset State Thu Cong Khi Test

Neu da login vao target bang cach khac va muon reset state:

```bash
rm -f /run/lannister-auth-rate-limit/root.state
rm -f /run/lannister-auth-rate-limit/root.lock
```

Hoac reboot QEMU.

Y nghia:

- State nam trong `/run`, reboot se xoa.
- Xoa file state cho phep test lai tu dau.

## 19. Luu Y Bao Mat Va Production

Han che cua demo:

- State nam trong `/run`, mat sau reboot.
- Delay tang khong co gioi han tren.
- Chua co allowlist cho console recovery.
- Chua co logging chi tiet cho tung lan fail/success ngoai message PAM/syslog.

Neu lam production, nen can nhac:

- Dat maximum delay, vi du 15 phut.
- Ghi audit log ro hon: user, service, source IP neu co.
- Tach policy cho local serial, SSH, bmcweb neu yeu cau khac nhau.
- Co recovery path tranh lockout vinh vien.
- Can nhac dung `pam_faillock` neu policy tieu chuan dap ung du, thay vi module rieng.

## 20. Checklist Nhanh

```bash
cd /media/ddragon/longnd43/bmc_project/openbmc
source oe-init-build-env build/lannister-qemu
bitbake pam-lannister-rate-limit
bitbake libpam
bitbake obmc-phosphor-image

cd /media/ddragon/longnd43/bmc_project/openbmc
meta-wistron/meta-lannister/scripts/run-qemu-lannister.sh --reset \
  build/lannister-qemu/tmp/deploy/images/lannister-qemu/obmc-phosphor-image-lannister-qemu.static.mtd
```

Ket qua can thay sau khi nhap sai qua threshold:

```text
Too many failed login attempts. Try again in 30 seconds.
```

Ket qua sau lan sai tiep theo:

```text
Too many failed login attempts. Try again in 45 seconds.
```

Ket qua sau khi dang nhap dung:

```text
counter reset ve 0 cho user do
```
