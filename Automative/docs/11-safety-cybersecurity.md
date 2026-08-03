# 11. Functional safety và cybersecurity

## 1. Hai mục tiêu khác nhau

- **Functional safety**: giảm rủi ro do lỗi ngẫu nhiên hoặc lỗi hệ thống của E/E function.
- **Cybersecurity**: giảm rủi ro do hành vi tấn công có chủ đích.

Hai lĩnh vực tương tác: một security breach có thể dẫn tới safety hazard, còn safety mechanism có thể tạo attack surface mới.

## 2. Safety lifecycle ở mức kiến trúc

```mermaid
flowchart LR
    ITEM[Item Definition] --> HARA[Hazard Analysis and Risk Assessment]
    HARA --> FSC[Functional Safety Concept]
    FSC --> TSC[Technical Safety Concept]
    TSC --> HWSW[HW/SW Safety Requirements]
    HWSW --> VNV[Verification and Validation]
    VNV --> CASE[Safety Case]
```

## 3. Safety mechanisms cấp ECU

- Watchdog và deadline monitoring.
- Voltage/clock monitoring.
- ECC và memory test.
- Lockstep core.
- Plausibility và range check.
- Redundant sensor/input.
- E2E protection cho communication.
- Safe-state output path.
- Freedom from interference.
- Fault logging và degraded mode.

## 4. Fault containment

```mermaid
flowchart TB
    FAULT[Fault] --> DET[Detect]
    DET --> ISO[Isolate]
    ISO --> SAFE[Safe State / Degraded Function]
    ISO --> RESET[Local Restart / ECU Reset]
    DET --> REPORT[DTC / Telemetry]
```

Kiến trúc cần phân biệt fail-silent, fail-safe và fail-operational.

## 5. Cybersecurity lifecycle

```mermaid
flowchart LR
    ASSET[Assets and Boundaries] --> TARA[Threat Analysis and Risk Assessment]
    TARA --> GOAL[Cybersecurity Goals]
    GOAL --> REQ[Technical Requirements]
    REQ --> DESIGN[Secure Architecture]
    DESIGN --> TEST[Verification / Pen Test]
    TEST --> MON[Field Monitoring and Incident Response]
```

## 6. Security architecture cấp xe

```mermaid
flowchart TB
    EXT[External Interfaces<br/>Cellular, Wi-Fi, USB, OBD] --> DMZ[T-Box / Infotainment DMZ]
    DMZ --> FW[Secure Gateway / Firewall]
    FW --> CTRL[Control Networks]
    FW --> HPC[HPC]
    IDS[IDS / Security Logging] --> SOC[Vehicle SOC / Backend]
    DMZ --> IDS
    FW --> IDS
    CTRL --> IDS
```

## 7. Security mechanisms cấp ECU

- Secure boot và measured boot.
- Signed/encrypted update khi cần.
- HSM và key isolation.
- Debug authentication.
- Secure diagnostics.
- Secure onboard communication.
- Access control và least privilege.
- Anti-rollback.
- Rate limiting và replay protection.
- Secure logging.

## 8. Safety–security co-engineering

| Tình huống | Safety concern | Security concern |
|---|---|---|
| Gateway chặn traffic | Có thể mất control message | Cần chặn malicious frame |
| ECU reset | Có thể mất function | Có thể là recovery khỏi attack |
| Debug port | Hữu ích cho failure analysis | Có thể bị khai thác |
| OTA rollback | Khôi phục bản ổn định | Có thể hạ về bản có lỗ hổng |
| Redundant channel | Tăng availability | Tăng attack surface |

Mọi security control ảnh hưởng timing/availability cần được đánh giá safety impact.

## 9. Safety/security evidence cần quản lý

- Requirement traceability.
- Architecture decision record.
- Threat/fault model.
- Interface safety/security assumptions.
- Test result và coverage.
- Tool qualification/validation khi áp dụng.
- Supplier safety manual và cybersecurity manual.
- Configuration/version baseline.
