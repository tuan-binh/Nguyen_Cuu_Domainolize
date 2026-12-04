# ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)
## ĐỀ TÀI: HỆ THỐNG QUẢN LÝ TUYỂN SINH VÀ CHĂM SÓC HỌC VIÊN 360 ĐỘ (EduCRM)
*(Chuyên sâu Phạm trù 3: Quản lý Quan hệ Khách hàng CRM ứng dụng trong Lĩnh vực Giáo dục & Đào tạo)*

> **Thông tin Tài liệu:**
> - **Phạm vi:** Thiết kế đặc tả đầy đủ để nghiên cứu chuyên sâu và xây dựng dự án phần mềm **EduCRM** cho mô hình Trung tâm Đào tạo (Ngoại ngữ / Tin học / Kỹ năng) hoặc Hệ thống Giáo dục tư thục.
> - **Cơ sở tham chiếu 3 nguồn:**
>   1. **Chuẩn lý thuyết CRM (Internet):** Kiến trúc 3 trụ cột (*Operational – Analytical – Collaborative CRM*), Mô hình chuyển đổi thực thể (*Lead $\rightarrow$ Household/Parent/Student $\rightarrow$ Enrollment*), Phễu tuyển sinh (*Admissions Pipeline*), Dự báo doanh thu có trọng số (*Weighted Forecast*) và Phân tích giữ chân (*RFM / Dropout Risk*).
>   2. **Thực trạng ngành Giáo dục Việt Nam:** Giải quyết nỗi đau đặc thù: *Người học (Học viên) $\neq$ Người trả tiền (Phụ huynh)*, rơi rớt học viên tiềm năng do gọi chậm (*Speed-to-Lead*), quên lịch hẹn Test đầu vào/Học thử, bỏ lỡ học viên sắp kết thúc khóa (mất doanh thu tái tục *Re-enrollment*), và mất danh sách phụ huynh khi tư vấn viên nghỉ việc.
>   3. **Ứng dụng phổ biến đối sánh:** *HubSpot for Education, Salesforce Education Cloud, Zoho CRM, Getfly CRM, EasyEdu, DotB, CenterOnline*.

---

## 1. TỔNG QUAN HỆ THỐNG & PHÂN VAI TÁC NHÂN (ACTORS)

### 1.1. Mô hình Chuyển đổi Thực thể Đặc thù Ngành Giáo dục
Khác với CRM bán lẻ thông thường, **EduCRM** giải quyết triệt để mối quan hệ **Gia đình – Phụ huynh – Học viên – Lộ trình khóa học**:

```mermaid
flowchart LR
    L["1. Lead Tiềm năng\n(SĐT từ FB Ads / Web / Zalo)"] -->|"Chấm điểm & Chia tự động\nSLA gọi <= 15 phút"| T["2. Tư vấn & Đặt lịch\nTest đầu vào / Học thử"]
    T -->|"Bấm CONVERT\n(Chuyển đổi 1 chạm)"| C["3. Hồ sơ Gia đình (Household)\n• Phụ huynh (Người trả tiền)\n• Học viên (Người đi học)"]
    C --> E["4. Hồ sơ Ghi danh (Enrollment)\nKhóa học, Học phí, Ưu đãi"]
    E -->|"Đóng học phí thành công"| S["5. Học viên Chính thức\nHọc vụ, Ticket, CSAT & Tái tục"]
```

### 1.2. Danh sách Tác nhân (Actors)

| Mã Actor | Tên Vai trò | Trách nhiệm chính trên Hệ thống EduCRM |
| :---: | :--- | :--- |
| **ACT-01** | **Nhân viên Marketing** | Quản lý chiến dịch tuyển sinh (gắn mã `UTM`), theo dõi nguồn Lead, chi phí trên mỗi học viên đăng ký (**CPL / CAC**). |
| **ACT-02** | **Tư vấn viên Tuyển sinh (EC / Admissions)** | Tiếp nhận Lead mới, gọi điện tư vấn (VoIP), đặt lịch Test đầu vào & Học thử, quản lý phễu tuyển sinh, lập phiếu tính học phí và chốt ghi danh. |
| **ACT-03** | **Trưởng nhóm Tuyển sinh / Giám đốc Trung tâm** | Giám sát phễu tuyển sinh, phê duyệt mức học bổng/ưu đãi vượt khung ($>10\%$), chuyển giao giỏ Lead khi nhân sự nghỉ việc, xem báo cáo doanh thu & tỷ lệ tái tục. |
| **ACT-04** | **Nhân viên Học vụ & CSKH (Academic / CS)** | Nhập điểm Test đầu vào, xếp lớp học thử/chính thức, xử lý Ticket yêu cầu (học bù, bảo lưu, chuyển lớp, khiếu nại), theo dõi cảnh báo học viên nghỉ học & nhắc tái tục khóa mới. |
| **ACT-05** | **Phụ huynh / Học viên (External)** | Điền form đăng ký tư vấn, nhận tin nhắn nhắc lịch Test/Học thử & phiếu báo học phí qua Zalo/Email, chấm điểm khảo sát hài lòng **CSAT**. |

### 1.3. Phạm vi Hệ thống (Scope – IEEE 830 Section 1.2)
- **Trong phạm vi (In-Scope):** Thu hút và chia Lead tự động (SLA 15 phút), Quản trị Phễu tuyển sinh Kanban (Stage Gate), Lịch Test đầu vào/Học thử, Hồ sơ Gia đình–Học viên 360 độ, Tính học phí CPQ & Duyệt ưu đãi $>10\%$, Thu học phí theo đợt & xuất PDF, Ticketing học vụ & CSAT Closed-Loop, Cảnh báo bỏ học & Tái tục, Phân quyền RBAC (N–N), và 10 tính năng AI hỗ trợ tác nghiệp/cảnh báo.
- **Ngoài phạm vi (Out-of-Scope):** Không bao gồm Hệ thống quản lý học tập trực tuyến (LMS/E-learning), chấm công & tính lương giáo viên (HRM), kế toán thuế & phát hành hóa đơn điện tử VAT, và quản lý kho giáo trình.

### 1.4. Bảng Thuật ngữ & Từ viết tắt (Definitions & Acronyms – IEEE 830 Section 1.3)

| Thuật ngữ / Viết tắt | Diễn giải đầy đủ |
| :---: | :--- |
| **EC** | *Education Consultant* – Tư vấn viên tuyển sinh. |
| **SLA** | *Service Level Agreement* – Cam kết thời gian xử lý (VD: gọi Lead trong 15 phút; phản hồi Ticket P1 trong 2 giờ). |
| **CPQ** | *Configure, Price, Quote* – Công cụ cấu hình Combo khóa học, áp dụng ưu đãi và xuất phiếu báo học phí tự động. |
| **CSAT** | *Customer Satisfaction Score* – Điểm khảo sát mức độ hài lòng của phụ huynh (thang 1–5 sao). |
| **CPL / CAC** | *Cost Per Lead / Customer Acquisition Cost* – Chi phí trên mỗi Lead / Chi phí để có 1 học viên ghi danh. |
| **LTV** | *Lifetime Value* – Tổng giá trị doanh thu vòng đời của một học viên (bao gồm tái tục nhiều khóa). |
| **UTM** | *Urchin Tracking Module* – Tham số gắn trên URL để đo lường hiệu quả nguồn chiến dịch Marketing. |
| **RBAC** | *Role-Based Access Control* – Cơ chế phân quyền dựa trên vai trò (hỗ trợ 1 người dùng có nhiều vai trò). |
| **PII** | *Personally Identifiable Information* – Dữ liệu định danh cá nhân (SĐT, Email, Họ tên) cần che giấu/bảo mật. |
| **RAG** | *Retrieval-Augmented Generation* – Kỹ thuật AI tra cứu kho tri thức trung tâm trước khi sinh câu trả lời Chatbot. |

### 1.5. Đặc điểm Người dùng, Ràng buộc, Giả định & Phụ thuộc (IEEE 830 Section 2.3–2.5)
- **Đặc điểm Người dùng (User Characteristics):**
  - *Nhân viên nội bộ (`MKT`, `EC`, `ACA`, `MGR`):* Sử dụng **Web App nội bộ** hàng ngày (4–8 giờ/ngày) trên máy tính/tablet; cần thao tác kéo thả Kanban nhanh, xem Hồ sơ 360 độ, tính học phí CPQ và Dashboard báo cáo.
  - *Phụ huynh/Học viên (`PAR`):* Giai đoạn Lead mới tương tác qua **Web Form / Facebook Lead Ads / Zalo OA** (không cần tải app); sau khi ghi danh sử dụng **Mobile App (iOS/Android)** đăng nhập nhanh bằng **SĐT + OTP** để xem lộ trình học, điểm Test, công nợ/biên lai PDF, gửi Ticket, chấm CSAT và nhận Push Notification.
- **Ràng buộc chung (General Constraints):**
  - Tuân thủ quy định bảo vệ dữ liệu cá nhân (**Nghị định 13/2023/NĐ-CP**) đối với thông tin phụ huynh và học sinh dưới 16 tuổi (áp dụng *Data Masking*, *Audit Log*, và *PII Masking* trước khi gọi LLM).
  - Đồng hồ SLA tuyển sinh vận hành theo múi giờ Việt Nam (`UTC+7`) trong khung giờ hành chính `08:00 – 21:00`.
