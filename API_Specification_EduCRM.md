# ĐẶC TẢ CHI TIẾT RESTful API – HỆ THỐNG EduCRM
*(Đồng bộ 100% với tài liệu [SRS_EduCRM_Quan_ly_Tuyen_sinh_va_Cham_soc_Hoc_vien.md](./SRS_EduCRM_Quan_ly_Tuyen_sinh_va_Cham_soc_Hoc_vien.md))*

---

## 1. QUY ƯỚC CHUNG (API CONVENTIONS)

- **Base URL:** `https://api.educrm.vn/api/v1`
- **Content-Type:** `application/json; charset=utf-8` *(trừ upload Excel/Audio dùng `multipart/form-data` và xuất PDF trả về `application/pdf`)*.
- **Authentication:** `Authorization: Bearer <JWT_ACCESS_TOKEN>`
  - Payload JWT nội bộ: `{ user_id, email, roles: ["EC", "MGR"] }` *(quan hệ N–N)*.
  - Payload JWT Mobile App: `{ parent_id, phone, role: "PARENT" }`.
- **Data Masking:** Khi tài khoản chỉ có vai trò `EC` (không có `MGR`/`ADMIN`), mọi trường `phone` trả về đều tự động che: `0903***689`.
- **Phân trang chuẩn:** `?page=1&limit=20&sort_by=created_at&order=desc`

### Cấu trúc Response Chuẩn
```json
// Thành công (200 / 201)
{ "success": true, "data": {}, "meta": { "page": 1, "limit": 20, "total": 125 } }

// Lỗi (400 / 401 / 403 / 404 / 409 / 422 / 500)
{ "success": false, "error": { "code": "ERROR_CODE", "message": "Mô tả lỗi tiếng Việt", "details": [] } }
```

---

## 2. MODULE 1: XÁC THỰC, NGƯỜI DÙNG & PHÂN QUYỀN (AUTH, USERS & ROLES N–N)

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/auth/login` | Public | Đăng nhập nội bộ | **Body:** `{ email, password }` | `200`: `{ access_token, refresh_token, user: { id, full_name, email, roles[], is_on_duty } }` |
| `POST` | `/auth/refresh` | Public | Cấp lại Access Token | **Body:** `{ refresh_token }` | `200`: `{ access_token, expires_in }` |
| `GET` | `/auth/me` | Auth | Thông tin tài khoản đang đăng nhập | *Header Bearer Token* | `200`: `{ id, full_name, email, roles[], is_on_duty, is_active }` |
| `GET` | `/users` | `ADMIN`, `MGR` | Danh sách nhân sự | **Query:** `?role=&is_active=&is_on_duty=&page=&limit=` | `200`: `{ items: [{ id, full_name, email, roles[], is_on_duty, is_active }], meta }` |
| `POST` | `/users` | `ADMIN` | Tạo nhân sự & gán nhiều vai trò | **Body:** `{ full_name, email, password, role_ids: [2, 4], is_on_duty }` | `201`: `{ id, full_name, email, roles[], is_active }` |
| `PUT` | `/users/:id/roles` | `ADMIN` | Cập nhật danh sách vai trò (`USER_ROLES`) | **Body:** `{ role_ids: [2, 3] }` | `200`: `{ user_id, roles: [{ id, code, name }] }` |
| `PATCH` | `/users/:id/duty-status` | `EC`, `MGR`, `ADMIN` | Bật/tắt trực nhận Lead Round-Robin | **Body:** `{ is_on_duty: true }` | `200`: `{ user_id, is_on_duty, updated_at }` |
| `DELETE` | `/users/:id` | `ADMIN` | Xóa mềm nhân sự & ghi `AUDIT_LOGS` | **Path:** `:id` | `200`: `{ id, is_active: false, deleted_at }` |
| `GET` | `/roles` | `ADMIN`, `MGR` | Danh mục tất cả vai trò | *Không có* | `200`: `[{ id, code, name, description }]` |

---

## 3. MODULE 2: CHIẾN DỊCH MARKETING (CAMPAIGNS)

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/campaigns` | `MKT`, `MGR`, `ADMIN` | Danh sách chiến dịch | **Query:** `?utm_source=&page=&limit=` | `200`: `{ items: [{ id, name, utm_source, budget, total_leads, enrolled_count, cpl }], meta }` |
| `POST` | `/campaigns` | `MKT`, `MGR` | Tạo chiến dịch mới | **Body:** `{ name, utm_source, budget }` | `201`: `{ id, name, utm_source, budget, created_at }` |
| `PATCH` | `/campaigns/:id` | `MKT`, `MGR` | Cập nhật chiến dịch | **Body:** `{ name?, budget?, utm_source? }` | `200`: `{ id, name, utm_source, budget, updated_at }` |
| `GET` | `/campaigns/:id/metrics` | `MKT`, `MGR` | Thống kê hiệu quả chiến dịch | **Query:** `?from_date=&to_date=` | `200`: `{ total_leads, duplicate_leads, enrolled_count, conversion_rate, cpl, cac, roi }` |

