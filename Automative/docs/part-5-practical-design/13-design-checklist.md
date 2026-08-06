# 13. Checklist thiết kế và review kiến trúc ECU

> Checklist giúp phát hiện thông tin thiếu. Một dấu `[x]` chỉ có giá trị khi liên kết tới artifact/evidence và có người chịu trách nhiệm.

[← Bài 12](12-reference-ev-architecture.md) · [Tổng quan Phần 5](README.md) · [Lộ trình chính](../../INDEX.md)

## Cách dùng checklist

1. Ghi rõ **scope**: review một ECU, một feature hay topology toàn xe.
2. Với mỗi dòng, chọn `Đạt / Chưa đạt / Không áp dụng / Open` và ghi rationale.
3. Gắn link tới requirement, diagram, interface table, calculation, test hoặc safety/security work product.
4. Mọi `Open` phải có owner, due date và impact nếu chưa đóng.
5. Review lại khi boundary, software version, network matrix hoặc safety/security assumption thay đổi.

Không đánh dấu “không áp dụng” chỉ vì chưa biết câu trả lời. Nếu một item thực sự không áp dụng, hãy ghi lý do có thể review.

## 1. System boundary

- [ ] ECU/feature boundary đã rõ.
- [ ] Sensor, actuator, external system và user interaction đã liệt kê.
- [ ] Assumption và dependency với ECU khác đã ghi nhận.
- [ ] Variant/market/vehicle line đã xác định.

## 2. Functional allocation

- [ ] Function được phân bổ theo timing, safety, security và bandwidth.
- [ ] Control loop nhanh được giữ đủ gần actuator.
- [ ] Owner của decision, arbitration và fallback rõ ràng.
- [ ] Degraded mode và minimal risk behavior được định nghĩa.

## 3. Hardware

- [ ] MCU/SoC đáp ứng CPU, RAM, Flash, I/O và nhiệt.
- [ ] Power transient, sleep current và wake source được phân tích.
- [ ] Watchdog, reset, clock, memory ECC và safety mechanisms đầy đủ.
- [ ] HSM/secure boot/debug lifecycle được thiết kế.
- [ ] Memory map và update partition hợp lý.

## 4. Network

- [ ] Bus load và bandwidth margin được tính.
- [ ] Signal/service ownership rõ.
- [ ] Timeout, freshness, counter, CRC/E2E được xác định.
- [ ] Gateway route và firewall rule được định nghĩa.
- [ ] Time synchronization và timestamp quality rõ.
- [ ] Network sleep/wake không tạo wake storm.

## 5. Software platform

- [ ] Chọn Classic, Adaptive, RTOS, Linux hoặc mixed architecture có lý do.
- [ ] Task/process/core allocation được mô tả.
- [ ] IPC và shared memory ownership rõ.
- [ ] RTE/BSW/ARA/module/cluster boundary được xác định.
- [ ] Nếu dùng AUTOSAR Classic, ICC1/2/3 và vendor boundary đã rõ.

## 6. Diagnostics và update

- [ ] UDS service, DID, DTC, routine và security access được thiết kế.
- [ ] Bootloader/recovery path tồn tại.
- [ ] Image authenticity, integrity và anti-rollback được kiểm tra.
- [ ] Power-loss behavior trong flashing được xử lý.
- [ ] ECU dependency và rollback cấp xe được xác định.

## 7. Functional safety

- [ ] Safety goals được trace tới technical safety requirement.
- [ ] Safety mechanism coverage có rationale.
- [ ] Freedom from interference được xem xét.
- [ ] Safe state và fault tolerant time interval rõ.
- [ ] Assumption of use từ supplier được đáp ứng.

## 8. Cybersecurity

- [ ] Asset, trust boundary và attack surface đã mô tả.
- [ ] Authentication/authorization theo least privilege.
- [ ] Key lifecycle và provisioning rõ.
- [ ] Secure debug và manufacturing lifecycle state rõ.
- [ ] Logging, intrusion detection và incident response được tính tới.

## 9. Verification

