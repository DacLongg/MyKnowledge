# Secure Boot

> Tài liệu này trình bày nguyên lý Secure Boot theo hướng tổng quát, đặc biệt là
> mô hình UEFI. Với OpenBMC/U-Boot FIT, xem thêm
> [Kiến trúc bảo mật OpenBMC](openBmc/03_OPENBMC_SECURITY_ARCHITECTURE.vi.md)
> và [demo Verified Boot trên QEMU](openBmc/SECURE_BOOT_QEMU_DEMO.vi.md).

## 1. Tổng quan

**Secure Boot** là một cơ chế bảo mật thuộc chuẩn UEFI, giúp bảo đảm máy tính chỉ khởi động bằng phần mềm đã được nhà sản xuất hoặc quản trị viên tin cậy.

Trong quá trình bật máy, firmware kiểm tra chữ ký số của các thành phần khởi động, chẳng hạn như bootloader, trình quản lý khởi động và một số driver UEFI. Thành phần không có chữ ký hợp lệ, bị sửa đổi hoặc đã bị thu hồi sẽ không được phép chạy.

Secure Boot giúp giảm nguy cơ từ:

- Bootkit và rootkit chạy trước hệ điều hành.
- Bootloader hoặc driver UEFI đã bị chỉnh sửa trái phép.
- Mã độc can thiệp vào chuỗi khởi động để né tránh phần mềm bảo vệ trong hệ điều hành.

Secure Boot **không mã hóa ổ đĩa**, không thay thế TPM, phần mềm chống mã độc hay việc cập nhật hệ thống. Nó chỉ bảo vệ tính toàn vẹn và nguồn gốc của phần mềm trong chuỗi khởi động.

## 2. Điều kiện sử dụng

Một hệ thống thường cần các điều kiện sau:

- Firmware hoạt động ở chế độ **UEFI**, không phải Legacy BIOS hoặc CSM.
- Ổ đĩa hệ thống sử dụng bảng phân vùng **GPT**.
- Bootloader và các thành phần khởi động có chữ ký được firmware tin cậy.
- Hệ điều hành hỗ trợ Secure Boot.

Windows 11 yêu cầu UEFI và khả năng Secure Boot; trong nhiều môi trường, TPM 2.0 cũng được dùng cùng Secure Boot. Phần lớn bản phân phối Linux phổ biến hỗ trợ Secure Boot thông qua một bootloader trung gian có chữ ký, thường là `shim`.

## 3. Cách Secure Boot hoạt động

### 3.1. Gốc tin cậy và chuỗi khởi động

Secure Boot xây dựng một **chuỗi tin cậy** (*chain of trust*). Firmware UEFI là thành phần đầu tiên và đóng vai trò gốc tin cậy. Firmware chứa chính sách cùng các khóa/chứng thư đã được tin cậy, sau đó dùng chúng để xác minh thành phần kế tiếp trước khi cho phép thành phần đó chạy.

Chuỗi kiểm tra điển hình như sau:

```text
Nguồn điện
   ↓
Firmware UEFI
   ↓  xác minh chữ ký trước khi thực thi
UEFI bootloader / shim
   ↓  xác minh chữ ký trước khi thực thi
Bootloader của hệ điều hành
   ↓  xác minh chữ ký trước khi thực thi
Kernel và thành phần khởi động
   ↓
Hệ điều hành
```

Ở mỗi bước, thành phần đang chạy thực hiện bốn việc chính:

1. Đọc thành phần sẽ được nạp tiếp theo.
2. Kiểm tra thành phần hoặc khóa ký của nó có nằm trong danh sách thu hồi hay không.
3. Xác minh chữ ký số bằng khóa công khai đáng tin cậy.
4. Chỉ chuyển quyền thực thi nếu kết quả phù hợp với chính sách.

Vì vậy, một bootloader bị thay đổi dù chỉ một bit thường tạo ra hash khác, làm chữ ký không còn hợp lệ. Việc thay bootloader bằng một file mới cũng không thành công nếu file đó không được ký bởi khóa mà hệ thống tin cậy.