- **Giả định & Phụ thuộc (Assumptions & Dependencies):**
  - Hệ thống phụ thuộc vào tính sẵn sàng của API bên thứ 3: **Facebook Lead Ads Webhook**, **Zalo OA / ZNS**, **Tổng đài VoIP**, và **dịch vụ LLM/Speech-to-Text** (có cơ chế *Graceful Fallback* khi gián đoạn).
  - Người dùng nội bộ có kết nối Internet ổn định để nhận thông báo Realtime (WebSocket).

---

## 2. PHÂN TÍCH 5 NGHIỆP VỤ & QUY TRÌNH VẬN HÀNH THỰC TẾ TRONG EduCRM

### Nghiệp vụ 1: Thu hút Lead Đa kênh, Tự động Chia Lead & Thu hồi theo SLA (Speed-to-Lead)
1. Phụ huynh/học viên để lại thông tin qua Landing Page, Facebook Lead Ads hoặc Zalo OA $\rightarrow$ Hệ thống tự bắt **Lead** kèm nguồn chiến dịch (`UTM`) và kiểm tra trùng SĐT.
2. Hệ thống tự động chia Lead cho Tư vấn viên (EC) theo cơ chế xoay vòng **Round-Robin** (hoặc theo Cơ sở/Độ tuổi học viên) và bật đồng hồ **Speed-to-Lead SLA (15 phút)**.
3. **Cơ chế Thu hồi Tự động (Auto Re-claiming):** Nếu quá 15 phút giờ hành chính mà EC không phát sinh cuộc gọi/tương tác ghi nhận trên hệ thống, Lead tự động bị thu hồi khỏi giỏ của EC đó và chia cho EC kế tiếp.

### Nghiệp vụ 2: Quản trị Phễu Tuyển sinh (Admissions Pipeline), Test Đầu vào & Học thử (Demo Class)
Quản lý trực quan trên bảng **Kanban 6 giai đoạn** có **Điều kiện thoát bước (Stage Gate)**:
1. `Lead mới (10%)` $\rightarrow$ Gọi điện khai thác nhu cầu (Độ tuổi, Mục tiêu điểm số, Ngân sách).
2. `Đã hẹn Test đầu vào (25%)` $\rightarrow$ Hệ thống tự gửi tin nhắn nhắc lịch cho phụ huynh trước 2 giờ.
3. `Đã có kết quả Test & Tư vấn lộ trình (50%)` $\rightarrow$ **Stage Gate:** Bắt buộc bộ phận Học vụ đã nhập điểm Test đầu vào mới được kéo sang bước này.
4. `Tham gia Học thử – Demo Class (75%)` $\rightarrow$ Ghi nhận phản hồi của học viên & giáo viên sau buổi học thử.
5. `Đã đóng học phí – Enrolled (100%)` $\rightarrow$ Chính thức chuyển thành Học viên.
6. `Từ chối / Chưa có nhu cầu – Lost (0%)` $\rightarrow$ Bắt buộc chọn lý do (Học phí cao, Không khớp lịch học, Chọn trung tâm khác) để phân tích *Win-Loss*.

### Nghiệp vụ 3: Tính Học phí Tự động (Tuition CPQ), Duyệt Ưu đãi & Quản lý Đóng phí Theo đợt
1. Khi phụ huynh đồng ý lộ trình (VD: *Combo IELTS 5.0 $\rightarrow$ 6.5* trị giá 24 triệu), EC mở công cụ tính học phí: hệ thống tự áp dụng bảng giá chuẩn và các chương trình ưu đãi cố định (VD: *Ưu đãi đăng ký sớm 5%*, *Ưu đãi anh chị em ruột 5%*).
2. **Khóa liên động duyệt ưu đãi:** Nếu EC nhập mức giảm giá/học bổng đặc biệt vượt thẩm quyền ($> 10\%$), **hệ thống tự động khóa nút Xuất Phiếu Báo Học Phí** và đẩy yêu cầu sang Giám đốc Trung tâm duyệt trên hệ thống.
3. Hỗ trợ chia kế hoạch đóng học phí theo đợt (VD: *Đợt 1 cọc giữ chỗ 30% – Đợt 2 đóng 70% trước ngày khai giảng*) và tự động nhắc nợ quá hạn.

### Nghiệp vụ 4: Chăm sóc Học vụ (Ticketing SLA) & Khảo sát Hài lòng (CSAT Closed-Loop)
1. Mọi yêu cầu phát sinh trong quá trình học (*Xin nghỉ phép/học bù, Xin chuyển lớp, Bảo lưu, Phản ánh chất lượng giáo viên*) được ghi nhận thành **Ticket** có mức độ ưu tiên (P1–P4) và 2 đồng hồ **SLA** (*Thời gian phản hồi đầu tiên FRT* & *Thời gian xử lý dứt điểm*).
2. Sau khi đóng Ticket hoặc kết thúc giữa kỳ/cuối khóa, hệ thống gửi khảo sát **CSAT (1–5 sao)** cho phụ huynh. Nếu phụ huynh chấm $\le 2\text{ sao}$, hệ thống **tự động tạo Ticket Khiếu nại P1** báo ngay cho Giám đốc Trung tâm xử lý trong 2 giờ.

### Nghiệp vụ 5: Cảnh báo Nguy cơ Bỏ học (Dropout Risk) & Tự động Thúc đẩy Tái tục (Re-enrollment / Up-sell)
1. **Cảnh báo Bỏ học sớm:** Nếu học viên nghỉ học không phép $\ge 2\text{ buổi liên tiếp}$ hoặc điểm kiểm tra giữa kỳ dưới chuẩn, hệ thống bật cờ Đỏ **Nguy cơ bỏ học (Dropout Risk)** giao Task cho CSKH gọi hỏi thăm phụ huynh ngay lập tức.
2. **Tự động nhắc Tái tục (Renewal Automation):** Trước khi khóa học hiện tại kết thúc **3 tuần**, hệ thống tự động tạo một **Cơ hội Tái tục (Renewal Opportunity)** trên phễu tuyển sinh cho EC phụ trách để mời phụ huynh đóng phí học tiếp khóa nâng cao (tối ưu hóa giá trị vòng đời học viên **LTV**).

---

## 3. ĐẶC TẢ YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS – FR)

| Mã FR | Tên Chức năng | Mô tả Chi tiết Yêu cầu Kỹ thuật | Mức ưu tiên |
| :---: | :--- | :--- | :---: |
| **FR-EDU-01** | **Thu thập Lead Đa kênh & Check Trùng SĐT** | Cho phép nhập Lead thủ công, import Excel hoặc nhận tự động qua Webhook/Form đăng ký kèm mã `UTM`. Tự động kiểm tra và cảnh báo trùng Số điện thoại/Email. | **Must** |
| **FR-EDU-02** | **Chia Lead Tự động (Round-Robin) & Auto Re-claiming** | Tự động phân bổ Lead mới cho danh sách EC đang trực. Đếm ngược SLA 15 phút: nếu chưa có log cuộc gọi/tương tác, tự động thu hồi Lead và chuyển cho EC tiếp theo. | **Must** |
| **FR-EDU-03** | **Chuyển đổi 1 chạm & Hồ sơ Học viên 360 độ** | Nút `[Convert Lead]` tạo đồng thời 3 thực thể liên kết: `Household` (Gia đình), `Parent` (Phụ huynh) và `Student` (Học viên). Màn hình 360 độ hiển thị tập trung: *Thông tin liên hệ, Dòng thời gian tương tác (Call/Zalo/Note), Kết quả Test đầu vào, Lịch sử Khóa học, Công nợ học phí và Ticket học vụ*. | **Must** |
| **FR-EDU-04** | **Bảng Kanban Phễu Tuyển sinh & Stage Gate** | Giao diện Kanban kéo thả 6 bước tuyển sinh. Bắt buộc kiểm tra điều kiện thoát bước (VD: phải có điểm Test đầu vào mới được kéo sang bước *Tư vấn lộ trình*; phải chọn lý do khi kéo sang *Lost*). Cảnh báo màu Đỏ các hồ sơ nằm im quá 5 ngày (*Deal Rotting*). | **Must** |
| **FR-EDU-05** | **Quản lý Lịch hẹn Test Đầu vào & Học thử (Demo Class)** | Cho phép đặt lịch hẹn Test đầu vào/Học thử gắn với từng Lead; hiển thị dạng Lịch (*Calendar View*) theo cơ sở/giáo viên; tự động ghi nhận kết quả Test và gửi thông báo nhắc lịch. | **Must** |
| **FR-EDU-06** | **Tính Học phí Tự động (Tuition CPQ) & Duyệt Ưu đãi** | Chọn khóa học/combo từ danh mục chuẩn, tự động tính tổng học phí và giảm trừ ưu đãi. Nếu tổng `% Ưu đãi > 10%`, tự động khóa nút Xuất phiếu báo học phí và gửi yêu cầu phê duyệt cho Quản lý trung tâm. | **Must** |
| **FR-EDU-07** | **Quản lý Đóng Học phí Theo đợt & Xuất Phiếu thu PDF** | Cho phép chia tổng học phí thành nhiều đợt thanh toán (*Cọc – Đợt 1 – Đợt 2*), theo dõi trạng thái *Đã thu / Còn nợ / Quá hạn*, và xuất biên lai/phiếu báo học phí định dạng PDF chuẩn. | **Must** |
| **FR-EDU-08** | **Hệ thống Ticketing Học vụ & Đồng hồ SLA** | Tạo và phân công Ticket (Học bù, Bảo lưu, Chuyển lớp, Khiếu nại) theo mức độ P1–P4; đếm ngược thời gian phản hồi (FRT) và thời gian xử lý; tự động cảnh báo khi sắp trễ SLA. | **Should** |
| **FR-EDU-09** | **Khảo sát CSAT & Tự động Mở Ticket Khiếu nại P1** | Cung cấp form khảo sát CSAT (1–5 sao) gắn với từng Ticket/Khóa học; nếu phụ huynh đánh giá $\le 2\text{ sao}$, hệ thống tự động tạo Ticket P1 giao thẳng cho Quản lý. | **Should** |
| **FR-EDU-10** | **Cảnh báo Nguy cơ Bỏ học & Tự động Tạo Cơ hội Tái tục** | Tự động quét dữ liệu điểm danh/ngày kết thúc khóa: gắn cờ *Dropout Risk* nếu nghỉ $\ge 2$ buổi liên tiếp; tự động sinh *Renewal Opportunity* trước khi kết thúc khóa 21 ngày. | **Should** |
| **FR-EDU-11** | **Bảo mật Dữ liệu Phụ huynh (Data Masking & Mass Transfer)** | Che giấu số điện thoại trên giao diện của EC (`0903***689`), khóa chức năng xuất file Excel đối với vai trò EC; cho phép Quản lý chuyển giao toàn bộ danh sách Lead/Học viên sang EC mới chỉ bằng 1 thao tác (*Mass Transfer*). | **Must** |
| **FR-EDU-12** | **Dashboard Báo cáo Tuyển sinh & Dự báo Doanh thu** | Hiển thị theo thời gian thực: *Tỷ lệ chuyển đổi từng bước phễu (Conversion Funnel), Doanh thu thực thu vs. Dự báo có trọng số (Weighted Forecast), Hiệu quả nguồn Marketing (ROI/CPL), và Tỷ lệ Tái tục (Re-enrollment Rate)*. | **Must** |

