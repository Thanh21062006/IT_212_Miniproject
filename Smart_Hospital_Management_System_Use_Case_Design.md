# TÀI LIỆU THIẾT KẾ USE CASE HỆ THỐNG QUẢN LÝ BỆNH VIỆN ĐA KHOA (SMART HOSPITAL MANAGEMENT SYSTEM - SHMS)

---

Tài liệu này trình bày thiết kế Use Case chi tiết cho hệ thống **Smart Hospital Management System (SHMS)**. Thiết kế được cấu trúc phân rã theo các tác nhân (Actors) và phân hệ nghiệp vụ (Modules) nhằm đảm bảo tính toàn vẹn của luồng vận hành y tế trong bệnh viện đa khoa.

## 1. Danh sách các Actors (Tác nhân) của hệ thống
Hệ thống bao gồm 9 Actors tương tác trực tiếp hoặc gián tiếp:
1. **Patient (Bệnh nhân):** Đối tượng sử dụng dịch vụ y tế ngoại trú/nội trú.
2. **Receptionist (Nhân viên Tiếp đón):** Thực hiện tiếp tiếp nhận bệnh nhân tại sảnh chính.
3. **Doctor (Bác sĩ):** Đội ngũ y tế thực hiện khám, chỉ định cận lâm sàng, y lệnh nội trú, kê đơn thuốc.
4. **Nurse (Điều dưỡng):** Thực hiện đo sinh hiệu, phân bổ buồng giường và chăm sóc theo y lệnh.
5. **Technician (Kỹ thuật viên Cận lâm sàng):** Kỹ thuật viên phòng Xét nghiệm, Siêu âm, Chẩn đoán hình ảnh.
6. **Pharmacist (Dược sĩ):** Dược sĩ quầy phát thuốc ngoại trú và dược sĩ quản lý kho dược.
7. **Cashier (Nhân viên Thu ngân):** Nhân viên thực hiện thu tiền dịch vụ, tạm ứng và quyết toán viện phí.
8. **System Administrator (Quản trị viên hệ thống):** Vận hành kỹ thuật hệ thống CNTT bệnh viện.
9. **Hospital Board (Ban Giám đốc):** Ban lãnh đạo bệnh viện sử dụng các báo cáo để đưa ra quyết định quản trị.

---

## 2. Phân nhóm Use Cases và Mô tả chi tiết theo từng Phân hệ (Modules)

### PHÂN HỆ 1: ĐĂNG KÝ KHÁM & TIẾP ĐÓN (RECEPTION & REGISTRATION)
Phân hệ chịu trách nhiệm đặt lịch hẹn trước và tiếp nhận bệnh nhân trực tiếp tại bệnh viện để phân luồng vào phòng khám.

#### Danh sách Use Cases:
- **UC-01: Đăng ký khám trực tuyến (Register Appointment Online)**
  - *Mô tả:* Bệnh nhân sử dụng ứng dụng di động/web để đặt lịch khám theo chuyên khoa, bác sĩ và khung giờ mong muốn.
  - *Tác nhân liên quan:* Patient.
- **UC-02: Xem thông tin lịch hẹn (View Appointment Details)**
  - *Mô tả:* Bệnh nhân tra cứu lịch hẹn đã đặt để phục vụ check-in.
  - *Tác nhân liên quan:* Patient.
- **UC-05: Tiếp nhận bệnh nhân tại quầy (Receive Patient at Front Desk)**
  - *Mô tả:* Nhân viên tiếp đón thực hiện tìm kiếm hồ sơ cũ hoặc tạo hồ sơ hành chính mới cho bệnh nhân, quét mã CCCD/BHYT.
  - *Tác nhân liên quan:* Receptionist.
- **UC-06: Xác thực thông tin thẻ BHYT (Verify Insurance Card)**
  - *Mô tả:* Hệ thống kết nối cổng thông tin BHXH để kiểm tra thời hạn và thông tin thẻ bảo hiểm y tế.
  - *Tác nhân liên quan:* Receptionist.