### 3.2. Private key và public key

Secure Boot sử dụng mật mã khóa bất đối xứng. Mỗi chủ thể ký có một cặp khóa:

- **Private key** — khóa bí mật, chỉ chủ sở hữu giữ và dùng để tạo chữ ký.
- **Public key** — khóa có thể phân phối cho firmware hoặc bên xác minh để kiểm tra chữ ký.

Hai khóa có quan hệ toán học, nhưng trong điều kiện an toàn thực tế không thể suy ra private key từ public key. Biết public key giúp xác minh chữ ký, nhưng không cho phép tạo chữ ký hợp lệ thay cho chủ sở hữu.

Private key không nên được đưa vào firmware hoặc phát hành cùng phần mềm. Nhà phát triển thường bảo vệ nó bằng HSM, thiết bị ký chuyên dụng hoặc hệ thống quản lý khóa. Firmware chỉ cần public key hoặc chứng thư chứa public key.

> Cách nói “ký bằng private key và giải mã bằng public key” chỉ là mô hình đơn giản hóa, đặc biệt hay gặp khi giải thích RSA. Về mặt chính xác, thuật toán chữ ký có hai phép toán riêng là `Sign` và `Verify`; chữ ký số không được dùng để mã hóa nội dung bootloader.

### 3.3. Hash là gì?

Hàm băm mật mã, ví dụ SHA-256, nhận dữ liệu có độ dài bất kỳ và tạo ra một giá trị có độ dài cố định:

```text
H = Hash(M)
```

Trong đó:

- `M` là nội dung cần bảo vệ, chẳng hạn một UEFI bootloader.
- `H` là giá trị hash, còn gọi là digest.

Một hàm băm mật mã phù hợp cần có các đặc tính quan trọng:

- Cùng một dữ liệu luôn tạo ra cùng một hash.
- Thay đổi rất nhỏ trong dữ liệu tạo ra hash khác đáng kể.
- Khó tìm lại dữ liệu gốc chỉ từ hash.
- Khó tìm hai nội dung khác nhau có cùng hash.

Hash **không phải mã hóa**: nó không dùng khóa và không có thao tác “giải mã hash” để lấy lại file gốc.

### 3.4. Quá trình tạo chữ ký

Khi phát hành một bootloader, nhà phát triển không nhất thiết ký trực tiếp toàn bộ dữ liệu. Công cụ ký trước tiên tính hash của phần nội dung cần bảo vệ, sau đó dùng private key tạo chữ ký trên hash đó:

```text
                         Private key
                              │
                              ▼
Bootloader M ──Hash──> H ─── Sign ───> Signature S

File được phát hành = Bootloader M + Signature S + thông tin chứng thư
```

Biểu diễn trừu tượng:

```text
H = Hash(M)
S = Sign(private_key, H)
```

Trong triển khai thực tế, chữ ký còn ràng buộc với thuật toán hash, thuật toán chữ ký và cấu trúc định dạng. Với file UEFI dạng PE/COFF, chữ ký thường tuân theo quy tắc Authenticode; công cụ không đơn giản băm từng byte của toàn bộ file mà phải băm các vùng được định dạng quy định bảo vệ, đồng thời loại trừ hoặc xử lý đặc biệt trường chứa chữ ký.

Không thể đưa chính chữ ký vào dữ liệu rồi băm toàn bộ một cách trực tiếp, vì việc thêm chữ ký sẽ thay đổi file và làm thay đổi hash. Định dạng file giải quyết vấn đề này bằng cách xác định chính xác vùng nào tham gia phép băm.

### 3.5. Quá trình xác minh chữ ký

Khi chuẩn bị chạy bootloader, firmware thực hiện độc lập:

```text
Bootloader M ──Hash──> H'

Signature S + Public key + H' ──Verify──> hợp lệ / không hợp lệ
```