---

## 4. MODULE 3: QUẢN LÝ LEAD, ROUND-ROBIN, SLA 15P & MASS TRANSFER

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/leads/webhook` | Public *(Secret)* | Bắt Lead tự động, check trùng SĐT, chia Round-Robin & SLA 15p | **Body:** `{ full_name, phone, utm_source, note? }` | `201`: `{ lead_id, owner_id, sla_deadline, status: "NEW", is_duplicate: false }` *(hoặc `200` nếu trùng SĐT)* |
| `GET` | `/leads` | `EC` *(của mình)*, `MGR` | Danh sách Lead | **Query:** `?status=&sla_status=&campaign_id=&min_score=&page=&limit=` | `200`: `{ items: [{ id, full_name, phone, lead_score, owner_id, status, sla_deadline, sla_status }], meta }` |
| `POST` | `/leads` | `MKT`, `EC`, `MGR` | Nhập Lead thủ công | **Body:** `{ full_name, phone, campaign_id?, note? }` | `201`: `{ id, full_name, phone, owner_id, sla_deadline, status }` *(Lỗi `409` nếu trùng SĐT)* |
| `POST` | `/leads/import` | `MKT`, `MGR` | Import Lead từ file Excel | **Form-Data:** `file` (.xlsx/.csv), `campaign_id` | `200`: `{ total_rows, imported_count, duplicate_count, errors: [{ row, reason }] }` |
| `PATCH` | `/leads/:id` | `EC` *(của mình)*, `MGR` | Cập nhật trạng thái/thông tin Lead | **Body:** `{ full_name?, status?, note? }` | `200`: `{ id, full_name, status, updated_at }` |
| `POST` | `/leads/:id/convert` | `EC` *(của mình)*, `MGR` | Chuyển đổi 1 chạm sang Household + Student + Enrollment | **Body:** `{ parent_name, email?, address?, student_name, dob, course_id }` | `201`: `{ lead_status: "CONVERTED", household_id, student_id, enrollment_id }` |
| `POST` | `/leads/mass-transfer` | `MGR`, `ADMIN` | Chuyển giao hàng loạt giỏ Lead & ghi `AUDIT_LOGS` | **Body:** `{ from_ec_id, to_ec_id, lead_ids[], reason }` | `200`: `{ transferred_count, from_ec_id, to_ec_id, audit_log_id }` |
| `GET` | `/sla-violations` | `MGR`, `ADMIN` | Xem nhật ký vi phạm SLA 15 phút | **Query:** `?user_id=&from_date=&to_date=&page=&limit=` | `200`: `{ items: [{ id, user_id, user_name, lead_id, violated_at, reason }], meta }` |

---

## 5. MODULE 4: HỒ SƠ GIA ĐÌNH, PHỤ HUYNH & HỌC VIÊN 360 ĐỘ

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/households` | `EC` *(của mình)*, `ACA`, `MGR` | Danh sách Phụ huynh/Gia đình | **Query:** `?keyword=&page=&limit=` | `200`: `{ items: [{ id, parent_name, phone, email, address, student_count }], meta }` |
| `PATCH` | `/households/:id` | `EC`, `ACA`, `MGR` | Cập nhật thông tin Phụ huynh | **Body:** `{ parent_name?, email?, address? }` | `200`: `{ id, parent_name, phone, email, address }` |
| `GET` | `/students` | `EC` *(của mình)*, `ACA`, `MGR` | Danh sách Học viên | **Query:** `?status=&keyword=&page=&limit=` | `200`: `{ items: [{ id, student_name, dob, current_level, status, parent_name }], meta }` |
| `GET` | `/students/:id/profile-360` | `EC` *(của mình)*, `ACA`, `MGR` | Hồ sơ Học viên 360 độ hợp nhất | **Path:** `:id` | `200`: `{ student, parent, enrollments[], installments[], activities[], tickets[], ai_insights[] }` |
| `PATCH` | `/students/:id/placement-test` | `ACA`, `MGR` | Nhập điểm Test đầu vào & trình độ | **Body:** `{ enrollment_id, placement_test_score, current_level, note? }` | `200`: `{ student_id, current_level, enrollment_id, placement_test_score }` |

