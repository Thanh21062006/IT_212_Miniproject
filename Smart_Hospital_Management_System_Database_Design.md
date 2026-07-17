# TÀI LIỆU THIẾT KẾ CƠ SỞ DỮ LIỆU CHUẨN HÓA (DATABASE SCHEMA DESIGN) - SMART HOSPITAL MANAGEMENT SYSTEM

---

Tài liệu này mô tả thiết kế cơ sở dữ liệu chi tiết, chuẩn hóa ở mức **Third Normal Form (3NF)** cho hệ thống **Smart Hospital Management System (SHMS)**. Hệ thống cơ sở dữ liệu này đảm bảo tính nhất quán dữ liệu, tối ưu hóa hiệu năng truy vấn lâm sàng, quản lý tài chính chặt chẽ và không dư thừa thông tin.

## 1. Phương pháp Chuẩn hóa dữ liệu (Normalization Approach to 3NF)
Để đưa cơ sở dữ liệu về mức **3NF**, thiết kế tuân thủ các quy tắc sau:
- **First Normal Form (1NF):** Toàn bộ các bảng đều có khóa chính (Primary Key). Mọi thuộc tính đều là các giá trị nguyên tố (atomic), không chứa mảng hoặc nhóm dữ liệu lặp lại.
- **Second Normal Form (2NF):** Đảm bảo bảng đạt 1NF và toàn bộ các cột không phải khóa (non-key columns) phải phụ thuộc hoàn toàn vào khóa chính (Full Functional Dependency), không phụ thuộc vào một phần của khóa chính (đối với bảng có khóa tổ hợp).
- **Third Normal Form (3NF):** Đảm bảo bảng đạt 2NF và loại bỏ hoàn toàn các phụ thuộc bắc cầu (Transitive Dependency). Mọi cột không phải khóa chỉ phụ thuộc trực tiếp vào khóa chính, không phụ thuộc thông qua cột không phải khóa khác. Ví dụ:
  - Chi tiết hóa đơn không lưu trực tiếp thông tin dịch vụ mà thông qua bảng trung gian thanh toán `Billing_Items`.
  - Phân tách thông tin Bác sĩ và Khoa chuyên môn thành hai bảng độc lập để tránh sự phụ thuộc bắc cầu giữa Bác sĩ và Khoa.

---

## 2. Chi tiết các Entities (Bản thể) trong Hệ thống

### NHÓM 1: QUẢN TRỊ NHÂN SỰ & HỆ THỐNG

#### 1. Bảng `Departments` (Khoa / Phòng ban)
- *Chức năng:* Lưu trữ danh sách các khoa lâm sàng, cận lâm sàng, dược và hành chính.
- *Primary Key:* `department_id` (INT, Auto-increment)
- *Foreign Key:* Không.
- *Các thuộc tính:*
  - `department_code` (VARCHAR(20), Unique) - Mã khoa (Ví dụ: K01 - Khoa Nội).
  - `department_name` (VARCHAR(100)) - Tên khoa phòng.
  - `department_type` (VARCHAR(30)) - Loại khoa (Clinical, Paraclinical, Administrative, Pharmacy).
  - `status` (VARCHAR(20)) - Trạng thái hoạt động (Active, Inactive).

#### 2. Bảng `Staff` (Nhân viên Bệnh viện)
- *Chức năng:* Lưu trữ hồ sơ thông tin cá nhân và chuyên môn của nhân viên y tế.
- *Primary Key:* `staff_id` (INT, Auto-increment)
- *Foreign Key:*
  - `department_id` REFERENCES `Departments(department_id)`
- *Các thuộc tính:*
  - `staff_code` (VARCHAR(20), Unique) - Mã nhân viên (Ví dụ: BS001, DD002).
  - `full_name` (VARCHAR(100)) - Họ và tên.
  - `gender` (VARCHAR(10)) - Giới tính.
  - `dob` (DATE) - Ngày sinh.
  - `phone` (VARCHAR(15)) - Số điện thoại.
  - `email` (VARCHAR(100)) - Thư điện tử.
  - `role` (VARCHAR(30)) - Chức danh (Doctor, Nurse, Technician, Pharmacist, Cashier, Admin).
  - `license_number` (VARCHAR(50), Nullable) - Số chứng chỉ hành nghề y khoa (áp dụng cho Bác sĩ, Điều dưỡng).
  - `status` (VARCHAR(20)) - Trạng thái hoạt động.

#### 3. Bảng `Accounts` (Tài khoản hệ thống)
- *Chức năng:* Quản lý thông tin đăng nhập bảo mật của nhân viên bệnh viện.
- *Primary Key:* `account_id` (INT, Auto-increment)
- *Foreign Key:*
  - `staff_id` REFERENCES `Staff(staff_id)` (Unique - Quan hệ One-to-One)
- *Các thuộc tính:*
  - `username` (VARCHAR(50), Unique) - Tên đăng nhập.
  - `password_hash` (VARCHAR(255)) - Mật khẩu đã mã hóa.
  - `last_login` (DATETIME, Nullable) - Thời điểm đăng nhập gần nhất.
  - `status` (VARCHAR(20)) - Trạng thái tài khoản (Active, Locked).

---

### NHÓM 2: QUẢN LÝ BỆNH NHÂN & ĐĂNG KÝ KHÁM