Biểu diễn trừu tượng:

```text
H' = Hash(M_received)
result = Verify(public_key, H', S)
```

Kết quả chỉ hợp lệ khi đồng thời thỏa mãn:

- Nội dung nhận được tạo ra đúng hash đã được ký.
- Chữ ký được tạo bởi private key tương ứng với public key dùng để xác minh.
- Thuật toán và cấu trúc chữ ký hợp lệ.
- Khóa, chứng thư hoặc hash không bị chính sách thu hồi.
- Chuỗi chứng thư dẫn tới một gốc mà firmware tin cậy, nếu chữ ký dùng chứng thư.

Nếu kẻ tấn công sửa `M` thành `M2`, firmware nhận được:

```text
Hash(M2) ≠ Hash(M)
```

Chữ ký cũ không xác minh được với hash mới. Kẻ tấn công có thể tự tính `Hash(M2)`, nhưng không thể tạo chữ ký hợp lệ cho hash đó nếu không có private key đáng tin cậy.

### 3.6. Mối quan hệ giữa hash và signature

| Thành phần | Chức năng |
|---|---|
| Dữ liệu gốc | Thành phần cần được bảo vệ và thực thi. |
| Hash | Dấu vân tay cố định đại diện cho nội dung được bảo vệ. |
| Signature | Bằng chứng mật mã cho thấy một chủ thể giữ private key đã ký hash. |
| Public key | Dùng để kiểm tra signature có khớp với hash hay không. |

Hash và signature giải quyết hai bài toán khác nhau nhưng bổ trợ nhau:

- Hash phát hiện nội dung đã thay đổi, nhưng tự nó không chứng minh ai tạo ra nội dung. Kẻ tấn công sửa file cũng có thể tính lại hash.
- Signature gắn hash với chủ sở hữu private key, qua đó cung cấp tính xác thực và tính toàn vẹn.
- Chữ ký số không bảo mật nội dung. Bootloader vẫn có thể được đọc; mục tiêu là phát hiện sửa đổi và xác minh nguồn ký.

Ví dụ khái niệm:

```text
Nhà phát hành:
  H  = SHA-256(bootloader)
  S  = Sign(private_key_nha_phat_hanh, H)

Firmware:
  H' = SHA-256(bootloader_nhan_duoc)
  Verify(public_key_nha_phat_hanh, H', S)

  Hợp lệ   → tiếp tục kiểm tra chính sách rồi cho phép chạy
  Không hợp lệ → từ chối hoặc chuyển sang luồng xử lý lỗi
```

### 3.7. Chứng thư và chuỗi chứng thư

Public key thường được đóng gói trong chứng thư số X.509. Một chứng thư liên kết public key với chủ thể và được một tổ chức cấp chứng thư ký. Firmware có thể không cần lưu public key của từng bootloader; nó chỉ cần tin cậy một chứng thư gốc hoặc chứng thư của nhà phát hành.

Ví dụ chuỗi tin cậy:

```text
Chứng thư gốc trong db
        ↓ ký/xác nhận
Chứng thư nhà phát hành
        ↓ ký
Bootloader
```

Firmware xác minh lần lượt chữ ký của bootloader và chuỗi chứng thư. Nếu chuỗi kết thúc ở chứng thư có trong `db`, đồng thời không bị `dbx` chặn, bootloader có thể được xem là đáng tin cậy.

Việc chữ ký hợp lệ chỉ chứng minh phần mềm được ký bởi một khóa cụ thể và không bị sửa sau khi ký. Nó không tự động chứng minh phần mềm không có lỗi hoặc mã độc. Chính sách tin cậy, bảo vệ private key, kiểm soát nhà phát hành và cơ chế thu hồi vẫn rất quan trọng.

### 3.8. Các cơ sở dữ liệu khóa chính

