
# KẾ HOẠCH 4 TUẦN (TINH GỌN – CHUYÊN SÂU 1 LĨNH VỰC)

> - **Phạm vi tập trung:** Đi sâu duy nhất **Lĩnh vực 1 – Quản lý Quy trình Hoạt động Doanh nghiệp (BPM & Workflow)**, lấy **Quy trình Mua hàng đến Thanh toán (P2P)** làm bài toán lõi để phân tích và đặc tả đến cùng.
> - **Mục tiêu nhỏ gọn:** Hoàn thiện bộ hồ sơ **Phân tích Nghiệp vụ & Đặc tả SRS chuyên sâu** (kèm sơ đồ BPMN 2.0, dữ liệu, wireframe và kịch bản kiểm thử) cho phân hệ BPM.
> - **Trạng thái:** Tuần 1 (Nghiên cứu tài liệu tổng quan) đã hoàn thành.

---


## LỘ TRÌNH 4 TUẦN

```mermaid
gantt
    title Kế hoạch 4 Tuần - Chuyên sâu Lĩnh vực 1 (BPM & Workflow)
    dateFormat  YYYY-MM-DD
    axisFormat  Tuần %W

    section Tiến độ
    Tuần 1: Nghiên cứu tài liệu & Khung SRS tổng quan :done, w1, 2026-11-23, 7d
    Tuần 2: Đào sâu nghiệp vụ BPM & Vẽ BPMN 2.0 (P2P) :active, w2, 2026-11-30, 7d
    Tuần 3: Thiết kế Dữ liệu (ERD), e-Form & Wireframe :w3, 2026-12-07, 7d
    Tuần 4: Kiểm thử logic, Chốt SRS BPM & Báo cáo    :w4, 2026-12-14, 7d
```

---


## CHI TIẾT CÔNG VIỆC TỪNG TUẦN

|      Tuần       | Trọng tâm                                 | Công việc cụ thể                                                                                                                                                                                                                                                                                                                                                                           | Đầu ra (Deliverable)                                                         | Trạng thái  |
|      :---:      | :---                                      | :---                                                                                                                                                                                                                                                                                                                                                                                       | :---                                                                         | :---:       |
|   **Tuần 1**    | **Nghiên cứu tài liệu**                   | Đọc tài liệu tổng quan, đối sánh ứng dụng (_Base Workflow, MISA AMIS, Camunda 8_) và chốt khung SRS nền.                                                                                                                                                                                                                                                                                   | File SRS tổng quan hiện trạng.                                               | ✅ Đã xong  |
|   **Tuần 2**    | **Đào sâu Nghiệp vụ & Quy trình BPM**     | - Phân tích chi tiết hiện trạng (As-Is) vs. tối ưu (To-Be) của **Quy trình P2P**.<br>- Vẽ sơ đồ **BPMN 2.0 (Swimlane)** rõ các bước: _PR $\rightarrow$ Check Kho/Ngân sách $\rightarrow$ RFQ ($\ge 3$ báo giá) $\rightarrow$ Duyệt DOA $\rightarrow$ PO $\rightarrow$ Nhập kho $\rightarrow$ Đối chiếu 3 bên_.<br>- Chốt bộ Use Case & 8 mã yêu cầu `FR-BPM-01` $\rightarrow$ `FR-BPM-08`. | - Sơ đồ BPMN 2.0 chuẩn cho quy trình P2P.<br>- Biểu đồ Use Case phân hệ BPM. | ⏳ Kế tiếp  |
|   **Tuần 3**    | **Thiết kế Dữ liệu & Giao diện Mẫu**      | - Thiết kế **ERD thu gọn** cho BPM (`Process_Definition`, `Process_Instance`, `eForm_Data`, `SLA_Rule`, `Event_Log`).<br>- Thiết kế Wireframe 3 màn hình lõi: _(1) Trình kéo thả quy trình/e-Form, (2) Màn hình duyệt phiếu P2P & Đối chiếu 3 bên, (3) Dashboard theo dõi SLA/Điểm nghẽn_.                                                                                                 | - Sơ đồ ERD phân hệ BPM.<br>- 3 màn hình Wireframe/Prototype.                | ⬜ Chưa làm |
|   **Tuần 4**    | **Kiểm chứng & Hoàn thiện Báo cáo**       | - Viết 10 kịch bản kiểm thử (_Test Cases_) cho các chốt chặn: _thiếu 3 báo giá, vượt hạn mức DOA, lệch đối chiếu 3 bên, quá hạn SLA tự leo thang_.<br>- Đóng gói báo cáo SRS chuyên sâu Lĩnh vực 1 và làm Slide (10–12 trang) trình bày.                                                                                                                                                   | - Bộ Test Cases P2P.<br>- Báo cáo SRS BPM hoàn chỉnh & Slide bảo vệ.         | ⬜ Chưa làm |