#### 4. Bảng `Patients` (Bệnh nhân)
- *Chức năng:* Lưu trữ hồ sơ hành chính trọn đời của bệnh nhân.
- *Primary Key:* `patient_id` (INT, Auto-increment)
- *Foreign Key:* Không.
- *Các thuộc tính:*
  - `patient_code` (VARCHAR(20), Unique) - Mã định danh bệnh nhân y tế (Ví dụ: BN-2026-0001).
  - `full_name` (VARCHAR(100)) - Họ và tên.
  - `gender` (VARCHAR(10)) - Giới tính.
  - `dob` (DATE) - Ngày sinh.
  - `identity_card` (VARCHAR(20), Unique) - Số CCCD/Hộ chiếu.
  - `phone` (VARCHAR(15)) - Số điện thoại.
  - `email` (VARCHAR(100), Nullable) - Thư điện tử.
  - `address` (VARCHAR(255)) - Địa chỉ thường trú.
  - `insurance_card_number` (VARCHAR(20), Unique, Nullable) - Mã thẻ BHYT.
  - `insurance_expire_date` (DATE, Nullable) - Hạn dùng thẻ BHYT.
  - `insurance_benefit_rate` (DECIMAL(5,2), Nullable) - Mức hưởng BHYT (ví dụ: 80.00, 95.00, 100.00).

#### 5. Bảng `Appointments` (Lịch hẹn khám trực tuyến)
- *Chức năng:* Quản lý lịch đặt hẹn khám trực tuyến từ cổng Patient Portal.
- *Primary Key:* `appointment_id` (INT, Auto-increment)
- *Foreign Key:*
  - `patient_id` REFERENCES `Patients(patient_id)`
  - `department_id` REFERENCES `Departments(department_id)`
  - `doctor_id` REFERENCES `Staff(staff_id)` (Bác sĩ được chọn khám, Nullable)
- *Các thuộc tính:*
  - `appointment_code` (VARCHAR(20), Unique) - Mã lịch hẹn.
  - `appointment_date` (DATE) - Ngày hẹn khám.
  - `time_slot` (VARCHAR(20)) - Khung giờ hẹn (Ví dụ: "08:00 - 08:30").
  - `reason` (TEXT, Nullable) - Lý do khám/Triệu chứng nháp.
  - `status` (VARCHAR(20)) - Trạng thái hẹn (Pending, Confirmed, CheckedIn, Cancelled).
  - `created_at` (DATETIME) - Thời điểm đặt lịch.

---

### NHÓM 3: KHÁM LÂM SÀNG & CẬN LÂM SÀNG NGOẠI TRÚ

#### 6. Bảng `Outpatient_Visits` (Lượt Tiếp nhận & Khám ngoại trú)
- *Chức năng:* Ghi nhận thông tin tiếp đón tại quầy, đo sinh hiệu và phân luồng phòng khám.
- *Primary Key:* `visit_id` (INT, Auto-increment)
- *Foreign Key:*
  - `patient_id` REFERENCES `Patients(patient_id)`
  - `receptionist_id` REFERENCES `Staff(staff_id)` - Nhân viên tiếp đón thực hiện tiếp nhận
  - `department_id` REFERENCES `Departments(department_id)` - Phòng khám chuyên khoa tiếp nhận
  - `doctor_id` REFERENCES `Staff(staff_id)` - Bác sĩ khám lâm sàng được phân công
- *Các thuộc tính:*
  - `visit_code` (VARCHAR(20), Unique) - Mã lượt khám ngoại trú (tạo mới mỗi ngày).
  - `visit_date` (DATETIME) - Thời gian tiếp tiếp nhận.
  - `queue_number` (INT) - Số thứ tự khám trong ngày tại phòng khám.
  - `vital_pulse` (INT, Nullable) - Nhịp tim (lần/phút).
  - `vital_temperature` (DECIMAL(4,2), Nullable) - Nhiệt độ cơ thể (độ C).
  - `vital_blood_pressure` (VARCHAR(15), Nullable) - Huyết áp (mmHg, ví dụ: "120/80").
  - `vital_spo2` (INT, Nullable) - Chỉ số oxy trong máu (%).
  - `weight` (DECIMAL(5,2), Nullable) - Cân nặng (kg).
  - `height` (DECIMAL(5,2), Nullable) - Chiều cao (cm).
  - `bmi` (DECIMAL(4,2), Nullable) - Chỉ số khối cơ thể.
  - `visit_status` (VARCHAR(20)) - Trạng thái lượt khám (Waiting, Examining, LabTesting, Billing, Completed, Cancelled).

#### 7. Bảng `ICD10_Codes` (Danh mục Mã bệnh chuẩn hóa)
- *Chức năng:* Lưu danh mục mã bệnh theo tiêu chuẩn của Tổ chức Y tế Thế giới (WHO).
- *Primary Key:* `icd10_code` (VARCHAR(10)) - (Ví dụ: "I10" - Bệnh tăng huyết áp vô căn).
- *Foreign Key:* Không.
- *Các thuộc tính:*
  - `disease_name` (VARCHAR(255)) - Tên bệnh theo danh mục của Bộ Y tế.
  - `description` (TEXT, Nullable) - Mô tả chi tiết.

#### 8. Bảng `Medical_Records` (Hồ sơ Bệnh án Điện tử - EMR)
- *Chức năng:* Lưu trữ hồ sơ chẩn đoán chuyên môn lâm sàng cuối cùng của bác sĩ.
- *Primary Key:* `record_id` (INT, Auto-increment)
- *Foreign Key:*
  - `visit_id` REFERENCES `Outpatient_Visits(visit_id)` (Unique - Quan hệ One-to-One)
  - `patient_id` REFERENCES `Patients(patient_id)`
  - `doctor_id` REFERENCES `Staff(staff_id)`
  - `primary_icd10` REFERENCES `ICD10_Codes(icd10_code)`
- *Các thuộc tính:*
  - `diagnosed_at` (DATETIME) - Thời gian ra chẩn đoán xác định.
  - `symptoms` (TEXT) - Triệu chứng lâm sàng ghi nhận.
  - `comorbidities` (TEXT, Nullable) - Danh sách các bệnh kèm theo.
  - `diagnosis_note` (TEXT) - Chẩn đoán xác định chi tiết của bác sĩ.
  - `treatment_plan` (TEXT, Nullable) - Hướng điều trị tiếp theo.
  - `status` (VARCHAR(20)) - Trạng thái bệnh án (Draft, Finalized).
  - `locked_at` (DATETIME, Nullable) - Thời điểm hệ thống tự động khóa bệnh án sau xuất viện.