| Thành phần | Vai trò |
|---|---|
| `PK` — Platform Key | Khóa gốc xác định chủ sở hữu nền tảng và cho phép thay đổi KEK. |
| `KEK` — Key Exchange Key | Cho phép cập nhật cơ sở dữ liệu chữ ký được chấp nhận hoặc bị thu hồi. |
| `db` — Signature Database | Chứa chứng thư, khóa hoặc mã băm của phần mềm được phép chạy. |
| `dbx` — Forbidden Signature Database | Chứa chứng thư, khóa hoặc mã băm đã bị thu hồi và không được phép chạy. |

Các cơ sở dữ liệu này có hai vai trò khác nhau:

- `PK` và `KEK` chủ yếu kiểm soát **ai được phép thay đổi chính sách khóa**.
- `db` và `dbx` chủ yếu kiểm soát **mã nào được phép hoặc không được phép thực thi**.

Mối quan hệ quản trị điển hình:

```text
PK
 └── cho phép quản lý KEK
       └── cho phép cập nhật db và dbx
              ├── db:  danh sách tin cậy
              └── dbx: danh sách thu hồi/cấm
```

Một bản cập nhật `db` hoặc `dbx` phải được xác thực bằng khóa quản trị phù hợp; nếu không, kẻ tấn công có thể tự thêm khóa của mình vào danh sách tin cậy hoặc xóa mục đã bị thu hồi.

`db` và `dbx` có thể chứa chứng thư, public key hoặc hash cụ thể. Cho phép theo chứng thư có thể áp dụng cho nhiều file được ký bằng khóa tương ứng; cho phép theo hash thường chỉ áp dụng cho đúng một phiên bản file. Tương tự, thu hồi một chứng thư trong `dbx` có phạm vi rộng hơn thu hồi hash của một file cụ thể.

Khi đánh giá một file, firmware về nguyên tắc ưu tiên chính sách cấm: một file hoặc khóa đã bị nhận diện trong `dbx` không nên được chạy dù nó từng được tin cậy qua `db`.

Khi `PK` được cài đặt, hệ thống thường ở **User Mode** và thực thi chính sách Secure Boot. Khi không có `PK`, firmware có thể ở **Setup Mode**, cho phép đăng ký khóa mới. Chi tiết hành vi có thể khác nhau theo firmware và cấu hình của nhà sản xuất.

### 3.9. Ví dụ đầy đủ từ lúc phát hành đến lúc khởi động

Giả sử nhà phát hành tạo `bootx64.efi`:

1. Hệ thống build tạo file bootloader.
2. Công cụ ký tính hash trên các vùng được Authenticode quy định.
3. Dịch vụ ký dùng private key của nhà phát hành tạo signature.
4. Signature và chứng thư được gắn vào file PE/COFF.
5. File đã ký được cài vào EFI System Partition.
6. Khi bật máy, UEFI đọc file và kiểm tra `dbx`.
7. UEFI tính lại hash của nội dung được bảo vệ.
8. UEFI lấy public key từ chứng thư, xác minh signature và chuỗi tin cậy tới `db`.
9. Nếu tất cả kiểm tra thành công, UEFI chuyển quyền thực thi cho bootloader.
10. Bootloader tiếp tục áp dụng chính sách tương tự cho thành phần kế tiếp, chẳng hạn kernel.

Secure Boot vì vậy không dựa vào một phép kiểm tra duy nhất. Nó là chuỗi các quyết định xác minh liên tiếp; chỉ cần một mắt xích không đáng tin cậy thì chuỗi khởi động an toàn có thể bị dừng.

## 4. Secure Boot và các công nghệ liên quan

| Công nghệ | Mục đích |
|---|---|
| Secure Boot | Chỉ cho phép thành phần khởi động đáng tin cậy chạy. |
| TPM | Lưu trữ khóa, đo trạng thái khởi động và hỗ trợ xác thực phần cứng. |
| Measured Boot | Ghi các phép đo của chuỗi khởi động vào TPM để có thể kiểm chứng. |
| BitLocker/LUKS | Mã hóa dữ liệu trên ổ đĩa. |
| Antivirus/EDR | Phát hiện và ngăn chặn mã độc trong hệ điều hành. |