- **UC-07: Phân phòng & Cấp số thứ tự khám (Assign Clinic & Issue Queue Number)**
  - *Mô tả:* Hệ thống tự động phân phòng khám chuyên khoa dựa trên triệu chứng và cấp phiếu số thứ tự khám theo thuật toán ưu tiên.
  - *Tác nhân liên quan:* Receptionist.

#### Xác định các quan hệ (Relationships):
- **Association:**
  - Patient → UC-01, UC-02
  - Receptionist → UC-05, UC-07
- **Include:**
  - UC-05 **includes** UC-06 *(Tiếp nhận tại quầy bắt buộc phải thực hiện xác thực BHYT đối với bệnh nhân khám diện bảo hiểm).*
- **Extend:** Không có.

#### Sơ đồ Use Case phân hệ 1 (Use Case Diagram):
```mermaid
graph LR
    Patient["👤 Bệnh nhân"]
    Receptionist["👤 Nhân viên Tiếp đón"]

    subgraph "1. Phân hệ Đăng ký & Tiếp đón"
        UC01(["UC-01: Đăng ký khám trực tuyến"])
        UC02(["UC-02: Xem thông tin lịch hẹn"])
        UC05(["UC-05: Tiếp nhận bệnh nhân tại quầy"])
        UC06(["UC-06: Xác thực thông tin thẻ BHYT"])
        UC07(["UC-07: Phân phòng & Cấp số thứ tự"])
    end

    Patient --> UC01
    Patient --> UC02

    Receptionist --> UC05
    Receptionist --> UC07

    UC05 -.->|"<<include>>"| UC06
```

---

### PHÂN HỆ 2: KHÁM BỆNH NGOẠI TRÚ (OUTPATIENT DEPARTMENT - OPD)
Phân hệ xử lý toàn bộ quy trình khám lâm sàng của Bác sĩ đối với các ca bệnh khám trong ngày.

#### Danh sách Use Cases:
- **UC-08: Khám bệnh lâm sàng (Perform Clinical Examination)**
  - *Mô tả:* Bác sĩ khám, hỏi bệnh sử, triệu chứng lâm sàng và ghi nhận chẩn đoán theo mã bệnh ICD-10.
  - *Tác nhân liên quan:* Doctor.
- **UC-09: Chỉ định cận lâm sàng (Order Lab & Imaging Tests)**
  - *Mô tả:* Bác sĩ chỉ định các xét nghiệm sinh hóa, huyết học hoặc dịch vụ chẩn đoán hình ảnh.
  - *Tác nhân liên quan:* Doctor.
- **UC-10: Kê đơn thuốc điện tử (Create E-Prescription)**
  - *Mô tả:* Bác sĩ lựa chọn dược phẩm từ danh mục kho để lập đơn thuốc điện tử.
  - *Tác nhân liên quan:* Doctor.
- **UC-11: Cảnh báo tương tác thuốc (Check Drug Interactions)**
  - *Mô tả:* Hệ thống tự động phân tích và đưa ra cảnh báo nếu phát hiện tương tác giữa các thuốc trong đơn.
  - *Tác nhân liên quan:* Doctor.
- **UC-12: Chỉ định nhập viện (Order Admission)**
  - *Mô tả:* Bác sĩ ra y lệnh yêu cầu chuyển bệnh nhân ngoại trú sang điều trị nội trú tại bệnh viện.
  - *Tác nhân liên quan:* Doctor.
- **UC-13: Chỉ định chuyển viện (Order Referral / Transfer)**
  - *Mô tả:* Bác sĩ hoàn tất thủ tục chuyển tuyến bảo hiểm lên tuyến trên hoặc sang đơn vị khác.
  - *Tác nhân liên quan:* Doctor.
- **UC-17: Đo sinh hiệu ngoại trú (Measure Outpatient Vital Signs)**
  - *Mô tả:* Điều dưỡng đo huyết áp, mạch, nhiệt độ, chiều cao cân nặng để ghi nhận vào hệ thống.
  - *Tác nhân liên quan:* Nurse.
