# Kiến trúc bảo mật OpenBMC

## 1. Phạm vi

Chương này kết nối ba nhóm kiểm soát thường bị triển khai riêng lẻ:

1. Bảo vệ chuỗi khởi động bằng chữ ký số.
2. Bảo vệ giao diện quản trị của bootloader.
3. Giới hạn và kiểm soát xác thực khi Linux đã chạy.

Không một kiểm soát riêng lẻ nào tạo ra một hệ thống an toàn. Verified Boot
có thể bị vô hiệu hóa nếu attacker thay bootloader hoặc đổi environment; khóa
U-Boot console không bảo vệ được một image chưa xác minh; rate limiting không
thay thế quản lý credential và authorization.

## 2. Threat model tối thiểu

Trước khi chọn cấu hình, xác định attacker có thể:

- Ghi trực tiếp flash hoặc thay firmware update package hay không.
- Truy cập UART, JTAG, USB hoặc network management interface hay không.
- Thay đổi bootloader environment hay boot order hay không.
- Lấy image để phân tích offline hay không.
- Gửi nhiều yêu cầu xác thực song song từ nhiều dịch vụ hay không.
- Tác động vật lý tới eFuse/OTP/TPM/secure element hay không.

Threat model quyết định root of trust, nơi lưu public key, cách bảo vệ recovery
và policy khóa tài khoản. Không nên nâng một demo QEMU thành security claim cho
sản phẩm khi các giả định này chưa được kiểm chứng.

## 3. Chuỗi tin cậy

Chuỗi mục tiêu phổ biến trên một SoC BMC:

```text
Immutable ROM / hardware root of trust
        ↓ xác minh
First-stage loader / SPL
        ↓ xác minh
U-Boot proper
        ↓ xác minh
FIT configuration
   ├── kernel
   ├── ramdisk/rootfs metadata
   └── device tree
        ↓
Linux userspace và update policy
```

Mỗi mũi tên cần trả lời:

- Thành phần trước xác minh chính xác dữ liệu nào?
- Public key/hash tin cậy được neo ở đâu?
- Attacker có thể thay đổi key hoặc tắt verify không?
- Khi verify fail, hệ thống fail-closed hay rơi vào một shell không bảo vệ?
- Recovery image được xác minh bằng key/policy nào?

Nếu SPL không xác minh U-Boot, việc U-Boot xác minh kernel chỉ bảo vệ phần cuối
chuỗi. Kẻ tấn công có khả năng thay U-Boot có thể loại bỏ bước xác minh đó.

## 4. Hash, signature và key

Quá trình ký ở môi trường build/release:

```text
H = Hash(protected_content)
S = Sign(private_key, H)
```

Quá trình xác minh trên target:

```text
H' = Hash(received_content)
Verify(public_key, H', S) → valid / invalid
```

- **Hash** phát hiện nội dung thay đổi nhưng không chứng minh ai tạo ra nội dung.
- **Signature** liên kết hash với chủ thể giữ private key.
- **Public key** dùng để xác minh và không cần giữ bí mật.
- **Private key** tạo chữ ký và phải được bảo vệ ngoài target.

Attacker có thể sửa image và tính hash mới, nhưng không thể tạo signature hợp
lệ nếu không có private key được hệ thống tin cậy.

Chi tiết sâu hơn về chữ ký, chứng thư và UEFI nằm trong
[Secure Boot](../SecureBoot.md).

## 5. U-Boot Verified Boot với FIT

FIT (Flattened Image Tree) có thể mô tả nhiều image, hash và configuration.
Một configuration thường liên kết kernel, ramdisk và device tree phù hợp.

Luồng xác minh khái niệm:

```text
FIT image
├── /images/<kernel>/hash
├── /images/<ramdisk>/hash
├── /images/<fdt>/hash
└── /configurations/<conf>/signature
                         │
                         ▼
              public key trong trusted U-Boot DTB
```

Ký configuration giúp bảo vệ quan hệ giữa các component, ngăn việc tùy ý ghép
một kernel đã ký với device tree hoặc ramdisk không thuộc release đó. Policy
`required` của key phải phù hợp với loại chữ ký (`conf` hoặc `image`).

Các tên biến BitBake phụ thuộc BSP/release, nhưng một cấu hình thường cần:

- Bật FIT signing.
- Chỉ định thư mục và tên key.
- Chọn hash/signature algorithm.
- Nhúng public key vào control DTB của U-Boot.
- Đảm bảo U-Boot enforce signature thay vì chỉ in kết quả.

Không copy nguyên biến từ một BSP khác mà không đọc class/recipe thực tế bằng:

```bash
bitbake -e <u-boot-recipe> | rg 'SIGN|KEY|FIT'
```

## 6. Software crypto và hardware acceleration

Software và hardware crypto có thể thực hiện cùng một phép xác minh. Khác biệt
chính là backend tính toán:

| Backend | Ưu điểm | Rủi ro/giới hạn |
|---|---|---|
| Software | Dễ mô phỏng và debug, ít phụ thuộc peripheral. | Chậm hơn, tăng code size/boot time. |
| Hardware | Nhanh, giảm CPU, phù hợp board thật. | Phụ thuộc clock/reset/DMA/driver và mức mô phỏng. |

Hardware acceleration không tự tạo root of trust. Bảo mật phụ thuộc việc key
được neo và boot code không thể bị thay thế/bypass. QEMU có thể cần software
RSA/SHA nếu crypto engine của SoC chưa được mô phỏng đầy đủ; đó là giới hạn lab,
không phải cấu hình mặc định cho hardware.