#### 9. Bảng `Services` (Danh mục Dịch vụ Y tế & Cận lâm sàng)
- *Chức năng:* Lưu bảng giá và phân loại các kỹ thuật y tế được thực hiện trong bệnh viện.
- *Primary Key:* `service_id` (INT, Auto-increment)
- *Foreign Key:* Không.
- *Các thuộc tính:*
  - `service_code` (VARCHAR(20), Unique) - Mã dịch vụ (Ví dụ: CLS001 - Siêu âm ổ bụng).
  - `service_name` (VARCHAR(150)) - Tên dịch vụ y tế.
  - `price` (DECIMAL(12,2)) - Đơn giá dịch vụ tự chi trả.
  - `insurance_price` (DECIMAL(12,2)) - Đơn giá trần được BHYT chi trả.
  - `service_type` (VARCHAR(30)) - Loại dịch vụ (Examination, Laboratory, Imaging, Surgery, Procedure).
  - `status` (VARCHAR(20)) - Trạng thái hoạt động (Active, Inactive).

#### 10. Bảng `Lab_Orders` (Chỉ định Cận lâm sàng)
- *Chức năng:* Ghi nhận thông tin đợt chỉ định CLS của bác sĩ điều trị.
- *Primary Key:* `lab_order_id` (INT, Auto-increment)
- *Foreign Key:*
  - `record_id` REFERENCES `Medical_Records(record_id)`
  - `doctor_id` REFERENCES `Staff(staff_id)` - Bác sĩ ra chỉ định
- *Các thuộc tính:*
  - `lab_order_code` (VARCHAR(20), Unique) - Mã phiếu chỉ định cận lâm sàng.
  - `ordered_at` (DATETIME) - Thời điểm ra chỉ định.
  - `status` (VARCHAR(20)) - Trạng thái phiếu (Pending, InProgress, Completed, Cancelled).

#### 11. Bảng `Lab_Order_Details` (Chi tiết & Kết quả Cận lâm sàng)
- *Chức năng:* Thực hiện giải quyết quan hệ Many-to-Many giữa `Lab_Orders` và `Services`, đồng thời lưu trữ kết quả cận lâm sàng.
- *Primary Key:* `lab_order_detail_id` (INT, Auto-increment)
- *Foreign Key:*
  - `lab_order_id` REFERENCES `Lab_Orders(lab_order_id)`
  - `service_id` REFERENCES `Services(service_id)`
  - `technician_id` REFERENCES `Staff(staff_id)` (Kỹ thuật viên thực hiện cận lâm sàng, Nullable)
- *Các thuộc tính:*
  - `result_value` (VARCHAR(255), Nullable) - Kết quả định lượng/định tính thô (Ví dụ: Glucose: 5.6 mmol/L).
  - `result_conclusion` (TEXT, Nullable) - Mô tả chi tiết hình ảnh hoặc kết luận của KTV/Bác sĩ cận lâm sàng.
  - `result_image_url` (VARCHAR(255), Nullable) - Đường dẫn liên kết đến ảnh DICOM trên hệ thống PACS.
  - `performed_at` (DATETIME, Nullable) - Thời điểm thực hiện xong và duyệt kết quả.
  - `status` (VARCHAR(20)) - Trạng thái dịch vụ (Unpaid, Paid, Pending, Completed).

---

### NHÓM 4: QUẢN LÝ DƯỢC & KHO DƯỢC

#### 12. Bảng `Medicines` (Danh mục Thuốc & Vật tư y tế)
- *Chức năng:* Lưu danh mục thuốc được phép lưu hành trong bệnh viện.
- *Primary Key:* `medicine_id` (INT, Auto-increment)
- *Foreign Key:* Không.
- *Các thuộc tính:*
  - `medicine_code` (VARCHAR(20), Unique) - Mã thuốc chuẩn hóa quốc gia.
  - `medicine_name` (VARCHAR(150)) - Tên thương mại biệt dược.
  - `active_ingredient` (VARCHAR(150)) - Tên hoạt chất chính.
  - `concentration` (VARCHAR(50)) - Hàm lượng/Nồng độ (ví dụ: 500mg).
  - `unit` (VARCHAR(20)) - Đơn vị tính (Viên, Lọ, Gói, Ống).
  - `base_price` (DECIMAL(12,2)) - Đơn giá bán tự nguyện.
  - `insurance_price` (DECIMAL(12,2)) - Đơn giá trần thanh toán BHYT.
  - `is_prescription_required` (BOOLEAN) - Thuốc bắt buộc kê đơn hay không.
  - `status` (VARCHAR(20)) - Trạng thái hoạt động.

#### 13. Bảng `Inventory_Stocks` (Danh sách các Kho dược bệnh viện)
- *Chức năng:* Quản lý danh sách các kho thuốc phân bổ trong bệnh viện.
- *Primary Key:* `stock_id` (INT, Auto-increment)
- *Foreign Key:*
  - `department_id` REFERENCES `Departments(department_id)` (Khoộc về phòng ban nào, ví dụ: Khoa dược)
- *Các thuộc tính:*
  - `stock_name` (VARCHAR(100)) - Tên kho (Ví dụ: Kho tổng, Kho lẻ phòng khám ngoại trú, Tủ trực khoa Cấp cứu).
  - `stock_type` (VARCHAR(30)) - Loại kho (Warehouse, ClinicRetail, WardDirect).