- **UC-18: Quản lý hàng đợi phòng khám (Manage Clinic Queue)**
  - *Mô tả:* Điều dưỡng điều phối số thứ tự hiển thị trên màn hình phòng khám, ưu tiên đối tượng đặc biệt.
  - *Tác nhân liên quan:* Nurse.

#### Xác định các quan hệ (Relationships):
- **Association:**
  - Doctor → UC-08, UC-09, UC-10, UC-12, UC-13
  - Nurse → UC-17, UC-18
- **Include:**
  - UC-10 **includes** UC-11 *(Khi bác sĩ ký duyệt kê đơn thuốc điện tử, hệ thống luôn tự động chạy tính năng kiểm tra tương tác thuốc để cảnh báo).*
- **Extend:**
  - UC-08 **extends** UC-12 *(Bác sĩ chỉ ra chỉ định nhập viện khi kết quả khám lâm sàng phát hiện dấu hiệu bệnh nhân cần nằm viện điều trị).*
  - UC-08 **extends** UC-13 *(Bác sĩ chỉ ra chỉ định chuyển viện khi bệnh cảnh nằm ngoài khả năng chuyên môn kỹ thuật của bệnh viện).*

#### Sơ đồ Use Case phân hệ 2 (Use Case Diagram):
```mermaid
graph LR
    Doctor["👤 Bác sĩ"]
    Nurse["👤 Điều dưỡng"]

    subgraph "2. Phân hệ Khám bệnh Ngoại trú"
        UC08(["UC-08: Khám bệnh lâm sàng"])
        UC09(["UC-09: Chỉ định cận lâm sàng"])
        UC10(["UC-10: Kê đơn thuốc điện tử"])
        UC11(["UC-11: Cảnh báo tương tác thuốc"])
        UC12(["UC-12: Chỉ định nhập viện"])
        UC13(["UC-13: Chỉ định chuyển viện"])
        UC17(["UC-17: Đo sinh hiệu ngoại trú"])
        UC18(["UC-18: Quản lý hàng đợi phòng khám"])
    end

    Doctor --> UC08
    Doctor --> UC09
    Doctor --> UC10

    Nurse --> UC17
    Nurse --> UC18

    UC10 -.->|"<<include>>"| UC11
    UC12 -.->|"<<extend>>"| UC08
    UC13 -.->|"<<extend>>"| UC08
```

---

### PHÂN HỆ 3: ĐIỀU TRỊ NỘI TRÚ (INPATIENT DEPARTMENT - IPD)
Phân hệ quản lý toàn bộ bệnh án và hoạt động chăm sóc điều trị đối với bệnh nhân nằm viện nội trú.

#### Danh sách Use Cases:
- **UC-14: Kê y lệnh điều trị nội trú hàng ngày (Order Inpatient Daily Treatment)**
  - *Mô tả:* Bác sĩ điều trị thiết lập y lệnh dùng thuốc, truyền dịch, chế độ ăn, theo dõi sinh hiệu định kỳ.
  - *Tác nhân liên quan:* Doctor.
- **UC-15: Sao chép nhanh y lệnh cũ (Clone Previous Treatment Orders)**
  - *Mô tả:* Bác sĩ nhân bản y lệnh từ ngày trước đó cho các trường hợp bệnh nhân ổn định.
  - *Tác nhân liên quan:* Doctor.
- **UC-16: Lập tóm tắt bệnh án xuất viện (Create Discharge Summary)**
  - *Mô tả:* Bác sĩ tổng hợp tóm tắt quá trình nằm viện và kê đơn thuốc xuất viện cho bệnh nhân.
  - *Tác nhân liên quan:* Doctor.
- **UC-19: Tiếp nhận & Xếp giường nội trú (Admit & Assign Inpatient Bed)**
  - *Mô tả:* Điều dưỡng kiểm tra y lệnh nhập viện, bố trí số buồng, số giường trống trên sơ đồ trực quan.
  - *Tác nhân liên quan:* Nurse.