## 7. Quản lý khóa

### Development và production

Tách ít nhất hai miền khóa:

- Development/demo key: dùng cho CI, QEMU hoặc board lab.
- Production release key: dùng cho artifact phát hành chính thức.

Không commit private key production vào layer. Một quy trình production nên có:

- HSM hoặc signing service có kiểm soát truy cập.
- Audit log của mỗi yêu cầu ký.
- Phân quyền build artifact và quyền ký.
- Key ID/version trong release metadata.
- Kế hoạch rotation, revocation và recovery.
- Backup được mã hóa và kiểm soát theo nguyên tắc nhiều người phê duyệt.

Public key có thể được phân phối cùng bootloader hoặc provision vào OTP/eFuse,
nhưng vị trí đó phải nằm trong phần đã được mắt xích trước bảo vệ.

### Thuật toán và vòng đời sản phẩm

Chọn thuật toán/key size theo năng lực ROM/bootloader, yêu cầu sản phẩm và vòng
đời hỗ trợ. Khả năng cập nhật/revoke key thường quan trọng hơn việc hardcode một
key duy nhất không thể thay đổi.

## 8. Bảo vệ U-Boot console và environment

Verified Boot cần policy chống bypass. Các đường vào command line phải được
liệt kê đầy đủ:

- Dừng autoboot trong countdown.
- `bootcmd` hoặc verify fail rồi rơi về CLI.
- Recovery/factory command.
- Alternate console hoặc debug build.
- Script/environment làm thay đổi `verify`, boot address hoặc key selection.

Các lựa chọn theo mức bảo vệ:

| Mức | Thiết kế |
|---|---|
| Development | Giữ console, ghi rõ đây là debug image. |
| Service | Console cần xác thực và có audit/recovery policy. |
| Production hạn chế | Loại bỏ/giới hạn CLI và command nguy hiểm. |
| High assurance | Root of trust enforce boot; debug interface bị khóa bằng lifecycle state. |

Mật khẩu U-Boot chỉ là một lớp phòng vệ. Hash tĩnh trong binary có thể bị brute
force offline; prompt có thể echo; environment có thể override policy. Ưu tiên:

- Không lưu plaintext credential.
- Không cho environment thay key/hash/policy nhạy cảm.
- Dùng input không echo và giới hạn số lần thử nếu console được giữ.
- Loại bỏ command ghi memory/flash/environment nếu không cần.
- Bảo vệ cả đường boot-fail; không để verify fail dẫn tới shell mở.
- Có đường recovery được xác thực, không dựa vào bypass verification.

## 9. Xác thực trong Linux và PAM

OpenBMC có thể dùng PAM cho serial login, SSH và web/API. Khi nhiều dịch vụ dùng
chung PAM stack, một policy trong `common-auth` có phạm vi lớn và phải được kiểm
thử trên mọi entry point.

Rate limiting/account lockout thường có ba pha:

```text
preauth  → kiểm tra user còn bị khóa không
auth     → xác minh credential qua local/LDAP/provider khác
authfail → tăng counter và đặt lockUntil
authsucc → reset state
```

State tối thiểu theo principal:

```text
failures
lockUntil
```

Một policy có thể dùng delay tuyến tính:

```text
delay = initialDelay + (failures - threshold - 1) × increment
```

Nhưng production cần thêm:

- Maximum delay và recovery để tránh lockout vĩnh viễn.
- Atomic update/file locking khi có request đồng thời.
- Chống symlink/path traversal, permission chặt cho state directory.
- Lựa chọn state volatile hay persistent có chủ đích.
- Audit log phù hợp nhưng không ghi password.
- Xem xét user enumeration và denial-of-service qua việc cố tình khóa account.
- Phân biệt policy serial, SSH và web nếu threat model khác nhau.

Ưu tiên module chuẩn như `pam_faillock` khi nó đáp ứng yêu cầu; module tự viết
làm tăng chi phí review và bảo trì.

## 10. Defense in depth

```text
Hardware lifecycle / debug policy
        ↓
Immutable root of trust
        ↓
Verified boot chain
        ↓
Bootloader console/environment policy
        ↓
Signed update và rollback protection
        ↓
Linux authentication, authorization, rate limit
        ↓
Audit, monitoring và recovery
```

Thiếu một tầng không nhất thiết làm mọi tầng khác vô dụng, nhưng phải được ghi
thành giới hạn rõ ràng. Ví dụ U-Boot xác minh FIT trên QEMU là test tốt cho logic
signature, nhưng không chứng minh ROM → SPL → U-Boot trên SoC thật.

## 11. Checklist thiết kế bảo mật

- [ ] Có threat model và security boundary.
- [ ] Xác định đầy đủ từng mắt xích của boot chain.
- [ ] Public key nằm trong thành phần được bảo vệ.
- [ ] Private key production không nằm trong repository/image.
- [ ] Verify fail theo hướng đóng và không mở shell ngoài ý muốn.
- [ ] U-Boot environment/console không thể tắt policy dễ dàng.
- [ ] Recovery image và update package cũng được xác minh.
- [ ] Có rollback/revocation/rotation plan.
- [ ] PAM policy được test trên serial, SSH và web/API.
- [ ] Có negative test và kiểm thử trên phần cứng thật.