Các cơ chế này bổ trợ nhau. Ví dụ, BitLocker có thể dùng TPM để chỉ giải phóng khóa khi trạng thái khởi động phù hợp với chính sách mong đợi.

## 5. Kiểm tra trạng thái trên Windows

### Dùng System Information

1. Nhấn `Win + R`.
2. Nhập `msinfo32` và nhấn Enter.
3. Kiểm tra:
   - **BIOS Mode** phải là `UEFI`.
   - **Secure Boot State** phải là `On`.

### Dùng PowerShell

Mở PowerShell với quyền quản trị viên và chạy:

```powershell
Confirm-SecureBootUEFI
```

Kết quả:

- `True`: Secure Boot đang bật.
- `False`: máy hỗ trợ nhưng Secure Boot đang tắt.
- Lỗi “Cmdlet not supported on this platform”: máy có thể đang chạy Legacy BIOS hoặc firmware không hỗ trợ.

Có thể kiểm tra kiểu phân vùng bằng:

```powershell
Get-Disk | Select-Object Number, FriendlyName, PartitionStyle
```

## 6. Kiểm tra trạng thái trên Linux

Với hệ thống có `mokutil`:

```bash
mokutil --sb-state
```

Kết quả thường là `SecureBoot enabled` hoặc `SecureBoot disabled`.

Cũng có thể kiểm tra biến EFI:

```bash
bootctl status
```

Nếu thư mục `/sys/firmware/efi` không tồn tại, hệ điều hành có thể đã được khởi động ở chế độ Legacy BIOS thay vì UEFI.

## 7. Cách bật Secure Boot

> Giao diện và tên tùy chọn khác nhau tùy nhà sản xuất. Trước khi thay đổi firmware, hãy sao lưu dữ liệu quan trọng và bảo đảm có khóa khôi phục mã hóa ổ đĩa.

Quy trình tổng quát:

1. Kiểm tra hệ điều hành đang hỗ trợ UEFI và ổ hệ thống dùng GPT.
2. Sao lưu khóa khôi phục BitLocker hoặc giải pháp mã hóa tương đương.
3. Khởi động vào UEFI/BIOS Setup.
4. Tắt `Legacy Boot` hoặc `CSM` nếu đang bật.
5. Chọn chế độ khởi động `UEFI`.
6. Tìm mục `Secure Boot` trong các phần như **Boot**, **Security** hoặc **Authentication**.
7. Cài khóa mặc định của nhà sản xuất nếu firmware yêu cầu, thường có tên `Install default keys` hoặc `Restore factory keys`.
8. Bật Secure Boot, lưu cấu hình và khởi động lại.
9. Kiểm tra lại trạng thái trong hệ điều hành.

Không nên chuyển từ Legacy/MBR sang UEFI/GPT một cách tùy tiện trên máy đang vận hành; cấu hình sai có thể khiến hệ điều hành không khởi động được.

## 8. Secure Boot trên Linux và driver tự biên dịch

Kernel, module kernel và driver của bên thứ ba có thể cần chữ ký hợp lệ. Đây là tình huống thường gặp với driver GPU, VirtualBox hoặc module DKMS.

Nhiều bản phân phối dùng **Machine Owner Key (MOK)** để người quản trị đăng ký khóa riêng. Quy trình tổng quát là:

1. Tạo hoặc sử dụng một khóa ký module.
2. Ký module kernel bằng khóa riêng.
3. Đăng ký chứng thư công khai bằng `mokutil`.
4. Xác nhận đăng ký trong giao diện MOK Manager ở lần khởi động tiếp theo.
5. Khởi động lại và kiểm tra module.

Không nên tắt Secure Boot chỉ để xử lý nhanh lỗi driver nếu có thể ký module hoặc sử dụng gói đã được nhà phát hành ký.