- [ ] Unit, integration, SIL, HIL và vehicle test strategy có coverage.
- [ ] Fault injection và network fault test được lên kế hoạch.
- [ ] Timing/WCET/load test có margin.
- [ ] Security test và penetration test có scope.
- [ ] Requirement–design–test traceability hoàn chỉnh.

## 10. Architecture review gate

Một kiến trúc sẵn sàng đi vào thiết kế chi tiết khi có tối thiểu:

1. Context và block diagram.
2. Interface control document.
3. State/mode diagram.
4. Timing/network budget.
5. Safety và security concept.
6. Boot/diagnostics/update concept.
7. Hardware/software allocation.
8. Risk list và open issues.

## 11. Evidence matrix tối thiểu

| Nhóm câu hỏi | Artifact/evidence nên có | Dấu hiệu chưa đủ |
|---|---|---|
| Boundary/allocation | context diagram, feature decomposition, allocation matrix | box có tên nhưng owner/assumption mơ hồ |
| Interface/network | ICD, signal/service matrix, timing/bus-load analysis | chỉ có mũi tên CAN/Ethernet |
| Hardware | block/power/reset/clock/memory diagram, budget, FMEA input | part number không có margin/rationale |
| Software | task/process/core map, state machine, resource/timing analysis | chỉ có layer diagram chung |
| Diagnostics/update | DID/DTC/routine concept, boot/update/recovery state | chỉ test happy path |
| Safety/security | traced requirement, mechanism/reaction, verification evidence | liệt kê watchdog/HSM nhưng không gắn risk |
| Verification | test strategy/result, fault injection, traceability | “sẽ test sau” không có coverage/owner |

## 12. Ví dụ dùng checklist: interface HPC → ESC

Một review ngắn không dừng ở “đã có CAN/Ethernet interface”:

- **Boundary:** HPC sở hữu planning; ESC sở hữu local brake control.
- **Data:** deceleration/motion target có unit, sign, range, quality và version.
- **Timing:** cycle/deadline/jitter/maximum age và time domain được phân tích end-to-end.
- **Protection:** E2E/freshness/source policy gắn với fault/threat model.
- **State:** startup, service unavailable, HPC reset, gateway reset và shutdown có transition rõ.
- **Fallback:** ESC reaction trace tới safety requirement; không dùng target cũ vô hạn.
- **Update:** version compatibility và order giữa HPC/gateway/ESC được quản lý.
- **Verification:** delayed/lost/corrupt/replayed/out-of-range message và reset được inject.

Nếu một dòng chưa có artifact, giữ nó là open issue thay vì đánh dấu hoàn thành bằng assumption ngầm.

## 13. Mẫu ghi một open issue

| Trường | Ví dụ |
|---|---|
| ID | ARCH-AEB-017 |
| Câu hỏi | Maximum age của motion request khi time sync degraded là bao nhiêu? |
| Impact | Có thể dùng target cũ ngoài safety timing assumption |
| Owner | System architect + ESC supplier |
| Evidence cần | timing analysis, interface update, fault-injection result |
| Due/gate | trước network design freeze |
| Trạng thái | Open |

## 14. Tóm tắt bộ tài liệu

Một kiến trúc chặt chẽ kể được chuỗi sau bằng artifact và evidence:

**yêu cầu → phân bổ function → ECU/network/HW/SW → interface/timing/state → failure và attack reaction → diagnostics/update → verification**.

Nếu chuỗi bị đứt, hãy quay về phần tương ứng:

- [Phần 1](../part-1-vehicle-architecture/README.md): boundary, function và topology.
- [Phần 2](../part-2-ecu-foundations/README.md): network, hardware và software ECU.
- [Phần 3](../part-3-autosar/README.md): Classic/Adaptive và platform boundary.
- [Phần 4](../part-4-lifecycle-safety/README.md): diagnostics, update, safety và security.
- [Phần 5](README.md): worked example và phương pháp review.

Cuối cùng, dùng [Thuật ngữ](../appendices/14-glossary.md) khi cần tra cứu và [Tài liệu tham khảo](../appendices/15-references.md) khi chuyển từ nhập môn sang specification/tiêu chuẩn chính thức.