---

## 4. CÁC QUY TẮC NGHIỆP VỤ CỐT LÕI (BUSINESS RULES – BR)

- **BR-EDU-01 (Quy tắc Dự báo Doanh thu Tuyển sinh):**
  $$\text{Weighted Forecast} = \text{Học phí đã thu (100\%)} + \sum \left(\text{Học phí dự kiến}_i \times \text{Xác suất bước phễu}_i\right)$$
- **BR-EDU-02 (Quy tắc Chặn Đẩy Phễu Ảo):** Không cho phép kéo thẻ hồ sơ sang bước `Đã có kết quả Test` nếu trường `Placement_Test_Score` đang rỗng; không cho phép chuyển sang `Đã đóng học phí (Enrolled)` nếu chưa có ít nhất 1 giao dịch thanh toán cọc được xác nhận.
- **BR-EDU-03 (Quy tắc Phân quyền Ưu đãi):** EC tự duyệt ưu đãi $\le 10\%$; ưu đãi từ $>10\%$ đến $20\%$ bắt buộc có trạng thái `Approved` của Trưởng nhóm/Giám đốc trung tâm.
- **BR-EDU-04 (Quy tắc Thu hồi Lead):** Đồng hồ SLA 15 phút chỉ chạy trong giờ làm việc hành chính (08:00 – 21:00); Lead đổ về ngoài giờ sẽ bắt đầu đếm SLA từ 08:00 sáng hôm sau.
- **BR-EDU-05 (Quy tắc Bảo vệ Tài sản Dữ liệu):** Tài khoản EC chỉ nhìn thấy Lead/Học viên được gán cho chính mình (`Owner_ID == Current_User_ID`) và không bao giờ được phép xóa bản ghi (chỉ hỗ trợ xóa mềm *Soft Delete* bởi Admin).

---

## 5. MÔ HÌNH DỮ LIỆU CỐT LÕI (CORE DATA ENTITIES – ERD SƠ BỘ)

Hệ thống dự án **EduCRM** được triển khai đồng bộ với **16 bảng dữ liệu chính** *(bao gồm 14 bảng nghiệp vụ lõi và 2 bảng hỗ trợ AI)*:
1. `Users` *(Thông tin nhân sự, Tài khoản đăng nhập, Trạng thái hoạt động & trực nhận Lead)*
2. `Roles` *(Danh mục Vai trò phân quyền: MKT, EC, ACA, MGR, ADMIN)*
3. `User_Roles` *(Bảng trung gian quan hệ Nhiều–Nhiều N-N giữa Người dùng và Vai trò: 1 người dùng có nhiều vai trò, 1 vai trò có nhiều người dùng)*
4. `Campaigns` *(Chiến dịch Marketing, mã UTM, Ngân sách)*
5. `Leads` *(Lead tiềm năng, Nguồn, Điểm số, Chủ sở hữu, Thời hạn SLA)*
6. `Households_Parents` *(Hồ sơ Gia đình & Phụ huynh – Người thanh toán)*
7. `Students` *(Hồ sơ Học viên, Ngày sinh, Trình độ hiện tại, Trạng thái học)*
8. `Courses_Pricebooks` *(Danh mục Khóa học, Số buổi, Học phí chuẩn)*
9. `Enrollments` *(Hồ sơ Ghi danh/Cơ hội trên Pipeline, Bước hiện tại, Điểm Test đầu vào, % Ưu đãi, Người duyệt, Lý do Lost)*
10. `Installments_Payments` *(Lịch đóng học phí theo đợt & Biên lai thực thu)*
11. `Activities_Logs` *(Lịch sử cuộc gọi, Lịch hẹn Test/Học thử, Ghi chú tư vấn)*
12. `Tickets_CSAT` *(Phiếu yêu cầu học vụ/khiếu nại, Mức ưu tiên, Đồng hồ SLA, Điểm CSAT)*
13. `SLA_Violations` *(Nhật ký vi phạm SLA 15 phút của EC khi bị thu hồi Lead tự động)*
14. `Audit_Logs` *(Nhật ký kiểm toán bảo mật: xuất Excel, Mass Transfer, xóa mềm dữ liệu)*
15. `AI_Insights_Logs` *(Kết quả phân tích AI: chấm điểm Lead, tóm tắt cuộc gọi, gợi ý lộ trình, dự báo bỏ học & cảm xúc)*
16. `AI_Alerts` *(Cảnh báo chủ động từ AI: tắc nghẽn phễu, bất thường ưu đãi, rủi ro công nợ, tăng CPL)*

---

## 6. YÊU CẦU PHI CHỨC NĂNG & GIAO DIỆN NGOÀI (NFR & EXTERNAL INTERFACES – IEEE 830)

### 6.1. Yêu cầu Phi chức năng Định lượng (NFR & System Attributes)

| Mã NFR | Hạng mục | Tiêu chuẩn cần đạt cho Dự án |
| :---: | :--- | :--- |
| **NFR-01** | **Hiệu năng (Performance)** | Tải bảng Kanban và Hồ sơ Học viên 360 độ trong $\le 1,5\text{ giây}$; chịu tải tối thiểu **200 CCU** (người dùng đồng thời) và **50 Lead Webhook/giây** không mất gói tin. |
| **NFR-02** | **Bảo mật (Security)** | Đăng nhập bằng JWT/Session bảo mật, mật khẩu mã hóa Bcrypt/Argon2, phân quyền RBAC (N–N) chặt chẽ ở cả API lẫn UI, che SĐT (*Data Masking*), ẩn PII trước khi gọi AI. |
| **NFR-03** | **Sẵn sàng & Sao lưu (Availability & Recovery)** | Đảm bảo Uptime tối thiểu **99,5%/tháng**; sao lưu CSDL tự động hàng ngày (RPO $\le 24\text{ giờ}$, RTO $\le 2\text{ giờ}$). |
| **NFR-04** | **Khả năng mở rộng & Bảo trì** | Kiến trúc RESTful API chuẩn, tách biệt dịch vụ AI (*Graceful Fallback* khi AI timeout $>5\text{ giây}$), ghi log tập trung dễ bảo trì. |
| **NFR-05** | **Giao diện & Bản địa hóa (UX & Localization)** | Hỗ trợ kéo thả Kanban mượt mà, Responsive (Laptop/Mobile), giao diện chuẩn tiếng Việt, múi giờ `UTC+7` và định dạng tiền tệ `VNĐ`. |

### 6.2. Yêu cầu Giao diện Ngoài (External Interface Requirements – IEEE 830 Section 3.2)
- **Giao diện Người dùng (User Interfaces) – Kiến trúc 2 Ứng dụng:**
  - *Web App Nội bộ (`MKT`, `EC`, `ACA`, `MGR`, `ADMIN`):* WebApp Responsive (Chrome, Edge, Safari mới nhất) với các màn hình trọng tâm: *Kanban Pipeline*, *Hồ sơ 360 độ*, *Calendar Test/Demo*, *Công cụ tính học phí CPQ* và *Dashboard AI Copilot*.
  - *Mobile App Phụ huynh & Học viên (`PAR`):* Ứng dụng di động đa nền tảng (*Flutter / React Native* cho iOS & Android), đăng nhập bằng **SĐT + OTP**, gồm các màn hình: *Hồ sơ con em & Điểm Test*, *Công nợ & Biên lai PDF*, *Gửi & Theo dõi Ticket*, *Khảo sát CSAT*, và *AI Chat 24/7*.
