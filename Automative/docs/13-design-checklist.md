# 13. Checklist thiết kế và review kiến trúc ECU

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