- **UC-20: Cập nhật phiếu theo dõi chăm sóc hàng ngày (Update Daily Nursing Notes)**
  - *Mô tả:* Điều dưỡng ghi chép tình trạng sinh hiệu, diễn tiến bệnh lâm sàng của bệnh nhân trong ca trực.
  - *Tác nhân liên quan:* Nurse.
- **UC-21: Xác nhận thực hiện y lệnh y tế (Confirm Treatment Execution)**
  - *Mô tả:* Điều dưỡng xác nhận đã phát thuốc nội trú, tiêm thuốc, truyền dịch cho bệnh nhân trên hệ thống.
  - *Tác nhân liên quan:* Nurse.

#### Xác định các quan hệ (Relationships):
- **Association:**
  - Doctor → UC-14, UC-16
  - Nurse → UC-19, UC-20, UC-21
- **Include:** Không có.
- **Extend:**
  - UC-14 **extends** UC-15 *(Khi bác sĩ kê y lệnh hàng ngày, họ có tùy chọn sao chép nhanh từ y lệnh cũ để tiết kiệm thời gian gõ).*

#### Sơ đồ Use Case phân hệ 3 (Use Case Diagram):
```mermaid
graph LR
    Doctor["👤 Bác sĩ"]
    Nurse["👤 Điều dưỡng"]

    subgraph "3. Phân hệ Điều trị Nội trú"
        UC14(["UC-14: Kê y lệnh điều trị nội trú"])
        UC15(["UC-15: Sao chép nhanh y lệnh cũ"])
        UC16(["UC-16: Lập tóm tắt bệnh án xuất viện"])
        UC19(["UC-19: Tiếp nhận & Xếp giường nội trú"])
        UC20(["UC-20: Cập nhật phiếu theo dõi chăm sóc"])
        UC21(["UC-21: Xác nhận thực hiện y lệnh"])
    end

    Doctor --> UC14
    Doctor --> UC16

    Nurse --> UC19
    Nurse --> UC20
    Nurse --> UC21

    UC15 -.->|"<<extend>>"| UC14
```

---

### PHÂN HỆ 4: TÍCH HỢP CẬN LÂM SÀNG (LABORATORY & IMAGING - LIS/PACS)
Phân hệ xử lý tiếp nhận bệnh phẩm, vận hành thiết bị y tế và trả kết quả cận lâm sàng.

#### Danh sách Use Cases:
- **UC-03: Xem kết quả cận lâm sàng (View Diagnostic Results)**
  - *Mô tả:* Bệnh nhân tra cứu kết quả xét nghiệm máu, nước tiểu, ảnh chụp siêu âm, X-quang, MRI trực tuyến.
  - *Tác nhân liên quan:* Patient.
- **UC-22: Tiếp nhận mẫu bệnh phẩm / Bệnh nhân (Receive Specimens / Patients for Diagnosis)**
  - *Mô tả:* Kỹ thuật viên quét barcode ống nghiệm hoặc nhập số định danh để nhận thông tin chỉ định y khoa.
  - *Tác nhân liên quan:* Technician.
- **UC-23: Nhập & Phê duyệt kết quả xét nghiệm (Input & Approve Lab Results)**
  - *Mô tả:* Kỹ thuật viên đồng bộ dữ liệu từ máy xét nghiệm, kiểm định chỉ số bất thường và ký duyệt.
  - *Tác nhân liên quan:* Technician.
- **UC-24: Tải ảnh & Nhập kết luận chẩn đoán hình ảnh (Upload Images & Input Radiology Reports)**
  - *Mô tả:* Kỹ thuật viên truyền hình ảnh DICOM từ thiết bị chụp chiếu lên hệ thống PACS và nhập mô tả, kết luận chuyên môn.
  - *Tác nhân liên quan:* Technician.

#### Xác định các quan hệ (Relationships):
- **Association:**
  - Patient → UC-03
  - Technician → UC-22, UC-23, UC-24
- **Include / Extend:** Không có.