#### 14. Bảng `Medicine_Batches` (Lô sản xuất thuốc)
- *Chức năng:* Lưu thông tin số lô nhập, hạn sử dụng để hỗ trợ quản lý cấp phát FEFO/FIFO.
- *Primary Key:* `batch_id` (INT, Auto-increment)
- *Foreign Key:*
  - `medicine_id` REFERENCES `Medicines(medicine_id)`
- *Các thuộc tính:*
  - `batch_number` (VARCHAR(50)) - Số lô của nhà sản xuất.
  - `manufacturing_date` (DATE) - Ngày sản xuất.
  - `expiry_date` (DATE) - Ngày hết hạn sử dụng.
  - `import_price` (DECIMAL(12,2)) - Giá nhập kho của lô này.

#### 15. Bảng `Stock_Balances` (Số dư Tồn kho thực tế)
- *Chức năng:* Quản lý số lượng tồn thực tế của từng lô thuốc tại mỗi kho thuốc riêng biệt (Giải quyết mối quan hệ Many-to-Many giữa `Inventory_Stocks` và `Medicine_Batches`).
- *Primary Key:* Khóa tổ hợp `(stock_id, batch_id)`
- *Foreign Key:*
  - `stock_id` REFERENCES `Inventory_Stocks(stock_id)`
  - `batch_id` REFERENCES `Medicine_Batches(batch_id)`
- *Các thuộc tính:*
  - `quantity` (INT) - Số lượng tồn kho thực tế hiện tại.
  - `minimum_alert_qty` (INT) - Hạn mức tồn kho tối thiểu để kích hoạt cảnh báo nhập hàng.

#### 16. Bảng `Prescriptions` (Đơn thuốc ngoại trú)
- *Chức năng:* Ghi nhận thông tin chung của đơn thuốc ngoại trú bác sĩ kê.
- *Primary Key:* `prescription_id` (INT, Auto-increment)
- *Foreign Key:*
  - `record_id` REFERENCES `Medical_Records(record_id)`
  - `doctor_id` REFERENCES `Staff(staff_id)`
- *Các thuộc tính:*
  - `prescription_code` (VARCHAR(20), Unique) - Mã đơn thuốc quốc gia.
  - `prescribed_at` (DATETIME) - Thời điểm kê đơn.
  - `prescription_type` (VARCHAR(20)) - Loại đơn (Acute - Cấp tính, Chronic - Mãn tính).
  - `duration_days` (INT) - Số ngày điều trị của đơn thuốc.
  - `status` (VARCHAR(20)) - Trạng thái đơn (Pending, Paid, Dispensed, Cancelled).

#### 17. Bảng `Prescription_Details` (Chi tiết Đơn thuốc ngoại trú)
- *Chức năng:* Giải quyết quan hệ Many-to-Many giữa `Prescriptions` và `Medicines`.
- *Primary Key:* `prescription_detail_id` (INT, Auto-increment)
- *Foreign Key:*
  - `prescription_id` REFERENCES `Prescriptions(prescription_id)`
  - `medicine_id` REFERENCES `Medicines(medicine_id)`
- *Các thuộc tính:*
  - `quantity` (INT) - Tổng số lượng thuốc cấp phát.
  - `dosage` (VARCHAR(100)) - Liều dùng (Ví dụ: "Sáng 1 viên, tối 1 viên").
  - `frequency` (VARCHAR(50)) - Tần suất sử dụng (Ví dụ: "Uống hàng ngày").
  - `usage_instruction` (VARCHAR(255)) - Chỉ dẫn sử dụng (Ví dụ: "Uống sau ăn no 30 phút").

---

### NHÓM 5: QUẢN LÝ ĐIỀU TRỊ NỘI TRÚ (INPATIENT)

#### 18. Bảng `Inpatient_Admissions` (Đợt Nhập viện Nội trú)
- *Chức năng:* Quản lý chu trình nằm viện điều trị của bệnh nhân nội trú.
- *Primary Key:* `admission_id` (INT, Auto-increment)
- *Foreign Key:*
  - `patient_id` REFERENCES `Patients(patient_id)`
  - `admitting_doctor_id` REFERENCES `Staff(staff_id)` - Bác sĩ chỉ định nhập viện
  - `department_id` REFERENCES `Departments(department_id)` - Khoa lâm sàng nội trú tiếp nhận điều trị
  - `discharging_doctor_id` REFERENCES `Staff(staff_id)` (Bác sĩ duyệt xuất viện, Nullable)
- *Các thuộc tính:*
  - `admission_code` (VARCHAR(20), Unique) - Mã đợt điều trị nội trú.
  - `admitted_at` (DATETIME) - Thời điểm nhập viện.
  - `admission_reason` (TEXT) - Lý do nhập viện/Chẩn đoán lâm sàng đầu vào.
  - `discharge_summary` (TEXT, Nullable) - Tóm tắt bệnh án xuất viện.
  - `discharged_at` (DATETIME, Nullable) - Thời điểm thực hiện xuất viện.
  - `status` (VARCHAR(20)) - Trạng thái điều trị (Admitted, Discharged).

#### 19. Bảng `Wards` (Phân khoa điều trị nội trú)
- *Chức năng:* Lưu danh mục các đơn vị phân khoa thuộc khoa lâm sàng.
- *Primary Key:* `ward_id` (INT, Auto-increment)
- *Foreign Key:*
  - `department_id` REFERENCES `Departments(department_id)`
- *Các thuộc tính:*
  - `ward_name` (VARCHAR(50)) - Tên phân khoa (Ví dụ: Phân khoa Tim mạch can thiệp).

#### 20. Bảng `Rooms` (Phòng bệnh nội trú)
- *Chức năng:* Quản lý danh sách các phòng bệnh thuộc phân khoa.
- *Primary Key:* `room_id` (INT, Auto-increment)
- *Foreign Key:*
  - `ward_id` REFERENCES `Wards(ward_id)`
