# 10. Diagnostics, bootloader và OTA

> Bài này nối ba cơ chế thường bị học rời rạc: diagnostics quan sát/ra lệnh, bootloader thay image, và OTA điều phối update từ backend đến toàn xe.

[← Tổng quan Phần 4](README.md) · [Phần 3](../part-3-autosar/README.md) · [Bài 11 →](11-safety-cybersecurity.md)

## Bạn sẽ hiểu gì?

- Tester, UDS, transport, gateway, target ECU và DTC khác vai trò thế nào.
- Boot ROM, primary/secondary bootloader, application bank và recovery image tạo thành boot/update chain ra sao.
- A/B update xử lý trial, commit và rollback thế nào.
- OTA cấp xe khác flashing một ECU ở dependency, power, state và orchestration.

**Ba câu hỏi tách biệt:** diagnostics hỏi “ECU đang thế nào/cho phép thao tác gì?”, bootloader hỏi “image nào được phép chạy?”, OTA hỏi “package nào được đưa đến ECU nào, theo thứ tự và điều kiện nào?”.

## 1. Diagnostic architecture

```mermaid
flowchart LR
    TESTER[Off-board Tester] -->|CAN + ISO-TP + UDS| CGW[Gateway]
    TESTER -->|Ethernet + DoIP + UDS| CGW
    CGW --> ECU1[Target ECU]
    CGW --> ECU2[Target ECU]
    CLOUD[Cloud Diagnostic] --> TBOX[T-Box]
    TBOX --> CGW
```

**Cách đọc sơ đồ:** tester tại xưởng có thể dùng UDS qua CAN/ISO-TP hoặc Ethernet/DoIP tới gateway. Gateway xác định request dành cho chính nó hay route tới target ECU. Remote diagnostics đi qua cloud/T-Box trước khi tới gateway nên có thêm trust boundary. Các mũi tên chỉ transport path; authorization/session vẫn phải kiểm tra ở gateway và/hoặc target theo trách nhiệm đã định nghĩa.

**Phân biệt:** UDS định nghĩa diagnostic service; ISO-TP/DoIP mang message; CAN/Ethernet truyền frame/packet. Ba tầng không phải ba lựa chọn loại trừ nhau.

Gateway cần phân biệt local service, routed service, functional addressing và physical addressing.

## 2. UDS service nhóm chức năng

- Session control.
- ECU reset.
- Security access/authentication.
- Read/write data identifier.
- Read/clear DTC.
- Routine control.
- Request download/transfer data/request transfer exit.
- Communication control.

Mỗi service cần access condition theo session, security level, vehicle state và role.

Ví dụ `ReadDTCInformation` có thể được phép trong default session, trong khi `RequestDownload` chỉ được phép khi xe đỗ, nguồn ổn định, tester đã authenticate/authorize và ECU vào programming session. “Biết service ID” không đồng nghĩa có quyền chạy service.

## 3. Bootloader architecture

```mermaid
flowchart TB
    ROM[Boot ROM] --> PBL[Primary Bootloader]
    PBL --> SBL[Secondary/Application Bootloader]
    SBL --> APP_A[Application Bank A]
    SBL --> APP_B[Application Bank B]
    SBL --> REC[Recovery Image]
    DIAG[UDS/DoIP/CAN Transport] --> SBL
```

**Cách đọc sơ đồ:** Boot ROM là root stage cố định hoặc được bảo vệ mạnh. Nó chạy Primary Bootloader; Primary có thể xác thực/nạp Secondary Bootloader. Secondary nhận programming request và quản lý application bank A/B hoặc recovery. Các mũi tên `SBL → APP_A/B` là lựa chọn boot, không phải SBL chạy đồng thời cả hai image.

Tên và số stage khác nhau theo chip/sản phẩm. Điều bất biến cần review là root of trust, quyền update từng stage, recovery path và key/version policy.

### Trách nhiệm

- Xác thực image và metadata.
- Erase/program/verify flash.
- Quản lý version và anti-rollback.
- Chọn image, trial boot và rollback.
- Giữ recovery path khi update lỗi.
- Bảo vệ key và programming authorization.

## 4. A/B update

```mermaid
sequenceDiagram
    participant U as Update Manager
    participant A as Active Slot A
    participant B as Inactive Slot B
    participant BL as Bootloader
    U->>B: Write new image
    U->>B: Verify hash/signature
    U->>BL: Mark B as trial
    BL->>B: Boot trial image
    B->>BL: Report healthy
    BL->>BL: Commit B
```