#### Sơ đồ Use Case phân hệ 4 (Use Case Diagram):
```mermaid
graph LR
    Patient["👤 Bệnh nhân"]
    Technician["👤 Kỹ thuật viên CLS"]

    subgraph "4. Phân hệ Tích hợp Cận lâm sàng"
        UC03(["UC-03: Xem kết quả cận lâm sàng"])
        UC22(["UC-22: Tiếp nhận mẫu bệnh phẩm/Bệnh nhân"])
        UC23(["UC-23: Nhập & Phê duyệt kết quả xét nghiệm"])
        UC24(["UC-24: Tải ảnh & Nhập kết luận CĐHA"])
    end

    Patient --> UC03
    Technician --> UC22
    Technician --> UC23
    Technician --> UC24
```

---

### PHÂN HỆ 5: QUẢN LÝ VIỆN PHÍ & THANH TOÁN (BILLING & INSURANCE)
Phân hệ quản lý toàn bộ dòng tài chính viện phí, bảo hiểm xã hội và xuất hóa đơn điện tử cho người bệnh.

#### Danh sách Use Cases:
- **UC-31: Thu phí khám bệnh ngoại trú (Collect Outpatient Fees)**
  - *Mô tả:* Tính toán viện phí cho lượt khám và dịch vụ cận lâm sàng ngoại trú, khấu trừ trực tiếp quyền lợi BHYT.
  - *Tác nhân liên quan:* Cashier.
- **UC-32: Thu tiền tạm ứng nội trú (Collect Inpatient Deposits)**
  - *Mô tả:* Quản lý thu chi các đợt tiền tạm ứng của bệnh nhân điều trị nội trú.
  - *Tác nhân liên quan:* Cashier.
- **UC-33: Tính toán & Quyết toán viện phí xuất viện (Calculate & Settle Final Inpatient Bills)**
  - *Mô tả:* Tổng hợp chi phí cả đợt nằm viện của bệnh nhân, áp trừ BHYT và hoàn trả/thu thêm phần tiền tạm ứng chênh lệch.
  - *Tác nhân liên quan:* Cashier.
- **UC-34: Xuất hóa đơn điện tử (Issue E-Invoice)**
  - *Mô tả:* Hệ thống kết xuất dữ liệu hóa đơn giá trị gia tăng điện tử và ký số gửi đến email của bệnh nhân.
  - *Tác nhân liên quan:* Cashier.
- **UC-35: Hủy giao dịch thanh toán (Cancel Payment Transaction)**
  - *Mô tả:* Hủy giao dịch thanh toán bị nhập sai lệch trên hệ thống với biên bản phê duyệt bắt buộc.
  - *Tác nhân liên quan:* Cashier.

#### Xác định các quan hệ (Relationships):
- **Association:**
  - Cashier → UC-31, UC-32, UC-33, UC-35
- **Include:**
  - UC-33 **includes** UC-34 *(Quy trình quyết toán viện phí xuất viện bắt buộc phải bao gồm bước xuất hóa đơn điện tử tài chính).*
- **Extend:** Không có.

#### Sơ đồ Use Case phân hệ 5 (Use Case Diagram):
```mermaid
graph LR
    Cashier["👤 Nhân viên Thu ngân"]

    subgraph "5. Phân hệ Quản lý Viện phí"
        UC31(["UC-31: Thu phí khám ngoại trú"])
        UC32(["UC-32: Thu tiền tạm ứng nội trú"])
        UC33(["UC-33: Tính toán & Quyết toán xuất viện"])
        UC34(["UC-34: Xuất hóa đơn điện tử"])
        UC35(["UC-35: Hủy giao dịch thanh toán"])
    end

    Cashier --> UC31
    Cashier --> UC32
    Cashier --> UC33
    Cashier --> UC35

    UC33 -.->|"<<include>>"| UC34
```

---

### PHÂN HỆ 6: QUẢN LÝ DƯỢC & KHO DƯỢC (PHARMACY & INVENTORY)
Phân hệ quản lý danh mục thuốc, vật tư y tế, quy trình xuất nhập tồn kho và cấp phát thuốc theo đơn.