- *Các thuộc tính:*
  - `room_number` (VARCHAR(20)) - Số phòng (Ví dụ: P301).
  - `room_type` (VARCHAR(30)) - Loại phòng (Standard, VIP, ICU, Isolation).

#### 21. Bảng `Beds` (Giường bệnh nội trú)
- *Chức năng:* Quản lý trạng thái và đơn giá của từng giường bệnh.
- *Primary Key:* `bed_id` (INT, Auto-increment)
- *Foreign Key:*
  - `room_id` REFERENCES `Rooms(room_id)`
- *Các thuộc tính:*
  - `bed_number` (VARCHAR(20)) - Số giường (Ví dụ: G01).
  - `price_per_day` (DECIMAL(12,2)) - Đơn giá giường bệnh/ngày giường.
  - `bed_status` (VARCHAR(20)) - Trạng thái giường (Available, Occupied, Cleaning).

#### 22. Bảng `Bed_Allocations` (Phân bổ giường nội trú)
- *Chức năng:* Lưu nhật ký điều chuyển và sử dụng giường của bệnh nhân điều trị nội trú.
- *Primary Key:* `allocation_id` (INT, Auto-increment)
- *Foreign Key:*
  - `admission_id` REFERENCES `Inpatient_Admissions(admission_id)`
  - `bed_id` REFERENCES `Beds(bed_id)`
  - `nurse_id` REFERENCES `Staff(staff_id)` - Điều dưỡng phân phối giường
- *Các thuộc tính:*
  - `assigned_at` (DATETIME) - Thời điểm nhận giường.
  - `released_at` (DATETIME, Nullable) - Thời điểm trả giường hoặc chuyển giường khác.

#### 23. Bảng `Inpatient_Daily_Orders` (Y lệnh Nội trú Hàng ngày)
- *Chức năng:* Lưu trữ các y lệnh điều trị hàng ngày do bác sĩ thiết lập cho bệnh nhân nằm viện.
- *Primary Key:* `daily_order_id` (INT, Auto-increment)
- *Foreign Key:*
  - `admission_id` REFERENCES `Inpatient_Admissions(admission_id)`
  - `doctor_id` REFERENCES `Staff(staff_id)` - Bác sĩ ra y lệnh
- *Các thuộc tính:*
  - `ordered_date` (DATE) - Ngày ra y lệnh.
  - `nursing_care_level` (VARCHAR(30)) - Cấp độ chăm sóc (Level 1, Level 2, Level 3).
  - `nutrition_note` (VARCHAR(255), Nullable) - Chế độ ăn uống y khoa.
  - `status` (VARCHAR(20)) - Trạng thái y lệnh (Draft, Approved).

#### 24. Bảng `Inpatient_Order_Medicines` (Cấp phát Thuốc theo Y lệnh nội trú)
- *Chức năng:* Giải quyết quan hệ Many-to-Many giữa `Inpatient_Daily_Orders` và `Medicines` trong nội trú.
- *Primary Key:* `order_medicine_id` (INT, Auto-increment)
- *Foreign Key:*
  - `daily_order_id` REFERENCES `Inpatient_Daily_Orders(daily_order_id)`
  - `medicine_id` REFERENCES `Medicines(medicine_id)`
  - `nurse_id` REFERENCES `Staff(staff_id)` (Điều dưỡng thực hiện phát thuốc/tiêm, Nullable)
- *Các thuộc tính:*
  - `quantity` (INT) - Số lượng cấp phát trong ngày.
  - `dosage` (VARCHAR(100)) - Liều lượng sử dụng.
  - `status` (VARCHAR(20)) - Trạng thái thực hiện y lệnh (Pending, Dispensed, Executed).
  - `executed_at` (DATETIME, Nullable) - Thời điểm thực hiện tiêm/uống thuốc thực tế.

---

### NHÓM 6: QUẢN LÝ TÀI CHÍNH VIỆN PHÍ & BẢO HIỂM

#### 25. Bảng `Invoices` (Hóa đơn Viện phí)
- *Chức năng:* Lưu trữ hóa đơn giá trị gia tăng tổng thanh toán viện phí của bệnh nhân.
- *Primary Key:* `invoice_id` (INT, Auto-increment)
- *Foreign Key:*
  - `patient_id` REFERENCES `Patients(patient_id)`
  - `cashier_id` REFERENCES `Staff(staff_id)`
  - `visit_id` REFERENCES `Outpatient_Visits(visit_id)` (Dành cho ngoại trú, Nullable)
  - `admission_id` REFERENCES `Inpatient_Admissions(admission_id)` (Dành cho nội trú, Nullable)
- *Các thuộc tính:*
  - `invoice_code` (VARCHAR(30), Unique) - Mã số hóa đơn điện tử tài chính.
  - `total_amount` (DECIMAL(12,2)) - Tổng chi phí dịch vụ thực tế trước giảm trừ.
  - `insurance_benefit_amount` (DECIMAL(12,2)) - Số tiền quỹ BHYT chi trả.
  - `discount_amount` (DECIMAL(12,2)) - Miễn giảm viện phí khác (nếu có).
  - `patient_share_amount` (DECIMAL(12,2)) - Số tiền bệnh nhân thực tế phải tự chi trả.
  - `payment_method` (VARCHAR(20)) - Phương thức (Cash, POS, BankTransfer, QR).
  - `payment_status` (VARCHAR(20)) - Trạng thái (Unpaid, Paid, Refunded).
  - `paid_at` (DATETIME, Nullable) - Thời điểm thanh toán thành công.
  - `created_at` (DATETIME) - Thời điểm lập hóa đơn.