---

## 6. MODULE 5: DANH MỤC KHÓA HỌC & BẢNG GIÁ (COURSES)

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/courses` | Auth | Lấy danh mục khóa học/combo | **Query:** `?keyword=&page=&limit=` | `200`: `{ items: [{ id, course_code, course_name, total_sessions, base_tuition_fee }], meta }` |
| `POST` | `/courses` | `MGR`, `ADMIN` | Thêm khóa học mới | **Body:** `{ course_code, course_name, total_sessions, base_tuition_fee }` | `201`: `{ id, course_code, course_name, total_sessions, base_tuition_fee }` |
| `PATCH` | `/courses/:id` | `MGR`, `ADMIN` | Cập nhật học phí/số buổi | **Body:** `{ course_name?, total_sessions?, base_tuition_fee? }` | `200`: `{ id, course_code, course_name, total_sessions, base_tuition_fee }` |

---

## 7. MODULE 6: PHỄU KANBAN, STAGE GATE & TÍNH HỌC PHÍ CPQ (ENROLLMENTS)

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/enrollments` | `EC` *(của mình)*, `ACA`, `MGR` | Dữ liệu Kanban 6 bước | **Query:** `?stage=&ec_id=&is_rotting=&page=&limit=` | `200`: `{ items: [{ id, student_name, course_name, stage, final_fee, approval_status, is_rotting, days_in_stage }], meta }` |
| `POST` | `/enrollments` | `EC`, `MGR` | Tạo hồ sơ ghi danh / Tái tục | **Body:** `{ student_id, course_id, is_renewal? }` | `201`: `{ id, student_id, course_id, stage: "LEAD_NEW", approval_status: "AUTO" }` |
| `PATCH` | `/enrollments/:id/stage` | `EC` *(của mình)*, `MGR` | Kéo thẻ Kanban (kiểm tra Stage Gate) | **Body:** `{ stage, lost_reason? }` | `200`: `{ id, stage, updated_at }` *(Lỗi `422` nếu thiếu điểm Test / thiếu cọc / thiếu lý do Lost)* |
| `POST` | `/enrollments/:id/calculate-tuition` | `EC` *(của mình)*, `MGR` | Tính học phí CPQ & kiểm tra ưu đãi $>10\%$ | **Body:** `{ course_ids[], discount_percent, discount_reason? }` | `200`: `{ original_fee, discount_percent, final_fee, approval_status, can_export_pdf }` |
| `PATCH` | `/enrollments/:id/approve` | `MGR`, `ADMIN` | Phê duyệt / Từ chối ưu đãi $>10\%$ | **Body:** `{ status: "APPROVED" \| "REJECTED", note? }` | `200`: `{ id, approval_status, approved_by, can_export_pdf }` |
| `GET` | `/enrollments/:id/tuition-pdf` | `EC` *(của mình)*, `MGR` | Xuất Phiếu Báo Học Phí PDF | **Path:** `:id` | `200`: *Binary `application/pdf`* *(Lỗi `403` nếu `approval_status = PENDING/REJECTED`)* |

---

## 8. MODULE 7: ĐÓNG HỌC PHÍ THEO ĐỢT & PHIẾU THU (INSTALLMENTS & PAYMENTS)

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/enrollments/:id/installments` | `EC`, `ACA`, `MGR` | Danh sách đợt đóng học phí | **Path:** `:id` | `200`: `[{ id, installment_no, amount, due_date, payment_status }]` |
| `POST` | `/enrollments/:id/installments` | `EC`, `MGR` | Chia kế hoạch đóng phí theo đợt | **Body:** `{ installments: [{ installment_no, amount, due_date }] }` | `201`: `{ enrollment_id, total_amount, installments[] }` *(Lỗi `422` nếu tổng $\neq$ `final_fee`)* |
| `PATCH` | `/installments/:id/pay` | `EC`, `MGR`, `ADMIN` | Xác nhận đã thu tiền đợt đóng phí | **Body:** `{ payment_method: "TRANSFER" \| "CASH", paid_at? }` | `200`: `{ id, payment_status: "PAID", receipt_no, paid_at }` |
| `GET` | `/installments/:id/receipt-pdf` | `EC`, `MGR` | Xuất Biên lai thu học phí PDF | **Path:** `:id` | `200`: *Binary `application/pdf`* *(Lỗi `400` nếu đợt chưa `PAID`)* |

---

## 9. MODULE 8: TƯƠNG TÁC & LỊCH HẸN TEST / HỌC THỬ (ACTIVITIES & CALENDAR)

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/activities` | `EC` *(của mình)*, `ACA`, `MGR` | Dòng thời gian tương tác | **Query:** `?student_id=&lead_id=&activity_type=&page=&limit=` | `200`: `{ items: [{ id, activity_type, content, user_name, created_at }], meta }` |
| `POST` | `/activities` | `EC`, `ACA`, `MGR` | Ghi log cuộc gọi/Zalo/lịch hẹn *(đánh dấu đạt SLA)* | **Body:** `{ lead_id?, student_id?, activity_type, content, scheduled_at? }` | `201`: `{ id, activity_type, content, sla_marked_met: true, created_at }` |
| `GET` | `/calendar/appointments` | `EC`, `ACA`, `MGR` | Dữ liệu Calendar lịch Test & Học thử | **Query:** `?from_date=&to_date=&type=TEST_APPT\|DEMO_CLASS` | `200`: `[{ id, title, student_name, type, start_time, assigned_to }]` |