#### Danh sách Use Cases:
- **UC-04: Xem đơn thuốc & Lịch sử khám (View E-Prescriptions & Medical History)**
  - *Mô tả:* Bệnh nhân tra cứu chi tiết thông tin đơn thuốc của mình trực tuyến để theo dõi cách sử dụng.
  - *Tác nhân liên quan:* Patient.
- **UC-25: Quản lý danh mục dược phẩm (Manage Drug Directory)**
  - *Mô tả:* Thiết lập danh mục thuốc hoạt chất, biệt dược, nước sản xuất, đơn vị tính và định vị kệ hàng.
  - *Tác nhân liên quan:* Pharmacist.
- **UC-26: Cấp phát thuốc ngoại trú (Dispense Outpatient Medicines)**
  - *Mô tả:* Nhận thông tin đơn thuốc đã thanh toán, soạn thuốc theo đúng liều lượng chỉ định và bàn giao cho bệnh nhân.
  - *Tác nhân liên quan:* Pharmacist.
- **UC-27: Cấp phát thuốc nội trú theo khoa (Dispense Inpatient Medicines by Ward)**
  - *Mô tả:* Xuất cấp thuốc định kỳ hàng ngày cho tủ thuốc trực tại các khoa điều trị nội trú.
  - *Tác nhân liên quan:* Pharmacist.
- **UC-28: Quản lý xuất/nhập/tồn kho dược (Manage Pharmacy Inventory)**
  - *Mô tả:* Thực hiện các phiếu nhập từ nhà thầu cung cấp, xuất kho lẻ phòng khám, chuyển kho nội bộ và lập báo cáo hao hụt.
  - *Tác nhân liên quan:* Pharmacist.
- **UC-29: Kiểm tra và cảnh báo hạn dùng (Verify Expiring & Low Stock Items)**
  - *Mô tả:* Hệ thống tự động phân tích lọc ra danh sách các loại thuốc cận hạn (dưới 6 tháng) hoặc chạm ngưỡng tối thiểu tồn kho để thông báo dược sĩ.
  - *Tác nhân liên quan:* Pharmacist.
- **UC-30: Liên thông dữ liệu Cổng Dược quốc gia (Sync with National Pharmacy Portal)**
  - *Mô tả:* Đồng bộ hóa và đẩy dữ liệu đơn thuốc, số lượng thuốc bán lên hệ thống Cổng Dược quốc gia của Bộ Y tế.
  - *Tác nhân liên quan:* Pharmacist.

#### Xác định các quan hệ (Relationships):
- **Association:**
  - Patient → UC-04
  - Pharmacist → UC-25, UC-26, UC-27, UC-28, UC-30
- **Include:** Không có.
- **Extend:**
  - UC-28 **extends** UC-29 *(Trong quá trình quản lý xuất nhập tồn kho dược, hệ thống tự động kiểm tra và mở rộng hiển thị tính năng cảnh báo thuốc cận hạn/hết tồn kho).*

#### Sơ đồ Use Case phân hệ 6 (Use Case Diagram):
```mermaid
graph LR
    Patient["👤 Bệnh nhân"]
    Pharmacist["👤 Dược sĩ"]

    subgraph "6. Phân hệ Quản lý Kho Dược"
        UC04(["UC-04: Xem đơn thuốc & Lịch sử khám"])
        UC25(["UC-25: Quản lý danh mục dược phẩm"])
        UC26(["UC-26: Cấp phát thuốc ngoại trú"])
        UC27(["UC-27: Cấp phát thuốc nội trú"])
        UC28(["UC-28: Quản lý xuất/nhập/tồn kho dược"])
        UC29(["UC-29: Kiểm tra & Cảnh báo hạn dùng"])
        UC30(["UC-30: Liên thông Cổng Dược quốc gia"])
    end

    Patient --> UC04
    Pharmacist --> UC25
    Pharmacist --> UC26
    Pharmacist --> UC27
    Pharmacist --> UC28
    Pharmacist --> UC30

    UC29 -.->|"<<extend>>"| UC28
```