**Cách đọc sơ đồ:** update manager chỉ ghi vào slot B đang inactive nên slot A vẫn có thể phục hồi. Sau verify, bootloader đánh dấu B là `trial` và boot thử. Chỉ khi runtime báo healthy trong cửa sổ quy định, B mới thành `committed`. Nếu reset/crash/timeout trước commit, bootloader dùng policy để quay lại A hoặc recovery.

`Healthy` phải là tiêu chí cụ thể: critical task/service hoạt động, configuration tương thích, watchdog/monitor ổn định và có thể giao tiếp cần thiết — không chỉ “process đã start”.

Nếu image mới không báo healthy trong thời gian cho phép, bootloader quay lại slot cũ.

## 5. OTA cấp xe

```mermaid
flowchart TB
    CLOUD[OEM Backend] --> TBOX[T-Box / Download Client]
    TBOX --> ORCH[Vehicle Update Orchestrator]
    ORCH --> GW[Gateway]
    GW --> ECU1[Powertrain ECU]
    GW --> ECU2[Body ECU]
    ORCH --> HPC[HPC Packages]
```

**Cách đọc sơ đồ:** backend phân phối package qua T-Box. Vehicle Update Orchestrator quản lý campaign bên trong xe, còn gateway đưa image/request đến các MCU ECU; HPC có thể nhận package theo cơ chế riêng. Orchestrator không thay bootloader của target: mỗi ECU vẫn phải tự xác thực và cài đặt an toàn theo trust model.

Update orchestrator phải kiểm tra:

- Vehicle condition: parked, SOC, ignition, temperature.
- Dependency và compatibility giữa ECU/package.
- Update order.
- Network và power stability.
- Rollback strategy toàn xe.
- Post-update health check.

## 6. Secure update chain

```mermaid
flowchart LR
    SIGN[OEM Signing Service] --> PKG[Signed Update Package]
    PKG --> DL[Secure Download]
    DL --> VERIFY[Signature + Metadata Verification]
    VERIFY --> INSTALL[Install to Inactive Slot]
    INSTALL --> BOOT[Secure Boot]
    BOOT --> ATTEST[Health / Version Report]
```

**Cách đọc sơ đồ:** signing service tạo chữ ký trên package/metadata. Download phải bảo vệ transport nhưng target vẫn tự verify vì transport security và artifact authenticity là hai lớp khác nhau. Image được cài vào inactive slot, secure boot xác thực trước khi chạy, rồi health/version report đóng vòng. Mỗi mũi tên là một trust transition cần key, policy và audit evidence.

## 7. DTC và event handling

DTC architecture cần tách:

- Event detection trong monitor.
- Debouncing.
- Event status và aging/healing.
- Freeze frame/extended data.
- MIL hoặc warning request.
- Upload telemetry theo privacy policy.

## 8. Manufacturing và end-of-line

Thiết kế thêm flow cho:

- Initial programming.
- Key/certificate provisioning.
- VIN/variant coding.
- Calibration download.
- EOL test routine.
- Lock debug và chuyển lifecycle state.

## 9. Kịch bản lỗi cần thiết kế trước

| Thời điểm lỗi | Rủi ro | Câu hỏi recovery |
|---|---|---|
| Mất mạng khi download | package chưa đủ | có resume/chunk hash? incomplete package có bị bỏ qua? |
| Mất nguồn khi erase/program | bank đang ghi hỏng | boot stage/recovery có nằm ở vùng độc lập? |
| Image hợp lệ nhưng crash | boot loop | trial counter/timeout và rollback policy? |
| VCU mới, BMS cũ không tương thích | mất function cấp xe | dependency manifest và update order? |
| Credential/provisioning lỗi | ECU không thể authorize | recovery có yêu cầu physical service mode? |
| Rollback bị chặn hoàn toàn | khó phục hồi | có signed recovery exception được quản trị? |

Phải test các điểm ngắt thực tế, không chỉ review flow lý tưởng.

## 10. Kiểm tra nhanh

1. UDS, DoIP và Ethernet nằm ở các vai trò nào?
2. Vì sao target ECU vẫn verify signature dù T-Box tải package qua TLS?
3. `trial` khác `committed` ở điều kiện nào?
4. OTA orchestrator khác ECU bootloader thế nào?

## 11. Tóm tắt và nối sang bài sau

- Diagnostics cung cấp service có điều kiện truy cập; DTC ghi nhận trạng thái lỗi nhưng không tự sửa lỗi.
- Boot chain phải bảo vệ trust, version và recovery qua mất nguồn/image lỗi.
- OTA là bài toán transaction cấp xe gồm dependency, state, power, network, rollback và post-update health.

Bài 11 đặt các cơ chế này vào hai lập luận rộng hơn: lỗi vô ý (functional safety) và tấn công có chủ đích (cybersecurity).