---

## 10. MODULE 9: TICKETING HỌC VỤ (SLA) & KHẢO SÁT CSAT

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/tickets` | `ACA`, `MGR`, `EC` *(xem)* | Danh sách Ticket học vụ | **Query:** `?priority=&status=&category=&assignee_id=&page=&limit=` | `200`: `{ items: [{ id, student_name, category, priority, sla_deadline, status, csat_score }], meta }` |
| `POST` | `/tickets` | `ACA`, `MGR` | Tạo Ticket mới & tính SLA | **Body:** `{ student_id, category, priority, description, assignee_id? }` | `201`: `{ id, category, priority, frt_deadline, sla_deadline, status: "OPEN" }` |
| `PATCH` | `/tickets/:id` | `ACA`, `MGR` | Cập nhật tiến độ / đóng Ticket | **Body:** `{ status?, assignee_id?, resolution_note? }` | `200`: `{ id, status, assignee_id, updated_at }` |
| `POST` | `/tickets/:id/csat` | Public *(Token)* | Gửi điểm CSAT (tự sinh Ticket P1 nếu $\le 2$ sao) | **Body:** `{ csat_score: 1..5, comment? }` | `200`: `{ ticket_id, csat_score, auto_p1_ticket_id: null \| 999 }` |

---

## 11. MODULE 10: BÁO CÁO DASHBOARD, EXPORT & AUDIT LOGS

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/dashboard/admissions` | `MKT`, `MGR`, `ADMIN` | Thống kê Phễu, CPL/CAC, Tỷ lệ tái tục | **Query:** `?from_date=&to_date=&campaign_id=` | `200`: `{ funnel_steps[], total_leads, enrolled_count, cpl, cac, re_enrollment_rate }` |
| `GET` | `/dashboard/forecast` | `MGR`, `ADMIN` | Doanh thu thực thu vs. Weighted Forecast | **Query:** `?month=2026-11` | `200`: `{ actual_revenue, weighted_forecast, pipeline_breakdown[] }` |
| `GET` | `/export/parents` | `MGR`, `ADMIN` *(Khóa EC)* | Xuất Excel danh sách Phụ huynh & ghi `AUDIT_LOGS` | **Query:** `?status=&from_date=&to_date=` | `200`: *Binary `.xlsx`* *(Lỗi `403 Forbidden` nếu gọi bằng tài khoản `EC`)* |
| `GET` | `/audit-logs` | `MGR`, `ADMIN` | Tra cứu nhật ký bảo mật | **Query:** `?user_id=&action=&from_date=&to_date=&page=&limit=` | `200`: `{ items: [{ id, user_name, action, target_entity, details, created_at }], meta }` |

---

