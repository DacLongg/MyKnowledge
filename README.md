# Tổng hợp kiến thức

Kho tài liệu gồm các lộ trình độc lập về embedded automotive, Linux và
Yocto/OpenBMC. Mỗi lộ trình có trang bắt đầu và thứ tự đọc riêng.

## Bắt đầu từ đâu?

- [Embedded Automotive cho người mới](Automative/INDEX.md): kiến trúc toàn xe,
  nền tảng ECU, AUTOSAR, diagnostics/update, safety/security và bài tập thiết kế.
- [Embedded Linux](linux/README.md): bootloader, kernel, device tree và rootfs.
- [Secure Boot](Bios/SecureBoot.md): nguyên lý hash, chữ ký số, private/public key,
  chuỗi chứng thư và UEFI Secure Boot.
- [Bộ tài liệu Yocto/OpenBMC](openBmc/README.md): kiến trúc build, quy trình
  phát triển, bảo mật và kiểm thử OpenBMC.

Nếu mục tiêu là triển khai OpenBMC, nên bắt đầu tại mục lục OpenBMC. Tài liệu
Secure Boot được dùng như phần kiến thức mật mã/boot nền tảng và được liên kết
từ chương kiến trúc bảo mật.

## Nguyên tắc tổ chức

- Tài liệu chính dùng khái niệm và placeholder tổng quát.
- Lệnh, path và cấu hình theo sản phẩm được giữ dưới dạng case study.
- Demo QEMU luôn ghi rõ phần nào chưa đại diện cho phần cứng production.
- Các chương liên kết theo luồng: nền tảng → phát triển → bảo mật → kiểm thử.
