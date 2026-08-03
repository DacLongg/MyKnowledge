# 10. Diagnostics, bootloader và OTA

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