#### 26. Bảng `Deposits` (Tiền Tạm ứng Nội trú)
- *Chức năng:* Quản lý các khoản đóng tiền tạm ứng của bệnh nhân điều trị nội trú.
- *Primary Key:* `deposit_id` (INT, Auto-increment)
- *Foreign Key:*
  - `admission_id` REFERENCES `Inpatient_Admissions(admission_id)`
  - `cashier_id` REFERENCES `Staff(staff_id)`
- *Các thuộc tính:*
  - `amount` (DECIMAL(12,2)) - Số tiền tạm ứng đóng.
  - `deposit_date` (DATETIME) - Thời điểm đóng tiền tạm ứng.
  - `payment_method` (VARCHAR(20)) - Phương thức thanh toán.
  - `status` (VARCHAR(20)) - Trạng thái khoản tiền (Active, Settled - Đã quyết toán xong, Refunded - Đã hoàn trả).

#### 27. Bảng `Billing_Items` (Chi tiết Hóa mục Viện phí)
- *Chức năng:* Phân tách chi tiết từng khoản thu viện phí của bệnh nhân để phục vụ đối soát, đạt chuẩn hóa 3NF không chứa cột lặp.
- *Primary Key:* `billing_item_id` (INT, Auto-increment)
- *Foreign Key:*
  - `invoice_id` REFERENCES `Invoices(invoice_id)` (Hóa đơn gắn kèm, Nullable trước khi thanh toán)
  - `patient_id` REFERENCES `Patients(patient_id)`
  - `lab_order_detail_id` REFERENCES `Lab_Order_Details(lab_order_detail_id)` (Nullable) - Nếu thanh toán cận lâm sàng
  - `prescription_detail_id` REFERENCES `Prescription_Details(prescription_detail_id)` (Nullable) - Nếu thanh toán đơn thuốc ngoại trú
  - `bed_allocation_id` REFERENCES `Bed_Allocations(allocation_id)` (Nullable) - Nếu thanh toán tiền giường nội trú
- *Các thuộc tính:*
  - `item_type` (VARCHAR(30)) - Loại khoản thu (Service, Medicine, BedCharge).
  - `quantity` (INT) - Số lượng sử dụng.
  - `unit_price` (DECIMAL(12,2)) - Đơn giá thực tế áp dụng.
  - `insurance_covered` (DECIMAL(12,2)) - Số tiền được BHYT chi trả cho khoản này.
  - `patient_payable` (DECIMAL(12,2)) - Số tiền bệnh nhân tự chi trả cho khoản này.
  - `status` (VARCHAR(20)) - Trạng thái thanh toán mục này (Unpaid, Paid, Cancelled).


#### 28. Bảng `Notifications` (Nhật ký thông báo đa kênh)
- *Chức năng:* Lưu trữ lịch sử thông báo gửi tự động đến bệnh nhân và nhân viên y tế.
- *Primary Key:* `notification_id` (INT, Auto-increment)
- *Foreign Key:*
  - `patient_id` REFERENCES `Patients(patient_id)` (Nullable)
  - `staff_id` REFERENCES `Staff(staff_id)` (Nullable)
- *Các thuộc tính:*
  - `recipient_type` (VARCHAR(20)) - Loại người nhận (Patient, Staff).
  - `channel` (VARCHAR(15)) - Kênh gửi (SMS, Email, Push).
  - `title` (VARCHAR(150)) - Tiêu đề thông báo.
  - `content` (TEXT) - Nội dung chi tiết.
  - `sent_at` (DATETIME) - Thời điểm gửi.
  - `status` (VARCHAR(20)) - Trạng thái gửi (Pending, Sent, Failed).

#### 29. Bảng `Payment_Transactions` (Giao dịch thanh toán cổng trực tuyến)
- *Chức năng:* Lưu trữ chi tiết giao dịch qua cổng thanh toán VNPay, Momo, POS ngân hàng.
- *Primary Key:* `transaction_id` (INT, Auto-increment)
- *Foreign Key:*
  - `invoice_id` REFERENCES `Invoices(invoice_id)`
- *Các thuộc tính:*
  - `transaction_code` (VARCHAR(50), Unique) - Mã giao dịch phản hồi từ cổng thanh toán.
  - `gateway_name` (VARCHAR(30)) - Tên cổng (VNPay, Momo, ViettelMoney).
  - `amount` (DECIMAL(12,2)) - Số tiền thanh toán.
  - `transaction_status` (VARCHAR(20)) - Trạng thái (Pending, Success, Failed).
  - `completed_at` (DATETIME, Nullable) - Thời gian hoàn thành giao dịch.

#### 30. Bảng `Medical_Record_Versions` (Quản lý phiên bản EMR & Chữ ký số)
- *Chức năng:* Lưu lịch sử các phiên bản thay đổi bệnh án EMR và lưu vết chữ ký số của bác sĩ.
- *Primary Key:* `version_id` (INT, Auto-increment)
- *Foreign Key:*
  - `record_id` REFERENCES `Medical_Records(record_id)`
  - `doctor_id` REFERENCES `Staff(staff_id)` - Bác sĩ thực hiện cập nhật/ký
- *Các thuộc tính:*
  - `version_number` (INT) - Số thứ tự phiên bản (1, 2, 3...).
  - `symptoms` (TEXT) - Triệu chứng lâm sàng ghi nhận tại phiên bản này.
  - `diagnosis_note` (TEXT) - Chẩn đoán chi tiết tại phiên bản này.
  - `treatment_plan` (TEXT, Nullable) - Hướng điều trị.
  - `digital_signature` (TEXT, Nullable) - Chuỗi băm chữ ký số bảo mật của Bác sĩ.
  - `signed_at` (DATETIME, Nullable) - Thời điểm ký số.
  - `created_at` (DATETIME) - Thời điểm lưu phiên bản.