- **Giao diện Phần cứng (Hardware Interfaces):** Máy tính văn phòng/laptop (hỗ trợ tai nghe/micro cho VoIP) cho nhân viên nội bộ; điện thoại thông minh iOS/Android cho phụ huynh/học viên.
- **Giao diện Phần mềm (Software Interfaces):** Tích hợp REST Webhook với *Facebook Lead Ads*, *Zalo OA / ZNS*, *SMS/Zalo OTP* (đăng nhập Mobile App), *Firebase Cloud Messaging (FCM) / APNs* (Push Notification), *Tổng đài VoIP*, *PDF Engine*, và *LLM / Speech-to-Text API*.
- **Giao diện Truyền thông (Communications Interfaces):** Toàn bộ lưu lượng mã hóa qua **HTTPS (TLS 1.2+)**; trao đổi dữ liệu chuẩn **JSON (RESTful API)**; thông báo đẩy SLA 15 phút và cảnh báo AI trên Web dùng **WebSocket / SSE**, trên Mobile App dùng **FCM / APNs**.

---

## 7. BIỂU ĐỒ USE CASE & ĐẶC TẢ USE CASE CHI TIẾT (USE CASE SPECIFICATIONS)

### 7.1. Biểu đồ Use Case Tổng thể Hệ thống EduCRM

```mermaid
flowchart LR
    MKT(["Marketing"])
    EC(["Tư vấn viên (EC)"])
    MGR(["Quản lý / Giám đốc"])
    ACA(["Học vụ & CSKH"])
    PAR(["Phụ huynh / Học viên"])

    subgraph EduCRM["HỆ THỐNG EduCRM (TUYỂN SINH & CHĂM SÓC HỌC VIÊN 360)"]
        UC1["UC-01: Quản lý Chiến dịch & Bắt Lead UTM"]
        UC2["UC-02: Chia Lead Round-Robin & Auto Re-claim"]
        UC3["UC-03: Tư vấn, Convert Lead & Hồ sơ 360"]
        UC4["UC-04: Quản trị Phễu Kanban & Đặt lịch Test/Demo"]
        UC5["UC-05: Nhập điểm Test đầu vào & Xếp lớp"]
        UC6["UC-06: Tính Học phí CPQ & Trình duyệt Ưu đãi"]
        UC7["UC-07: Phê duyệt Ưu đãi > 10% & Mass Transfer"]
        UC8["UC-08: Quản lý Đóng phí theo đợt & Xuất PDF"]
        UC9["UC-09: Xử lý Ticket Học vụ (SLA) & Khảo sát CSAT"]
        UC10["UC-10: Cảnh báo Bỏ học & Tạo Cơ hội Tái tục"]
        UC11["UC-11: Xem Dashboard Tuyển sinh & Dự báo Doanh thu"]
    end

    MKT --> UC1
    MKT --> UC11
    PAR --> UC1
    PAR --> UC9
    EC --> UC2
    EC --> UC3
    EC --> UC4
    EC --> UC6
    EC --> UC8
    EC --> UC10
    ACA --> UC5
    ACA --> UC9
    ACA --> UC10
    MGR --> UC7
    MGR --> UC9
    MGR --> UC11
```

### 7.2. Đặc tả Chi tiết 3 Use Case Cốt lõi (Core Use Case Specifications)

#### Đặc tả UC-02 & UC-03: Tiếp nhận Lead, Auto Re-claiming SLA 15 phút & Chuyển đổi 1 chạm (Convert Lead)
| Thuộc tính | Nội dung chi tiết |
| :--- | :--- |
| **Mã & Tên Use Case** | `UC-02/03` – Tiếp nhận Lead, Kiểm soát SLA 15 phút và Chuyển đổi thành Hồ sơ Gia đình/Học viên |
| **Tác nhân chính** | Tư vấn viên Tuyển sinh (`EC`), Hệ thống tự động (`SLA Cron Job`) |
| **Tiền điều kiện (Pre-condition)** | Lead mới được tạo từ Form/Webhook hợp lệ (không trùng SĐT) và có ít nhất 1 EC đang bật trạng thái `Trực nhận Lead`. |
| **Luồng sự kiện chính (Main Flow)** | 1. Hệ thống gán `Owner_ID` cho EC theo thuật toán xoay vòng **Round-Robin** và thiết lập `SLA_Deadline = Now + 15 phút`.<br>2. Hệ thống gửi thông báo đẩy (Realtime Notification) cho EC.<br>3. Trong vòng 15 phút, EC mở màn hình Lead (SĐT hiển thị dạng che `0903***689`), bấm gọi tư vấn và lưu Ghi chú tương tác (`Activity_Log`).<br>4. Hệ thống đánh dấu `SLA_Status = Met` (Đạt hạn).<br>5. Sau khi xác nhận phụ huynh có nhu cầu thật, EC bấm nút **`[Convert Lead]`**.<br>6. Hệ thống tự động tạo đồng thời 3 bản ghi liên kết: `Household_Parent`, `Student` và `Enrollment` (nằm ở cột `Lead mới` trên Kanban), đồng thời chuyển trạng thái Lead gốc thành `Converted`. |
| **Luồng ngoại lệ (Exception Flow)** | - **E1 (Quá hạn 15 phút):** Cron Job phát hiện `Now > SLA_Deadline` và chưa có `Activity_Log` $\rightarrow$ Tự động ghi nhận 1 lỗi vi phạm SLA cho EC hiện tại, thu hồi Lead và gán cho EC kế tiếp trong hàng đợi.<br>- **E2 (Trùng SĐT):** Nếu SĐT đã tồn tại trong hệ thống, từ chối tạo Lead mới và gắn thông báo `"Khách hàng cũ quay lại"` vào hồ sơ của EC đang phụ trách. |
| **Hậu điều kiện (Post-condition)** | Dữ liệu được chuẩn hóa sang Hồ sơ 360 độ; không bị rơi rớt Lead và bảo toàn lịch sử tương tác. |

#### Đặc tả UC-06 & UC-07: Tính Học phí Tự động (Tuition CPQ) & Khóa Liên động Phê duyệt Ưu đãi > 10%
| Thuộc tính | Nội dung chi tiết |
| :--- | :--- |
| **Mã & Tên Use Case** | `UC-06/07` – Lập Phiếu Báo Học phí (CPQ) và Phê duyệt Ưu đãi vượt thẩm quyền |
| **Tác nhân chính** | Tư vấn viên (`EC`), Quản lý Trung tâm (`Manager`) |
| **Tiền điều kiện (Pre-condition)** | Hồ sơ `Enrollment` đã có kết quả `Placement_Test_Score` và đang ở bước *Tư vấn lộ trình* hoặc *Học thử*. |
| **Luồng sự kiện chính (Main Flow)** | 1. EC chọn 1 hoặc nhiều khóa học (Combo) từ bảng `Courses_Pricebooks`.<br>2. Hệ thống tự động cộng tổng học phí gốc (`Original_Fee`).<br>3. EC nhập tỷ lệ giảm giá/học bổng (`Discount_Percent`).<br>4. **Nếu `Discount_Percent <= 10%`:** Hệ thống tự động chuyển `Approval_Status = Auto_Approved`, tính `Final_Fee` và mở nút `[Xuất Phiếu Báo Học phí PDF]`.<br>5. **Nếu `Discount_Percent > 10%`:** Hệ thống **khóa cứng nút Xuất PDF**, yêu cầu EC nhập lý do xin ưu đãi và bấm `[Trình Quản lý duyệt]`.<br>6. Quản lý nhận thông báo, kiểm tra hồ sơ và bấm `[Phê duyệt (Approve)]` $\rightarrow$ Hệ thống mở khóa xuất PDF và cho phép tạo lịch đóng học phí theo đợt. |
| **Luồng ngoại lệ (Exception Flow)** | - **E1 (Quản lý Từ chối):** Quản lý bấm `[Từ chối (Reject)]` kèm lý do $\rightarrow$ Hồ sơ trả về trạng thái `Rejected`, EC bắt buộc giảm mức chiết khấu về $\le 10\%$ hoặc trình lại mức mới. |
| **Hậu điều kiện (Post-condition)** | Kiểm soát chặt chẽ doanh thu và biên lợi nhuận, chống tình trạng EC tự ý giảm giá sai quy định. |

#### Đặc tả UC-09: Xử lý Ticket Học vụ (SLA) & Vòng Phản hồi Khép kín (CSAT Closed-Loop)
| Thuộc tính | Nội dung chi tiết |
| :--- | :--- |
| **Mã & Tên Use Case** | `UC-09` – Tiếp nhận, Xử lý Ticket Học vụ và Tự động Khởi tạo Khiếu nại P1 khi CSAT thấp |
| **Tác nhân chính** | Học vụ/CSKH (`ACA`), Phụ huynh (`PAR`), Quản lý (`MGR`) |
| **Luồng sự kiện chính (Main Flow)** | 1. Nhân viên Học vụ tạo `Ticket` gắn với `Student_ID`, chọn phân loại (*Học bù / Bảo lưu / Chuyển lớp / Khiếu nại*) và mức ưu tiên (*P1–P4*).<br>2. Hệ thống tự động tính `FRT_Deadline` và `Resolution_Deadline`.<br>3. Nhân viên xử lý, cập nhật kết quả và chuyển Ticket sang trạng thái `Resolved / Closed`.<br>4. Hệ thống tự động gửi đường link khảo sát **CSAT (1–5 sao)** cho Phụ huynh.<br>5. Phụ huynh chấm điểm và gửi nhận xét.<br>6. **Nếu `CSAT_Score <= 2`:** Hệ thống lập tức tự động sinh 1 bản ghi `Ticket` mới có mức độ **`P1 - Khẩn cấp (SLA 2 giờ)`**, gán trực tiếp cho `Manager` kèm thông báo cảnh báo Đỏ. |