---

### PHÂN HỆ 7: QUẢN TRỊ HỆ THỐNG & BÁO CÁO THỐNG KÊ (ADMINISTRATION & REPORTING)
Phân hệ xương sống quản trị vận hành công nghệ thông tin và kết xuất các dữ liệu phân tích kinh doanh, chuyên môn.

#### Danh sách Use Cases:
- **UC-36: Quản lý người dùng & Phân quyền (Manage Users & Access Control - RBAC)**
  - *Mô tả:* Tạo mới tài khoản nhân viên y tế, phân quyền chi tiết (Bác sĩ, điều dưỡng, dược sĩ, thu ngân) và quản lý nhóm quyền.
  - *Tác nhân liên quan:* System Administrator.
- **UC-37: Quản lý danh mục dùng chung (Manage Core Directories)**
  - *Mô tả:* Cập nhật bảng giá dịch vụ kỹ thuật, danh mục mã bệnh ICD, danh sách phòng chức năng.
  - *Tác nhân liên quan:* System Administrator.
- **UC-38: Sao lưu & Khôi phục dữ liệu (Backup & Disaster Recovery)**
  - *Mô tả:* Thiết lập cơ chế sao lưu tự động (incremental/full), phục hồi hệ thống khi xảy ra thảm họa phần cứng.
  - *Tác nhân liên quan:* System Administrator.
- **UC-39: Xem nhật ký hoạt động hệ thống (View Audit Logs)**
  - *Mô tả:* Tra cứu lịch sử truy cập, ghi chép hành vi sửa bệnh án điện tử, đơn thuốc và viện phí để phòng ngừa gian lận.
  - *Tác nhân liên quan:* System Administrator.
- **UC-40: Xem báo cáo doanh thu & Tài chính (View Financial & Revenue Reports)**
  - *Mô tả:* Ban giám đốc theo dõi doanh thu viện phí theo ngày, công nợ BHYT chưa đối soát, doanh số kho dược.
  - *Tác nhân liên quan:* Hospital Board.
- **UC-41: Xem báo cáo hiệu suất vận hành (View Operational Performance Reports)**
  - *Mô tả:* Ban giám đốc theo dõi công suất giường bệnh nội trú, thời gian chờ khám trung bình ngoại trú của bệnh nhân.
  - *Tác nhân liên quan:* Hospital Board.
- **UC-42: Xem báo cáo cơ cấu bệnh tật (View Disease Pattern Reports)**
  - *Mô tả:* Ban giám đốc theo dõi thống kê tần suất xuất hiện mã bệnh ICD-10 để điều chỉnh cơ cấu phân bổ nhân lực lâm sàng bệnh viện.
  - *Tác nhân liên quan:* Hospital Board.

#### Xác định các quan hệ (Relationships):
- **Association:**
  - System Administrator → UC-36, UC-37, UC-38, UC-39
  - Hospital Board → UC-40, UC-41, UC-42
- **Include / Extend:** Không có.

