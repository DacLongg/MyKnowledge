# 11. Functional safety và cybersecurity

> Bài này không dạy toàn bộ ISO 26262 hay ISO/SAE 21434. Nó cung cấp bản đồ để hiểu hai lifecycle gặp nhau tại architecture, interface, diagnostics và update.

[← Bài 10](10-diagnostics-bootloader-ota.md) · [Tổng quan Phần 4](README.md) · [Sang Phần 5 →](../part-5-practical-design/README.md)

## Bạn sẽ hiểu gì?

- Fault, error, failure và attack không phải từ đồng nghĩa.
- HARA → safety goal → safety concept khác TARA → cybersecurity goal → secure architecture.
- Detection, containment, degraded/safe behavior phải nối với hazard/threat cụ thể.
- Một control như reset, firewall, debug hay rollback có thể tạo trade-off safety–security.

Mô hình tối giản: **fault** là nguyên nhân bất thường; nó có thể tạo **error** trong trạng thái nội bộ; error lan ra biên có thể thành **failure** quan sát được. **Attack** là hành động có chủ đích nhằm khai thác vulnerability và có thể gây fault/error/failure tương tự hoặc mới.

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

**Cách đọc sơ đồ:** `Item Definition` xác định function/boundary/assumption. HARA nhận diện hazard và phân loại rủi ro để tạo safety goal. Functional Safety Concept phân bổ functional safety requirement; Technical Safety Concept chuyển thành cơ chế/technical requirement cho hệ thống; sau đó phân rã HW/SW, verify/validate và gom argument/evidence vào safety case. Mũi tên thẳng chỉ luồng chính; lifecycle thật có nhiều vòng phản hồi khi thiết kế hoặc test phát hiện assumption sai.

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

**Cách đọc sơ đồ:** fault cần được detect trước fault-tolerant time interval liên quan. Isolation ngăn error lan; từ đó hệ thống có thể chuyển safe/degraded state hoặc restart cục bộ. Reporting hỗ trợ service/analysis nhưng không thay thế reaction thời gian thực. Reset chỉ là một nhánh và không luôn an toàn — nó có thể làm mất function lâu hơn.

- **Fail-silent:** thành phần dừng phát output sai.
- **Fail-safe:** hệ thống đi về trạng thái được xác định là an toàn cho hazard đang xét.
- **Fail-operational:** tiếp tục cung cấp function cần thiết sau một số lỗi đã giả định.

Các từ này chỉ có nghĩa khi gắn với item, fault set, thời gian và operating condition cụ thể.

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

**Cách đọc sơ đồ:** asset/trust boundary là đầu vào cho TARA. Threat scenario và risk dẫn tới cybersecurity goal/requirement, rồi secure design và verification. Khác safety case chỉ kết thúc ở phát hành, cybersecurity nhấn mạnh field monitoring/incident response vì threat và vulnerability thay đổi trong vòng đời. Field evidence có thể buộc quay lại threat analysis và update.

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

**Cách đọc sơ đồ:** external interface đi vào DMZ (T-Box/infotainment), sau đó phải qua secure gateway/firewall mới tới control network/HPC. IDS thu telemetry từ nhiều vùng và gửi sự kiện phù hợp về SOC/backend. Đây là defense in depth: DMZ bị compromise không nên đồng nghĩa attacker có quyền tự do trên control network.

Trust boundary không có nghĩa mọi thứ bên trong luôn đáng tin. ECU nội bộ, supplier image, diagnostic tool và service account vẫn cần identity, least privilege và monitoring theo threat model.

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

## 10. Worked example: message AEB không hợp lệ

Giả sử ESC nhận một brake request quá cũ nhưng có format đúng:

1. **Safety analysis** hỏi việc dùng target cũ có thể gây hazard nào, deadline/fault-tolerant time là bao nhiêu và safe/degraded reaction là gì.
2. **Security analysis** hỏi target cũ xuất hiện do delay/fault hay replay attack; attacker có đường vào nào và cần freshness/authentication nào.
3. **Architecture** dùng timestamp/counter/E2E hoặc security mechanism phù hợp, timeout tại receiver, plausibility với vehicle state và gateway policy.
4. **Reaction** không chỉ “drop frame”: ESC cần chọn output/fallback đã được safety concept định nghĩa và ghi evidence đủ cho diagnostics/security monitoring.
5. **Verification** inject delayed, duplicated, reordered, corrupted và unauthorized message; đo detection/reaction time và kiểm tra không tạo hazard phụ.

Một cơ chế đơn lẻ hiếm khi đủ: CRC có thể phát hiện corruption nhưng không chứng minh sender được phép; authentication không chứng minh target có ý nghĩa vật lý hợp lý.

## 11. Kiểm tra nhanh

1. Fault, error và failure nối nhau thế nào?
2. DTC/reporting có thay safe reaction thời gian thực không?
3. Vì sao reset hoặc firewall drop có thể tạo safety impact?
4. CRC và message authentication giải quyết các thuộc tính nào khác nhau?

## 12. Tóm tắt Phần 4

- Safety quản lý rủi ro do malfunctioning behavior; cybersecurity quản lý rủi ro do threat có chủ đích.
- Cả hai cần boundary, assumption, requirement, mechanism, reaction, verification và evidence có traceability.
- Co-engineering là bắt buộc tại network, state, diagnostics, update, reset, debug và monitoring.

[Phần 5](../part-5-practical-design/README.md) sẽ dùng một EV tham chiếu để ghép topology, platform, update, safety và security thành một câu chuyện kiến trúc hoàn chỉnh.