---

## 8. BIỂU ĐỒ HOẠT ĐỘNG (ACTIVITY DIAGRAMS)

### 8.1. Activity Diagram: Quy trình Tuyển sinh End-to-End (Từ Lead đến Ghi danh & Đóng học phí)

```mermaid
flowchart TD
    Start((Bắt đầu)) --> A1["Phụ huynh đăng ký Form / Ads\n(Gắn mã UTM)"]
    A1 --> D1{"SĐT đã tồn tại?"}
    D1 -- "Có" --> A1B["Ghi nhận tương tác vào Hồ sơ cũ"] --> End1((Kết thúc))
    D1 -- "Không" --> A2["Tạo Lead mới & Chia Round-Robin cho EC\n(Bật đồng hồ SLA 15 phút)"]
    A2 --> D2{"EC gọi điện trong 15p?"}
    D2 -- "Không (Timeout)" --> A2B["Ghi vi phạm SLA, Thu hồi Lead\n& Chia cho EC kế tiếp"] --> D2
    D2 -- "Có" --> A3["Lưu Log tư vấn & Bấm Convert Lead\n(Sinh Household + Parent + Student + Enrollment)"]
    A3 --> A4["Đặt lịch Test đầu vào &\nHọc vụ nhập điểm Placement Test"]
    A4 --> A5["Tư vấn lộ trình, Học thử (Demo Class)\n& Lập Phiếu tính học phí (CPQ)"]
    A5 --> D3{"Mức ưu đãi > 10%?"}
    D3 -- "Có" --> A6["Khóa xuất PDF & Trình Quản lý duyệt"]
    A6 --> D4{"Quản lý duyệt?"}
    D4 -- "Từ chối" --> A5
    D4 -- "Đồng ý" --> A7["Mở khóa xuất Phiếu báo học phí PDF"]
    D3 -- "Không (<= 10%)" --> A7
    A7 --> A8["Tạo lịch đóng phí theo đợt &\nXác nhận thu tiền cọc"]
    A8 --> A9["Chuyển trạng thái Enrollment = Enrolled\n& Xếp lớp chính thức"] --> End2((Kết thúc))
```

---

## 9. BIỂU ĐỒ TUẦN TỰ (SEQUENCE DIAGRAMS)

### 9.1. Sequence Diagram 1: Tự động Chia Lead & Thu hồi SLA 15 phút (Auto Re-claiming)

```mermaid
sequenceDiagram
    autonumber
    actor PH as Phụ huynh (Web/Ads)
    participant API as Backend API
    participant DB as Database
    participant CRON as SLA Scheduler (Cron)
    actor EC1 as Tư vấn viên 1 (EC1)
    actor EC2 as Tư vấn viên 2 (EC2)

    PH->>API: POST /api/leads/webhook (Họ tên, SĐT, UTM)
    API->>DB: Kiểm tra trùng SĐT trong bảng Leads và Parents
    DB-->>API: Không trùng - Lấy EC1 tiếp theo (Round-Robin)
    API->>DB: INSERT Lead (owner=EC1, sla_deadline=Now+15m, status=NEW)
    API-->>EC1: Push Notification (Bạn có Lead mới - SLA 15 phút)

    Note over CRON,EC1: 15 phút trôi qua, EC1 không phát sinh cuộc gọi/log

    CRON->>DB: SELECT Leads WHERE status=NEW AND quá hạn sla_deadline
    DB-->>CRON: Trả về Lead_ID 1024 của EC1
    CRON->>DB: INSERT SLA_Violation (user=EC1, lead=1024)
    CRON->>DB: UPDATE Lead 1024 SET owner=EC2, sla_deadline=Now+15m
    CRON-->>EC1: Thông báo (Lead 1024 đã bị thu hồi do quá hạn SLA)
    CRON-->>EC2: Push Notification (Bạn nhận Lead chuyển giao 1024)
    EC2->>API: POST /api/activities (Log cuộc gọi tư vấn)
    API->>DB: UPDATE Lead 1024 SET status=CONTACTED, sla_status=MET
```

### 9.2. Sequence Diagram 2: Lập Báo giá Học phí (CPQ) & Phê duyệt Ưu đãi > 10%

```mermaid
sequenceDiagram
    autonumber
    actor EC as Tư vấn viên (EC)
    participant UI as Frontend WebApp
    participant API as Backend API
    participant DB as Database
    actor MGR as Quản lý Trung tâm

    EC->>UI: Chọn Combo Khóa học & Nhập Ưu đãi = 15%
    UI->>API: POST /api/enrollments/{id}/calculate-tuition
    API->>DB: Lấy học phí gốc từ Courses_Pricebooks
    API->>API: Kiểm tra BR-EDU-03: 15% > 10% (Vượt quyền EC)
    API->>DB: UPDATE Enrollment (discount=15%, approval_status='PENDING_APPROVAL')
    API-->>UI: Trả về kết quả & Cờ khóa nút xuất PDF (can_export_pdf=false)
    UI-->>EC: Hiển thị trạng thái "Chờ Quản lý duyệt ưu đãi"

    API-->>MGR: Gửi thông báo duyệt ưu đãi (Học viên A - Xin giảm 15%)
    MGR->>UI: Mở chi tiết tờ trình & Bấm [Phê duyệt]
    UI->>API: PATCH /api/enrollments/{id}/approve (status='APPROVED')
    API->>DB: UPDATE Enrollment SET approval_status='APPROVED', approved_by=MGR
    API-->>EC: Thông báo ("Ưu đãi 15% đã được duyệt - Đã mở khóa xuất PDF")
    EC->>API: GET /api/enrollments/{id}/tuition-pdf
    API-->>EC: Xuất file Phiếu báo học phí PDF chuẩn
```

---

## 10. BIỂU ĐỒ TRẠNG THÁI (STATE MACHINE DIAGRAMS)

### 10.1. Vòng đời Trạng thái Hồ sơ Ghi danh (Enrollment State Machine)

```mermaid
stateDiagram-v2
    [*] --> LeadMoi: Convert từ Lead (10%)
    LeadMoi --> DaHenTest: Đặt lịch Test đầu vào (25%)
    DaHenTest --> DaCoKetQuaTest: Học vụ nhập điểm Test (50%)
    DaCoKetQuaTest --> HocThuDemo: Xếp lớp Học thử (75%)
    DaCoKetQuaTest --> ChoDuyetUuDai: Lập CPQ có Ưu đãi > 10%
    HocThuDemo --> ChoDuyetUuDai: Lập CPQ có Ưu đãi > 10%
    ChoDuyetUuDai --> DaDuyetHocPhi: Quản lý Approve
    ChoDuyetUuDai --> DaCoKetQuaTest: Quản lý Reject (Sửa lại ưu đãi)
    HocThuDemo --> DaDuyetHocPhi: Lập CPQ có Ưu đãi <= 10%
    DaDuyetHocPhi --> DaGhiDanh: Xác nhận thu tiền cọc (Enrolled - 100%)
    LeadMoi --> TuChoiLost: Chọn lý do Lost (0%)
    DaHenTest --> TuChoiLost: Chọn lý do Lost (0%)
    DaCoKetQuaTest --> TuChoiLost: Chọn lý do Lost (0%)
    HocThuDemo --> TuChoiLost: Chọn lý do Lost (0%)
    DaGhiDanh --> [*]
    TuChoiLost --> [*]
```

---