#### Sơ đồ Use Case phân hệ 7 (Use Case Diagram):
```mermaid
graph LR
    Admin["👤 Quản trị viên"]
    Board["👤 Ban Giám đốc"]

    subgraph "7. Phân hệ Quản trị & Báo cáo"
        UC36(["UC-36: Quản lý người dùng & Phân quyền"])
        UC37(["UC-37: Quản lý danh mục dùng chung"])
        UC38(["UC-38: Sao lưu & Khôi phục dữ liệu"])
        UC39(["UC-39: Xem nhật ký hệ thống"])
        UC40(["UC-40: Xem báo cáo doanh thu tài chính"])
        UC41(["UC-41: Xem báo cáo hiệu suất vận hành"])
        UC42(["UC-42: Xem báo cáo cơ cấu bệnh tật"])
    end

    Admin --> UC36
    Admin --> UC37
    Admin --> UC38
    Admin --> UC39

    Board --> UC40
    Board --> UC41
    Board --> UC42

---

### PHÂN HỆ 8: THÔNG BÁO TỰ ĐỘNG (AUTOMATED NOTIFICATION)
Phân hệ tự động gửi tin nhắn báo động, thông báo thông tin đến bệnh nhân và nhân viên y tế.

#### Danh sách Use Cases:
- **UC-43: Gửi thông báo đa kênh tự động (Send Automated Multi-channel Notifications)**
  - *Mô tả:* Hệ thống tự động kích hoạt gửi SMS, Email hoặc Push Notification trên ứng dụng khi có lịch hẹn, hóa đơn, kết quả xét nghiệm.
  - *Tác nhân liên quan:* Patient, Staff.
- **UC-44: Cấu hình mẫu và kênh thông báo (Configure Notification Templates & Channels)**
  - *Mô tả:* Quản trị viên thiết lập mẫu tin nhắn gửi cho bệnh nhân/nhân viên và lựa chọn kênh gửi ưu tiên.
  - *Tác nhân liên quan:* System Administrator.

#### Xác định các quan hệ (Relationships):
- **Association:**
  - Patient --> UC-43
  - Staff --> UC-43
  - System Administrator --> UC-44
- **Include / Extend:** Không có.

#### Sơ đồ Use Case phân hệ 8 (Use Case Diagram):
```mermaid
graph LR
    Patient["👤 Bệnh nhân"]
    Staff["👤 Nhân viên Y tế"]
    Admin["👤 Quản trị viên"]

    subgraph "8. Phân hệ Thông báo tự động"
        UC43(["UC-43: Gửi thông báo đa kênh"])
        UC44(["UC-44: Cấu hình mẫu & kênh thông báo"])
    end

    Patient --> UC43
    Staff --> UC43
    Admin --> UC44
```

---

### PHÂN HỆ 9: TÍCH HỢP & LIÊN THÔNG QUỐC GIA (INTEGRATION & NATIONAL GATEWAY)
Phân hệ chịu trách nhiệm kết nối cổng thanh toán, liên thông BHYT và Cổng Dược quốc gia.

#### Danh sách Use Cases:
- **UC-45: Thanh toán qua cổng trực tuyến (Pay via Online Payment Gateway)**
  - *Mô tả:* Bệnh nhân thanh toán phí khám dịch vụ hoặc tạm ứng nội trú từ xa qua ví điện tử hoặc tài khoản ngân hàng.
  - *Tác nhân liên quan:* Patient.
- **UC-46: Ký số hồ sơ bệnh án điện tử EMR (Digitally Sign EMR)**
  - *Mô tả:* Bác sĩ ký số vào hồ sơ chẩn đoán, đơn thuốc ngoại trú hoặc kết quả chẩn đoán hình ảnh để liên thông quốc gia.
  - *Tác nhân liên quan:* Doctor.
- **UC-47: Gửi hồ sơ giám định BHYT trực tuyến (Submit Online Insurance Claim)**
  - *Mô tả:* Nhân viên thu ngân kích hoạt gửi dữ liệu đợt điều trị đã đóng viện phí lên cổng giám định BHYT quốc gia.
  - *Tác nhân liên quan:* Cashier.

#### Xác định các quan hệ (Relationships):
- **Association:**
  - Patient --> UC-45
  - Doctor --> UC-46
  - Cashier --> UC-47
- **Include / Extend:** Không có.

#### Sơ đồ Use Case phân hệ 9 (Use Case Diagram):
```mermaid
graph LR
    Patient["👤 Bệnh nhân"]
    Doctor["👤 Bác sĩ"]
    Cashier["👤 Thu ngân"]

    subgraph "9. Phân hệ Tích hợp & Liên thông"
        UC45(["UC-45: Thanh toán qua cổng trực tuyến"])
        UC46(["UC-46: Ký số hồ sơ EMR"])
        UC47(["UC-47: Gửi hồ sơ giám định BHYT"])
    end

    Patient --> UC45
    Doctor --> UC46
    Cashier --> UC47
```

```