#### 31. Bảng `Insurance_Claims` (Hồ sơ giám định BHYT liên thông)
- *Chức năng:* Quản lý dữ liệu xuất gửi Cổng giám định BHYT quốc gia của Bộ Y tế.
- *Primary Key:* `claim_id` (INT, Auto-increment)
- *Foreign Key:*
  - `invoice_id` REFERENCES `Invoices(invoice_id)`
- *Các thuộc tính:*
  - `claim_code` (VARCHAR(50), Unique) - Mã hồ sơ giám định gửi đi.
  - `xml_data` (LONGTEXT) - Nội dung tệp dữ liệu XML chi tiết theo chuẩn Bộ Y tế.
  - `sent_at` (DATETIME) - Thời điểm gửi hồ sơ đi.
  - `response_code` (VARCHAR(20), Nullable) - Mã phản hồi từ cổng BHXH (Chấp nhận, Từ chối, Yêu cầu giải trình).
  - `approved_amount` (DECIMAL(12,2), Nullable) - Số tiền giám định được phê duyệt chi trả thực tế.
  - `status` (VARCHAR(20)) - Trạng thái hồ sơ (Pending, Approved, Rejected).

---

## 3. Xác định các Mối quan hệ trong Cơ sở dữ liệu

### Mối quan hệ Một - Một (One-to-One):
1. `Staff` (1) ↔ (1) `Accounts`
   - *Lý do:* Một nhân sự chỉ có duy nhất một tài khoản đăng nhập hệ thống và một tài khoản chỉ được liên kết đến một nhân viên duy nhất. Trường `staff_id` trong bảng `Accounts` có ràng buộc UNIQUE.
2. `Outpatient_Visits` (1) ↔ (1) `Medical_Records`
   - *Lý do:* Mỗi một lượt khám bệnh ngoại trú chỉ có tối đa một hồ sơ kết luận bệnh án điện tử cuối cùng của Bác sĩ chuyên khoa. Trường `visit_id` trong `Medical_Records` có ràng buộc UNIQUE.
3. `Invoices` (1) ↔ (0..1) `Insurance_Claims`
   - *Lý do:* Mỗi một hóa đơn tài chính diện BHYT sau khi thanh toán quyết toán sẽ có tối đa một hồ sơ liên thông gửi giám định y tế BHXH. Trường `invoice_id` trong `Insurance_Claims` có ràng buộc UNIQUE.

### Mối quan hệ Một - Nhiều (One-to-Many):
- `Patients` (1) ↔ (Many) `Appointments`: Bệnh nhân đặt nhiều lịch hẹn khám.
- `Patients` (1) ↔ (Many) `Outpatient_Visits`: Bệnh nhân thực hiện nhiều lượt khám ngoại trú theo thời gian.
- `Patients` (1) ↔ (Many) `Inpatient_Admissions`: Bệnh nhân có nhiều đợt nhập viện nội trú điều trị khác nhau.
- `Patients` (1) ↔ (Many) `Notifications`: Bệnh nhân nhận được nhiều thông báo nhắc hẹn, viện phí, thuốc.
- `Staff` (1) ↔ (Many) `Notifications`: Nhân viên y tế nhận được nhiều thông báo nội bộ, báo động đỏ.
- `Departments` (1) ↔ (Many) `Staff`: Khoa phòng ban y tế quản lý nhiều nhân viên.
- `Departments` (1) ↔ (Many) `Wards`: Khoa quản lý nhiều phân khoa điều trị nội trú.
- `Wards` (1) ↔ (Many) `Rooms`: Phân khoa chứa nhiều phòng bệnh.
- `Rooms` (1) ↔ (Many) `Beds`: Phòng bệnh có nhiều giường bệnh riêng lẻ.
- `Inpatient_Admissions` (1) ↔ (Many) `Bed_Allocations`: Đợt điều trị nội trú có nhật ký luân chuyển giường bệnh.
- `Beds` (1) ↔ (Many) `Bed_Allocations`: Một giường bệnh đón tiếp nhiều bệnh nhân nằm điều trị ở các thời điểm khác nhau.
- `Inpatient_Admissions` (1) ↔ (Many) `Inpatient_Daily_Orders`: Một đợt nằm viện có nhiều y lệnh y tế hàng ngày.
- `Medical_Records` (1) ↔ (Many) `Lab_Orders`: Hồ sơ bệnh án ghi nhận nhiều chỉ định cận lâm sàng.
- `Medical_Records` (1) ↔ (Many) `Prescriptions`: Một hồ sơ bệnh án có thể có một hoặc nhiều đơn thuốc ngoại trú đi kèm.
- `Medical_Records` (1) ↔ (Many) `Medical_Record_Versions`: Bệnh án điện tử lưu vết nhiều phiên bản lịch sử cập nhật.
- `Lab_Orders` (1) ↔ (Many) `Lab_Order_Details`: Một đợt chỉ định cận lâm sàng bao gồm nhiều chỉ định kỹ thuật cụ thể.
- `Prescriptions` (1) ↔ (Many) `Prescription_Details`: Một đơn thuốc chứa nhiều biệt dược chi tiết.
- `Inpatient_Admissions` (1) ↔ (Many) `Deposits`: Bệnh nhân nội trú thực hiện đóng tiền tạm ứng nhiều lần.
- `Invoices` (1) ↔ (Many) `Billing_Items`: Hóa đơn viện phí tài chính chứa nhiều khoản thu chi tiết được tổng hợp.
- `Invoices` (1) ↔ (Many) `Payment_Transactions`: Một hóa đơn có thể được thanh toán qua nhiều giao dịch/đợt thanh toán cổng điện tử.