## 12. MODULE 11: DỊCH VỤ AI & CẢNH BÁO CHỦ ĐỘNG (AI SERVICES)

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/ai/leads/:id/score` | `EC`, `MGR`, System | Chấm điểm Lead & gợi ý EC tối ưu | **Path:** `:id` | `200`: `{ lead_id, score: 86, label: "HOT", recommended_ec_id, reasons[] }` |
| `POST` | `/ai/activities/:id/summarize` | `EC`, `MGR` | Tóm tắt cuộc gọi/chat (đã ẩn PII) | **Path:** `:id`, **Body:** `{ raw_text?, audio_url? }` | `200`: `{ insight_id, summary_bullets[], objections[], next_best_action }` |
| `POST` | `/ai/students/:id/recommend-path` | `EC`, `ACA`, `MGR` | Đề xuất Combo khóa học & soạn tin tư vấn | **Body:** `{ target_goal, budget_range? }` | `200`: `{ recommended_courses[], estimated_months, draft_message }` |
| `GET` | `/ai/students/:id/dropout-risk` | `ACA`, `MGR` | Dự báo nguy cơ bỏ học & cảm xúc | **Path:** `:id` | `200`: `{ dropout_risk_score: 78, label: "HIGH_RISK", sentiment: "NEGATIVE", risk_factors[] }` |
| `POST` | `/ai/chatbot/message` | Public *(Web/Zalo)* | Chatbot RAG 24/7 & đặt lịch Test | **Body:** `{ session_id, channel, message, phone? }` | `200`: `{ reply_text, suggested_actions[], created_lead_id? }` |
| `POST` | `/ai/tickets/triage` | `ACA`, `MGR`, System | Tự động phân loại Ticket & gợi ý phản hồi | **Body:** `{ ticket_id, content }` | `200`: `{ suggested_category, suggested_priority, draft_reply }` |
| `GET` | `/ai/alerts` | Auth *(theo role)* | Danh sách cảnh báo bất thường chủ động | **Query:** `?severity=&alert_type=&is_resolved=&page=&limit=` | `200`: `{ items: [{ id, alert_type, severity, message, is_resolved, created_at }], meta }` |
| `PATCH` | `/ai/alerts/:id/resolve` | `MKT`, `EC`, `ACA`, `MGR` | Đánh dấu đã xử lý cảnh báo AI | **Body:** `{ resolution_note? }` | `200`: `{ id, is_resolved: true, resolved_at }` |
| `POST` | `/ai/analytics/ask` | `MGR`, `ADMIN` | AI BI Copilot hỏi-đáp dữ liệu tiếng Việt | **Body:** `{ question }` | `200`: `{ answer, chart_data[], generated_at }` |

---

## 13. MODULE 12: MOBILE APP PHỤ HUYNH & HỌC VIÊN (`/api/v1/mobile/*`)

*(Đăng nhập không cần mật khẩu bằng SĐT + OTP; nhận Push Notification qua FCM/APNs)*

| Method | Endpoint | Quyền | Mô tả | Request (Query / Body) | Response (Status & Data) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/mobile/auth/request-otp` | Public | Gửi mã OTP 6 số tới SĐT Phụ huynh | **Body:** `{ phone }` | `200`: `{ message: "OTP đã được gửi", expires_in: 180 }` *(Lỗi `404` nếu SĐT chưa đăng ký)* |
| `POST` | `/mobile/auth/verify-otp` | Public | Xác thực OTP & lưu `device_token` | **Body:** `{ phone, otp_code, device_token, platform: "IOS"\|"ANDROID" }` | `200`: `{ access_token, parent: { id, parent_name, phone, email } }` |
| `GET` | `/mobile/students` | `PARENT` | Danh sách các con trong gia đình | *Header Bearer Token* | `200`: `[{ id, student_name, dob, current_level, status }]` |
| `GET` | `/mobile/students/:id/overview` | `PARENT` | Xem lộ trình, điểm Test & lịch học | **Path:** `:id` | `200`: `{ student, placement_test_score, active_enrollments[], upcoming_appointments[] }` |
| `GET` | `/mobile/tuition/installments` | `PARENT` | Xem công nợ & các đợt đóng phí | **Query:** `?student_id=&payment_status=` | `200`: `[{ id, course_name, installment_no, amount, due_date, payment_status }]` |
| `GET` | `/mobile/tuition/receipts/:id/pdf` | `PARENT` | Tải biên lai / phiếu báo học phí PDF | **Path:** `:id` | `200`: *Binary `application/pdf`* |
| `GET` | `/mobile/tickets` | `PARENT` | Danh sách Ticket đã gửi & tiến độ | **Query:** `?status=&page=&limit=` | `200`: `{ items: [{ id, category, priority, status, sla_deadline, created_at }], meta }` |
| `POST` | `/mobile/tickets` | `PARENT` | Tự gửi yêu cầu học vụ/khiếu nại | **Body:** `{ student_id, category, description }` | `201`: `{ id, category, priority, status: "OPEN", sla_deadline }` |
| `POST` | `/mobile/tickets/:id/csat` | `PARENT` | Chấm điểm hài lòng CSAT (1–5 sao) | **Body:** `{ csat_score: 1..5, comment? }` | `200`: `{ ticket_id, csat_score, message: "Cảm ơn đánh giá của quý phụ huynh" }` |
| `POST` | `/mobile/ai/chat` | `PARENT` | Chat với AI Assistant 24/7 trên App | **Body:** `{ message, student_id? }` | `200`: `{ reply_text, quick_replies[] }` |