## 11. THIẾT KẾ CƠ SỞ DỮ LIỆU CHI TIẾT (ENTITY RELATIONSHIP DIAGRAM – ERD)

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : "has"
    ROLES ||--o{ USER_ROLES : "assigned to"
    USERS ||--o{ LEADS : "owns (Round-Robin)"
    CAMPAIGNS ||--o{ LEADS : "generates (UTM)"
    LEADS ||--o| HOUSEHOLDS_PARENTS : "converts to"
    HOUSEHOLDS_PARENTS ||--|{ STUDENTS : "has children"
    STUDENTS ||--o{ ENROLLMENTS : "registers"
    COURSES ||--o{ ENROLLMENTS : "enrolled in"
    USERS ||--o{ ENROLLMENTS : "manages / approves"
    ENROLLMENTS ||--|{ INSTALLMENTS_PAYMENTS : "paid via"
    STUDENTS ||--o{ ACTIVITIES_LOGS : "has timeline"
    STUDENTS ||--o{ TICKETS_CSAT : "raises support"
    USERS ||--o{ SLA_VIOLATIONS : "incurs"
    LEADS ||--o{ SLA_VIOLATIONS : "reclaimed from"
    USERS ||--o{ AUDIT_LOGS : "performs"
    LEADS ||--o{ AI_INSIGHTS_LOGS : "scored by"
    STUDENTS ||--o{ AI_INSIGHTS_LOGS : "analyzed for risk/path"
    ACTIVITIES_LOGS ||--o| AI_INSIGHTS_LOGS : "summarized by"
    TICKETS_CSAT ||--o| AI_INSIGHTS_LOGS : "sentiment analyzed"
    AI_INSIGHTS_LOGS ||--o{ AI_ALERTS : "triggers"
    USERS ||--o{ AI_ALERTS : "receives"

    USERS {
        int id PK
        string full_name
        string email "Unique"
        string password_hash
        boolean is_active "Hỗ trợ khóa / xóa mềm"
        boolean is_on_duty "Trạng thái trực nhận Lead"
    }

    ROLES {
        int id PK
        string code "Unique: MKT | EC | ACA | MGR | ADMIN"
        string name
        string description
    }

    USER_ROLES {
        int user_id PK, FK
        int role_id PK, FK
        datetime assigned_at
    }

    CAMPAIGNS {
        int id PK
        string name
        string utm_source
        decimal budget
    }

    LEADS {
        int id PK
        int campaign_id FK
        int owner_id FK
        string full_name
        string phone "Unique"
        int lead_score
        string status "NEW | CONTACTED | CONVERTED | LOST"
        datetime sla_deadline
        string sla_status "PENDING | MET | BREACHED"
    }

    HOUSEHOLDS_PARENTS {
        int id PK
        string parent_name
        string phone "Unique - Đăng nhập OTP & Masked on EC UI"
        string email
        string address
        string device_token "FCM/APNs Push Notification cho Mobile App"
    }

    STUDENTS {
        int id PK
        int parent_id FK
        string student_name
        date dob
        string current_level
        string status "PROSPECT | ACTIVE | PAUSED | DROPOUT_RISK"
    }

    COURSES {
        int id PK
        string course_code
        string course_name
        int total_sessions
        decimal base_tuition_fee
    }

    ENROLLMENTS {
        int id PK
        int student_id FK
        int course_id FK
        int ec_id FK
        int approved_by FK "Manager duyệt ưu đãi > 10%"
        string stage "LEAD_NEW | TEST_BOOKED | TESTED | DEMO | ENROLLED | LOST"
        float placement_test_score
        decimal discount_percent
        string approval_status "AUTO | PENDING | APPROVED | REJECTED"
        decimal final_fee
        string lost_reason "Bắt buộc khi stage = LOST"
        date end_date "Dùng để nhắc Tái tục trước 21 ngày"
    }

    INSTALLMENTS_PAYMENTS {
        int id PK
        int enrollment_id FK
        int installment_no "Đợt 1, 2, 3"
        decimal amount
        date due_date
        string payment_status "UNPAID | PAID | OVERDUE"
    }

    ACTIVITIES_LOGS {
        int id PK
        int student_id FK
        int user_id FK
        string activity_type "CALL | ZALO | TEST_APPT | DEMO_CLASS | NOTE"
        text content
        datetime created_at
    }

    TICKETS_CSAT {
        int id PK
        int student_id FK
        int assignee_id FK
        string category "MAKEUP | RESERVE | TRANSFER | COMPLAINT"
        string priority "P1 | P2 | P3 | P4"
        datetime sla_deadline
        string status "OPEN | IN_PROGRESS | RESOLVED | CLOSED"
        int csat_score "1-5 sao"
    }

    SLA_VIOLATIONS {
        int id PK
        int user_id FK
        int lead_id FK
        datetime violated_at
        string reason "TIMEOUT_15M"
    }

    AUDIT_LOGS {
        int id PK
        int user_id FK
        string action "EXPORT_EXCEL | MASS_TRANSFER | SOFT_DELETE"
        string target_entity
        json details
        datetime created_at
    }

    AI_INSIGHTS_LOGS {
        int id PK
        string entity_type "LEAD | STUDENT | ENROLLMENT | ACTIVITY | TICKET | CAMPAIGN"
        int entity_id
        string feature_type "LEAD_SCORE | CALL_SUMMARY | STUDY_PATH | DROPOUT_RISK | SENTIMENT | FORECAST"
        float score "0-100 hoặc -1 đến 1"
        string label "HOT | NEGATIVE | HIGH_RISK | ANOMALY"
        text summary_text "Nội dung tóm tắt hoặc gợi ý từ AI"
        json raw_payload "Dữ liệu chi tiết đề xuất lộ trình / từ khóa"
        datetime created_at
    }

    AI_ALERTS {
        int id PK
        int insight_id FK
        int target_user_id FK
        string alert_type "BOTTLENECK | DISCOUNT_ANOMALY | DROPOUT_EARLY | OVERDUE_RISK | CPL_SPIKE"
        string severity "INFO | WARNING | CRITICAL"
        text message "Nội dung cảnh báo kèm hành động khuyến nghị"
        boolean is_resolved
        datetime created_at
    }
```

---

## 12. MA TRẬN PHÂN QUYỀN (RBAC) & DANH MỤC API CỐT LÕI

### 12.1. Ma trận Phân quyền Truy cập (Role-Based Access Control Matrix)

| Phân hệ / Hành động | Marketing (`MKT`) | Tư vấn viên (`EC`) | Học vụ & CSKH (`ACA`) | Quản lý (`MGR`) |
| :--- | :---: | :---: | :---: | :---: |
| Quản lý Chiến dịch UTM & Import Lead | ✅ Full | ❌ | ❌ | ✅ Full |
| Xem danh sách Lead / Học viên | Chỉ xem thống kê | 🔒 Chỉ xem của mình *(Che SĐT)* | ✅ Xem học viên đang học | ✅ Xem toàn bộ *(Hiện SĐT)* |
| Chuyển đổi Lead (`Convert`) & Kéo Kanban | ❌ | ✅ Của mình | ❌ | ✅ Toàn bộ |
| Nhập điểm Test đầu vào & Xếp lớp | ❌ | 👁️ Chỉ xem | ✅ Full | ✅ Full |
| Tính học phí CPQ & Duyệt ưu đãi $\le 10\%$ | ❌ | ✅ Tự duyệt | ❌ | ✅ Full |
| Phê duyệt Ưu đãi $> 10\%$ & Mass Transfer | ❌ | ❌ | ❌ | ✅ Độc quyền |
| Xuất file Excel danh sách Phụ huynh | ❌ | 🚫 **Khóa cứng** | ❌ | ✅ Có ghi Audit Log |
| Xử lý Ticket Học vụ & Xem CSAT | ❌ | 👁️ Chỉ xem | ✅ Full | ✅ Full + Nhận P1 |

### 12.2. Danh mục RESTful API Endpoints Chính (Dành cho Lập trình Backend)

| Nhóm Module | Method & Endpoint | Mô tả Chức năng |
| :--- | :--- | :--- |
| **Auth & RBAC** | `POST /api/auth/login` | Đăng nhập, cấp JWT Token chứa `user_id` và danh sách `roles`. |
| **Lead & SLA** | `POST /api/leads/webhook` | Nhận Lead từ Form/FB Ads, check trùng SĐT, chia Round-Robin & đặt SLA 15p. |
| **Lead & SLA** | `POST /api/leads/:id/convert` | Chuyển đổi 1 chạm sinh `Household_Parent` + `Student` + `Enrollment`. |
| **Pipeline** | `PATCH /api/enrollments/:id/stage` | Kéo thẻ Kanban sang bước mới (có kiểm tra *Stage Gate* điểm Test / Cọc). |
| **Tuition CPQ** | `POST /api/enrollments/:id/tuition` | Tính học phí, kiểm tra ngưỡng ưu đãi $>10\%$ để tự duyệt hoặc khóa chờ Manager. |
| **Tuition CPQ** | `PATCH /api/enrollments/:id/approve` | Quản lý bấm Phê duyệt / Từ chối mức ưu đãi đặc biệt. |
| **Ticket & CSAT** | `POST /api/tickets/:id/csat` | Phụ huynh gửi điểm CSAT (1–5 sao); tự động sinh Ticket P1 nếu $\le 2\text{ sao}$. |
| **Analytics** | `GET /api/dashboard/admissions` | Trả về số liệu Phễu chuyển đổi, Weighted Forecast, CPL và Tỷ lệ tái tục. |

---

## 13. BỘ KỊCH BẢN KIỂM THỬ NGHIỆM THU CỐT LÕI (UAT TEST CASES)

| Mã TC | Kịch bản kiểm thử (Test Scenario) | Dữ liệu đầu vào (Input) | Kết quả kỳ vọng (Expected Result) |
| :---: | :--- | :--- | :--- |
| **TC-01** | **Thu hồi Lead tự động khi quá SLA 15 phút** | Lead #101 gán cho `EC1` lúc 09:00; đến 09:16 không có log gọi. | Hệ thống tự chuyển `owner_id` sang `EC2`, ghi 1 vi phạm SLA cho `EC1` và gửi thông báo cho cả 2. |
| **TC-02** | **Chặn kéo phễu Kanban thiếu điểm Test (Stage Gate)** | `EC1` kéo hồ sơ từ `Đã hẹn Test` sang `Đã có kết quả Test` khi `placement_test_score = null`. | Hệ thống chặn thao tác kéo thả và hiện cảnh báo: *"Chưa có điểm Test đầu vào từ Học vụ"*. |
| **TC-03** | **Khóa xuất PDF khi Ưu đãi vượt quyền 10%** | `EC1` nhập `discount_percent = 15%` cho khóa IELTS 24 triệu. | Nút `[Xuất PDF]` bị vô hiệu hóa; trạng thái chuyển `PENDING_APPROVAL` và gửi thông báo cho `Manager`. |
| **TC-04** | **Kiểm tra Che SĐT (Data Masking) & Khóa Export** | Đăng nhập bằng tài khoản `EC1`, mở Hồ sơ Học viên 360. | SĐT hiển thị `0903***689`; không có nút Xuất Excel; gọi API Export trực tiếp trả về mã lỗi `403 Forbidden`. |
| **TC-05** | **Tự động mở Ticket P1 khi CSAT $\le 2$ sao** | Phụ huynh chấm `csat_score = 2` cho Ticket học bù vừa đóng. | Hệ thống tự động tạo ngay 1 Ticket mới có `priority = P1`, `assignee = Manager` và `sla_deadline = Now + 2h`. |
| **TC-06** | **Tự động tạo Cơ hội Tái tục (Renewal)** | Học viên có `end_date = Today + 21 ngày`. | Cron Job tự động sinh 1 bản ghi `Enrollment` mới gắn nhãn `[Tái tục]` trên bảng Kanban của EC phụ trách. |
| **TC-07** | **Kiểm tra Che dữ liệu cá nhân (AI PII Masking)** | Gọi `POST /api/ai/activities/:id/summarize` với nội dung chat có SĐT `0903123689` và email phụ huynh. | Payload gửi sang LLM đã được ẩn/mã hóa (`[PHONE_MASKED]`, `[EMAIL_MASKED]`); kết quả tóm tắt lưu vào `AI_INSIGHTS_LOGS` hợp lệ. |
| **TC-08** | **Kiểm tra Cơ chế Dự phòng khi AI gián đoạn (Fallback)** | Giả lập dịch vụ AI timeout $> 5\text{ giây}$ khi có Lead mới đổ về từ Webhook. | Hệ thống không bị treo; tự động quay về chia Lead theo Round-Robin chuẩn và ghi log cảnh báo kỹ thuật. |


---

## 14. TÍCH HỢP TRÍ TUỆ NHÂN TẠO (AI-POWERED FEATURES CHO EduCRM)

Nhằm nâng cao tỷ lệ chuyển đổi tuyển sinh (*Conversion Rate*), giảm tải thao tác nhập liệu cho Tư vấn viên (EC) và phát hiện sớm nguy cơ rơi rớt học viên, hệ thống **EduCRM** tích hợp **10 tính năng AI** (gồm tác nghiệp, phân tích và cảnh báo chủ động) bám sát trực tiếp 5 nghiệp vụ cốt lõi:

### 14.1. Danh mục Yêu cầu Chức năng AI (AI Functional Requirements)

| Mã FR-AI | Tên Tính năng AI | Gắn với Nghiệp vụ | Cơ chế Hoạt động (Input $\rightarrow$ AI Processing $\rightarrow$ Output) | Giá trị Kinh doanh |
| :---: | :--- | :--- | :--- | :--- |
| **FR-AI-01** | **AI Chấm điểm Lead & Gợi ý Chia Lead Thông minh** *(Predictive Lead Scoring)* | Nghiệp vụ 1 *(Lead & SLA)* | **Input:** Nguồn `UTM`, độ tuổi học viên, khung giờ đăng ký, lịch sử chốt đơn quá khứ.<br>**Output:** Tính điểm tiềm năng `lead_score` (0–100) kèm nhãn (*Hot / Warm / Cold*) và gợi ý ưu tiên chia cho EC có tỷ lệ chốt cao nhất ở phân khúc tương ứng. | Tăng tốc độ xử lý Lead nóng, tối ưu tỷ lệ chốt của từng EC. |
| **FR-AI-02** | **AI Tóm tắt Cuộc gọi/Chat & Trợ lý Tư vấn** *(Sales Copilot)* | Nghiệp vụ 2 *(Tư vấn & Pipeline)* | **Input:** File ghi âm cuộc gọi VoIP hoặc lịch sử chat Zalo.<br>**Output:** Tự động chuyển giọng nói thành văn bản (*Speech-to-Text*), tóm tắt 3–5 gạch đầu dòng (*Nhu cầu, Ngân sách, Rào cản*) lưu vào `ACTIVITIES_LOGS` và gợi ý **Hành động tiếp theo (Next Best Action)**. | Giảm 70% thời gian ghi chú thủ công của EC; Quản lý dễ dàng kiểm soát chất lượng tư vấn. |
| **FR-AI-03** | **AI Gợi ý Lộ trình Học tập Cá nhân hóa** *(Study Path Recommender)* | Nghiệp vụ 2 & 3 *(Test đầu vào & CPQ)* | **Input:** `placement_test_score`, độ tuổi, mục tiêu đầu ra (VD: IELTS 6.5) và danh mục `COURSES`.<br>**Output:** Đề xuất Combo khóa học phù hợp nhất, dự kiến thời gian đạt mục tiêu và tự động soạn mẫu tin nhắn/email tư vấn lộ trình gửi Phụ huynh. | Tăng tính chuyên nghiệp khi tư vấn, thúc đẩy bán chéo Combo (*Up-sell*). |
| **FR-AI-04** | **AI Dự báo Bỏ học & Phân tích Cảm xúc** *(Dropout Risk & Sentiment Analysis)* | Nghiệp vụ 4 & 5 *(CSAT & Giữ chân)* | **Input:** Tần suất nghỉ học, điểm giữa kỳ, trạng thái công nợ, nội dung `TICKETS_CSAT` và nhận xét khảo sát.<br>**Output:** Phân tích sắc thái cảm xúc (*Positive / Neutral / Negative*), tính điểm `dropout_risk_score` (0–100%) và tự động kích hoạt cảnh báo sớm trước khi học viên thực sự nghỉ học. | Phát hiện sớm nguy cơ bỏ học ngay cả khi chưa vi phạm luật cứng ($\ge 2$ buổi nghỉ), tăng tỷ lệ tái tục (*LTV*). |
| **FR-AI-05** | **AI Chatbot Tuyển sinh 24/7 & Đặt lịch Test Tự động** | Nghiệp vụ 1 & 2 *(Ngoài giờ hành chính)* | **Input:** Tin nhắn phụ huynh trên Web / Zalo OA (đặc biệt khung giờ 21:00 – 08:00).<br>**Output:** Trả lời tự động theo kho tri thức (*RAG*) về khóa học, học phí tham khảo, lịch khai giảng; thu thập SĐT tạo `Lead` và tự động đặt lịch hẹn Test đầu vào. | Phản hồi phụ huynh trong $< 5\text{ giây}$ 24/7, không để rơi rớt Lead ngoài giờ làm việc. |
| **FR-AI-06** | **AI Phân tích Cảnh báo Phễu & Bất thường Vận hành** *(Anomaly & Bottleneck Alerts)* | Nghiệp vụ 2 & 5 *(Giám sát vận hành)* | **Input:** Tốc độ dịch chuyển Kanban, tỷ lệ vi phạm SLA 15p, hiệu suất từng chiến dịch `UTM`.<br>**Output:** Tự động phát hiện và gửi cảnh báo Đỏ khi: (1) Tỷ lệ rớt ở 1 bước phễu tăng đột biến, (2) Chiến dịch Ads đổ nhiều Lead rác/trùng SĐT, (3) Hồ sơ nằm im (*Deal Rotting*) có dấu hiệu sắp mất khách. | Giúp Quản lý và Marketing can thiệp kịp thời thay vì đợi báo cáo cuối tháng. |
| **FR-AI-07** | **AI Phát hiện Bất thường Ưu đãi & Cảnh báo Công nợ** *(Fraud & Payment Risk)* | Nghiệp vụ 3 *(CPQ & Đóng phí)* | **Input:** Lịch sử áp dụng `discount_percent` theo từng EC, lịch sử thanh toán `INSTALLMENTS_PAYMENTS`.<br>**Output:** Cảnh báo nếu 1 EC thường xuyên áp mức giảm sát trần $10\%$ (dấu hiệu lách duyệt Quản lý) và dự báo sớm các đợt đóng phí có nguy cơ quá hạn để nhắc nợ chủ động. | Chống thất thoát doanh thu, kiểm soát chặt chẽ chính sách học bổng và dòng tiền. |
| **FR-AI-08** | **AI Dự báo Doanh thu Động & Phân tích Win-Loss** *(Dynamic Forecast)* | Nghiệp vụ 2 & Dashboard *(Analytics)* | **Input:** Lịch sử chuyển đổi từng bước, điểm `lead_score`, ghi chú lý do `Lost`.<br>**Output:** Tính xác suất chốt thực tế cho từng `Enrollment` (nâng cấp từ xác suất cố định của *Weighted Forecast*) và tự động gom nhóm nguyên nhân mất khách (Học phí, Lịch học, Đối thủ) thành báo cáo trực quan. | Dự báo doanh thu sát thực tế hơn; cung cấp dữ liệu chuẩn để điều chỉnh chính sách giá/lịch học. |
| **FR-AI-09** | **AI Phân loại Ticket Tự động & Gợi ý Xử lý** *(Ticket Auto-Triage)* | Nghiệp vụ 4 *(Ticketing SLA)* | **Input:** Nội dung phản ánh/yêu cầu của phụ huynh qua Zalo/Email/Form.<br>**Output:** Tự động phân loại (`MAKEUP / RESERVE / TRANSFER / COMPLAINT`), đề xuất mức ưu tiên `P1–P4` theo độ khẩn cấp và soạn sẵn mẫu phản hồi cho nhân viên Học vụ/CSKH. | Rút ngắn thời gian phản hồi đầu tiên (*FRT*), đảm bảo không bỏ sót khiếu nại khẩn cấp. |
| **FR-AI-10** | **Trợ lý AI Hỏi-Đáp Dữ liệu cho Quản lý** *(AI BI Copilot)* | Dashboard *(Báo cáo Điều hành)* | **Input:** Câu hỏi bằng tiếng Việt tự nhiên từ Quản lý (VD: *"Tuần này nguồn nào có CAC thấp nhất? EC nào đang tồn nhiều Deal Rotting?"*).<br>**Output:** Tự động truy vấn dữ liệu tổng hợp, xuất biểu đồ và tóm tắt nhận định điều hành tức thì. | Ra quyết định nhanh dựa trên dữ liệu mà không cần chờ xuất file Excel thủ công. |

### 14.2. Ma trận AI Hỗ trợ Theo Từng Vai trò (AI Role-Based Assistance)

| Vai trò | Hoạt động Tác nghiệp AI Hỗ trợ | Phân tích & Cảnh báo AI Gửi Chủ động |
| :--- | :--- | :--- |
| **Marketing (`MKT`)** | Gợi ý phân khúc khách hàng tiềm năng, phân tích từ khóa rào cản mua hàng. | Cảnh báo chiến dịch `UTM` có CPL tăng bất thường hoặc tỷ lệ Lead rác/trùng cao. |
| **Tư vấn viên (`EC`)** | Tóm tắt cuộc gọi/chat tự động, gợi ý lộ trình khóa học, soạn tin nhắn tư vấn, Chatbot trực đêm 24/7. | Cảnh báo Lead nóng cần gọi ngay, nhắc nhở hồ sơ *Deal Rotting* và gợi ý hành động chốt tiếp theo. |
| **Học vụ & CSKH (`ACA`)** | Tự động phân loại Ticket, gán độ ưu tiên `P1–P4` và gợi ý câu trả lời mẫu cho phụ huynh. | Cảnh báo sớm học viên có `dropout_risk_score` cao, phát hiện cảm xúc tiêu cực (*Negative Sentiment*) trước khi thành khiếu nại. |
| **Quản lý (`MGR`)** | Trợ lý hỏi-đáp dữ liệu (AI BI Copilot), tóm tắt lý do Win-Loss hàng tuần. | Cảnh báo tắc nghẽn phễu tuyển sinh, cảnh báo EC lách ngưỡng ưu đãi $\le 10\%$, cảnh báo nguy cơ nợ quá hạn và Ticket P1 khẩn cấp. |

### 14.3. Mở rộng Cơ sở dữ liệu cho AI (AI Data Extensions)

Để lưu trữ kết quả phân tích và hệ thống cảnh báo chủ động mà không làm phình to các bảng nghiệp vụ lõi, hệ thống bổ sung 2 bảng **`AI_INSIGHTS_LOGS`** và **`AI_ALERTS`**:

```mermaid
erDiagram
    LEADS ||--o{ AI_INSIGHTS_LOGS : "scored by"
    STUDENTS ||--o{ AI_INSIGHTS_LOGS : "analyzed for risk/path"
    ACTIVITIES_LOGS ||--o| AI_INSIGHTS_LOGS : "summarized by"
    TICKETS_CSAT ||--o| AI_INSIGHTS_LOGS : "sentiment analyzed"
    USERS ||--o{ AI_ALERTS : "receives"
    AI_INSIGHTS_LOGS ||--o{ AI_ALERTS : "triggers"

    AI_INSIGHTS_LOGS {
        int id PK
        string entity_type "LEAD | STUDENT | ENROLLMENT | ACTIVITY | TICKET | CAMPAIGN"
        int entity_id
        string feature_type "LEAD_SCORE | CALL_SUMMARY | STUDY_PATH | DROPOUT_RISK | SENTIMENT | FORECAST"
        float score "0-100 hoặc -1 đến 1"
        string label "HOT | NEGATIVE | HIGH_RISK | ANOMALY"
        text summary_text "Nội dung tóm tắt hoặc gợi ý từ AI"
        json raw_payload "Dữ liệu chi tiết đề xuất lộ trình / từ khóa"
        datetime created_at
    }

    AI_ALERTS {
        int id PK
        int insight_id FK
        int target_user_id FK
        string alert_type "BOTTLENECK | DISCOUNT_ANOMALY | DROPOUT_EARLY | OVERDUE_RISK | CPL_SPIKE"
        string severity "INFO | WARNING | CRITICAL"
        text message "Nội dung cảnh báo kèm hành động khuyến nghị"
        boolean is_resolved
        datetime created_at
    }
```

### 14.4. Danh mục AI API Endpoints Bổ sung

| Nhóm Module | Method & Endpoint | Mô tả Chức năng |
| :--- | :--- | :--- |
| **AI Scoring** | `POST /api/ai/leads/:id/score` | Chấm điểm tiềm năng Lead và trả về gợi ý EC phù hợp. |
| **AI Copilot** | `POST /api/ai/activities/:id/summarize` | Tóm tắt nội dung cuộc gọi/chat và gợi ý kịch bản tư vấn bước tiếp theo. |
| **AI Recommender** | `POST /api/ai/students/:id/recommend-path` | Đề xuất Combo khóa học cá nhân hóa dựa trên điểm Test đầu vào. |
| **AI Retention** | `GET /api/ai/students/:id/dropout-risk` | Trả về chỉ số nguy cơ bỏ học (`dropout_risk_score`) và các yếu tố cảnh báo chính. |
| **AI Chatbot** | `POST /api/ai/chatbot/message` | Tiếp nhận câu hỏi từ Web/Zalo OA, truy xuất tri thức (*RAG*) và tạo Lead/Lịch Test tự động. |
| **AI Ticketing** | `POST /api/ai/tickets/triage` | Tự động phân loại Ticket, đề xuất mức `P1–P4` và gợi ý phản hồi mẫu. |
| **AI Alerts** | `GET /api/ai/alerts` | Lấy danh sách cảnh báo bất thường chủ động (phễu, ưu đãi, công nợ, CPL) theo quyền người dùng. |
| **AI BI Copilot** | `POST /api/ai/analytics/ask` | Tiếp nhận câu hỏi tiếng Việt của Quản lý, trả về số liệu phân tích & nhận định Win-Loss / Forecast. |

### 14.5. Quy tắc Quản trị & An toàn AI (AI Guardrails & NFR)

- **Bảo vệ Dữ liệu Cá nhân (PII Masking):** Trước khi gửi văn bản/hội thoại sang API mô hình ngôn ngữ bên thứ ba (LLM), hệ thống bắt buộc ẩn/mã hóa số điện thoại, email và tên thật của phụ huynh/học viên.
- **Con người kiểm soát quyết định (Human-in-the-Loop):** AI chỉ đóng vai trò *gợi ý* (chấm điểm, soạn tin nhắn, đề xuất lộ trình). Mọi quyết định quan trọng như **Phê duyệt ưu đãi $> 10\%$**, **Chốt ghi danh**, hoặc **Đóng Ticket khiếu nại P1** vẫn bắt buộc do nhân sự có thẩm quyền thực hiện.
- **Cơ chế Dự phòng (Graceful Fallback):** Nếu dịch vụ AI gặp sự cố hoặc quá thời gian phản hồi ($> 5\text{ giây}$), hệ thống tự động quay về luồng nghiệp vụ chuẩn (chia Lead Round-Robin, cảnh báo bỏ học theo luật cứng $\ge 2$ buổi nghỉ) để không làm gián đoạn vận hành.


---

## 15. MA TRẬN TRUY VẾT YÊU CẦU (REQUIREMENTS TRACEABILITY MATRIX – RTM)

| Nghiệp vụ Cốt lõi | Yêu cầu Chức năng (FR & FR-AI) | Use Case liên quan | Kịch bản Kiểm thử (UAT) |
| :--- | :--- | :--- | :--- |
| **NV-01:** Thu hút Lead, Round-Robin & SLA 15p | `FR-EDU-01`, `FR-EDU-02`, `FR-AI-01`, `FR-AI-05` | `UC-01`, `UC-02` | `TC-01`, `TC-08` |
| **NV-02:** Phễu Kanban, Test Đầu vào & Học thử | `FR-EDU-03`, `FR-EDU-04`, `FR-EDU-05`, `FR-AI-02`, `FR-AI-06` | `UC-03`, `UC-04`, `UC-05` | `TC-02`, `TC-07` |
| **NV-03:** Tính Học phí CPQ, Duyệt Ưu đãi & Đóng phí | `FR-EDU-06`, `FR-EDU-07`, `FR-AI-03`, `FR-AI-07` | `UC-06`, `UC-07`, `UC-08` | `TC-03` |
| **NV-04:** Ticketing Học vụ (SLA) & CSAT Closed-Loop | `FR-EDU-08`, `FR-EDU-09`, `FR-AI-09` | `UC-09` | `TC-05` |
| **NV-05:** Cảnh báo Bỏ học, Tái tục & Bảo mật/Báo cáo | `FR-EDU-10`, `FR-EDU-11`, `FR-EDU-12`, `FR-AI-04`, `FR-AI-08`, `FR-AI-10` | `UC-10`, `UC-11` | `TC-04`, `TC-06` |