### Mối quan hệ Nhiều - Nhiều (Many-to-Many - được giải quyết qua bảng trung gian):
1. `Medicines` ↔ `Prescriptions` qua bảng trung gian `Prescription_Details` (Mức ngoại trú).
2. `Medicines` ↔ `Inpatient_Daily_Orders` qua bảng trung gian `Inpatient_Order_Medicines` (Mức nội trú).
3. `Services` ↔ `Lab_Orders` qua bảng trung gian `Lab_Order_Details` (Xét nghiệm & chẩn đoán hình ảnh).
4. `Inventory_Stocks` ↔ `Medicine_Batches` qua bảng trung gian `Stock_Balances` (Quản lý số lượng tồn thuốc tại từng kho).

---

## 4. Giải thích ngắn gọn lý do thiết kế mối quan hệ
- **Thiết kế bảng `Billing_Items`:** Giải quyết bài toán tách biệt tài chính khỏi lâm sàng. Bác sĩ chỉ cần lập chỉ định (CLS, đơn thuốc) và Điều dưỡng lập giường. Hệ thống tự động tạo dòng dữ liệu sang `Billing_Items`. Khi thu ngân thanh toán, hóa đơn `Invoices` sẽ liên kết nhóm toàn bộ các dòng `Billing_Items` này. Điều này tránh việc bảng `Invoices` phình to dữ liệu lặp, dễ mở rộng thêm các mục thu mới mà không sửa đổi cấu trúc hóa đơn gốc.
- **Tồn kho chi tiết qua `Stock_Balances`:** Một lô thuốc (`Medicine_Batches`) có thể được xuất điều chuyển sang nhiều kho lẻ phòng khám hoặc tủ trực khoa nội (`Inventory_Stocks`). Thiết kế này giúp kiểm soát chính xác vị trí và số lượng của từng hộp thuốc trong toàn viện theo hạn dùng thực tế (FEFO).
- **Hồ sơ phiên bản bệnh án `Medical_Record_Versions`:** Đảm bảo tính nhất quán dữ liệu lâm sàng theo quy chế y khoa. Khi hồ sơ đã hoàn thành, bất kỳ sửa đổi bổ sung nào đều lưu thành phiên bản mới nhằm phục vụ thanh tra giám định và chống gian lận dữ liệu.

---

## 5. Thực thể Liên kết & Sơ đồ ERD (Mermaid)

Dưới đây là sơ đồ Quan hệ Thực thể (Entity-Relationship Diagram) của hệ thống:

```mermaid
erDiagram
    DEPARTMENTS ||--o{ STAFF : "employs"
    DEPARTMENTS ||--o{ WARDS : "contains"
    DEPARTMENTS ||--o{ INVENTORY_STOCKS : "owns"
    
    STAFF ||--|| ACCOUNTS : "has"
    STAFF ||--o{ APPOINTMENTS : "scheduled"
    STAFF ||--o{ OUTPATIENT_VISITS : "examines"
    STAFF ||--o{ INPATIENT_ADMISSIONS : "admits"
    STAFF ||--o{ NOTIFICATIONS : "receives"
    
    PATIENTS ||--o{ APPOINTMENTS : "makes"
    PATIENTS ||--o{ OUTPATIENT_VISITS : "undergoes"
    PATIENTS ||--o{ INPATIENT_ADMISSIONS : "admitted"
    PATIENTS ||--o{ INVOICES : "billed_to"
    PATIENTS ||--o{ BILLING_ITEMS : "incurs"
    PATIENTS ||--o{ NOTIFICATIONS : "receives"
    
    WARDS ||--o{ ROOMS : "divided"
    ROOMS ||--o{ BEDS : "has"
    
    INPATIENT_ADMISSIONS ||--o{ BED_ALLOCATIONS : "allocates"
    BED_ALLOCATIONS }o--|| BEDS : "assigned_to"
    
    INPATIENT_ADMISSIONS ||--o{ INPATIENT_DAILY_ORDERS : "receives"
    INPATIENT_ADMISSIONS ||--o{ DEPOSITS : "requires"
    
    INPATIENT_DAILY_ORDERS ||--o{ INPATIENT_ORDER_MEDICINES : "prescribes"
    INPATIENT_ORDER_MEDICINES }o--|| MEDICINES : "contains"
    
    OUTPATIENT_VISITS ||--|| MEDICAL_RECORDS : "documented_by"
    
    MEDICAL_RECORDS ||--o{ LAB_ORDERS : "orders"
    MEDICAL_RECORDS ||--o{ PRESCRIPTIONS : "prescribes"
    MEDICAL_RECORDS }o--|| ICD10_CODES : "coded_by"
    MEDICAL_RECORDS ||--o{ MEDICAL_RECORD_VERSIONS : "has_history"
    
    MEDICAL_RECORD_VERSIONS }o--|| STAFF : "edited_by"
    
    LAB_ORDERS ||--o{ LAB_ORDER_DETAILS : "comprises"
    LAB_ORDER_DETAILS }o--|| SERVICES : "tests"
    
    PRESCRIPTIONS ||--o{ PRESCRIPTION_DETAILS : "contains"
    PRESCRIPTION_DETAILS }o--|| MEDICINES : "includes"
    
    MEDICINES ||--o{ MEDICINE_BATCHES : "tracked_by"
    INVENTORY_STOCKS ||--o{ STOCK_BALANCES : "has"
    MEDICINE_BATCHES ||--o{ STOCK_BALANCES : "stocked_in"
    
    INVOICES ||--o{ BILLING_ITEMS : "details"
    INVOICES ||--o{ PAYMENT_TRANSACTIONS : "paid_via"
    INVOICES ||--|| INSURANCE_CLAIMS : "submitted_as"
    
    BILLING_ITEMS }o--|| LAB_ORDER_DETAILS : "pays_for_lab"
    BILLING_ITEMS }o--|| PRESCRIPTION_DETAILS : "pays_for_rx"
    BILLING_ITEMS }o--|| BED_ALLOCATIONS : "pays_for_bed"
```