## 9. Lỗi thường gặp

### Không thấy tùy chọn Secure Boot

Nguyên nhân có thể gồm:

- Firmware đang bật Legacy Boot hoặc CSM.
- Máy không hỗ trợ UEFI Secure Boot.
- Cần đặt mật khẩu quản trị firmware trước khi thay đổi tùy chọn.
- Firmware chưa được cập nhật hoặc nhà sản xuất đặt tùy chọn ở một menu khác.

### Không khởi động được sau khi bật

Khả năng thường gặp:

- Hệ điều hành được cài ở chế độ Legacy BIOS.
- Ổ hệ thống dùng MBR thay vì GPT.
- Bootloader không có chữ ký đáng tin cậy.
- Driver hoặc module khởi động không tương thích.

Nên hoàn tác thay đổi trong firmware, khởi động lại hệ thống, sau đó kiểm tra chế độ UEFI, kiểu phân vùng và chữ ký của bootloader trước khi thử lại.

### BitLocker yêu cầu khóa khôi phục

Thay đổi Secure Boot, TPM hoặc thứ tự khởi động có thể làm thay đổi trạng thái được TPM đo lường. Hãy chuẩn bị khóa khôi phục trước khi chỉnh sửa firmware. Trong môi trường được quản lý, cần làm theo quy trình của tổ chức thay vì tự ý đặt lại TPM.

### Linux không nạp được module kernel

Kiểm tra log:

```bash
dmesg | grep -iE 'secure|lockdown|verification|signature'
```

Sau đó cài driver có chữ ký phù hợp hoặc ký module bằng MOK. Việc tắt Secure Boot chỉ nên là biện pháp chẩn đoán tạm thời.

## 10. Khuyến nghị triển khai

- Dùng UEFI nguyên bản và tắt CSM trên hệ thống mới.
- Bật Secure Boot cùng TPM và mã hóa toàn bộ ổ đĩa.
- Cập nhật firmware, hệ điều hành, bootloader và danh sách thu hồi `dbx` định kỳ.
- Chỉ dùng bootloader, driver UEFI và module kernel từ nguồn tin cậy.
- Bảo vệ quyền truy cập UEFI bằng mật khẩu quản trị khi phù hợp.
- Hạn chế khả năng khởi động từ USB hoặc thiết bị ngoài trên máy nhạy cảm.
- Sao lưu khóa khôi phục và tài liệu hóa cấu hình trước khi thay đổi khóa Secure Boot.
- Trong doanh nghiệp, thử nghiệm bản cập nhật firmware và `dbx` trên một nhóm nhỏ trước khi triển khai diện rộng.
- Không xóa `PK`, `KEK`, `db` hoặc `dbx` nếu chưa có kế hoạch khôi phục rõ ràng.

## 11. Checklist nhanh

- [ ] Firmware đang dùng UEFI.
- [ ] Ổ hệ thống dùng GPT.
- [ ] Secure Boot hiển thị `On` hoặc `enabled`.
- [ ] TPM hoạt động bình thường nếu chính sách yêu cầu.
- [ ] Có bản sao khóa khôi phục ổ đĩa.
- [ ] Bootloader và driver cần thiết có chữ ký hợp lệ.
- [ ] Firmware và danh sách thu hồi được cập nhật.
- [ ] Đã kiểm tra khả năng khởi động lại sau khi thay đổi cấu hình.

## 12. Kết luận

Secure Boot tạo một gốc tin cậy ở cấp firmware và bảo vệ giai đoạn đầu của quá trình khởi động. Giá trị lớn nhất của nó xuất hiện khi được triển khai cùng TPM, mã hóa ổ đĩa, cập nhật firmware và kiểm soát quyền quản trị. Trước khi bật hoặc thay đổi khóa, cần kiểm tra tính tương thích và chuẩn bị phương án khôi phục để tránh làm gián đoạn hệ thống.
