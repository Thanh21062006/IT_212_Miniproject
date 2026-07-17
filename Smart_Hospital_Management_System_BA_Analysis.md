# TÀI LIỆU PHÂN TÍCH NGHIỆP VỤ HỆ THỐNG QUẢN LÝ BỆNH VIỆN ĐA KHOA (SMART HOSPITAL MANAGEMENT SYSTEM - SHMS)

---

## 1. Giới thiệu ngắn gọn về hệ thống
**Smart Hospital Management System (SHMS)** là hệ thống thông tin quản lý bệnh viện tổng thể và thông minh, được thiết kế nhằm số hóa toàn bộ quy trình vận hành lâm sàng, cận lâm sàng, tài chính viện phí và quản trị kho dược của một Bệnh viện Đa khoa. SHMS hướng tới mục tiêu chuyển đổi số toàn diện thông qua việc liên thông dữ liệu giữa các phân hệ: Tiếp đón, Phòng khám ngoại trú (OPD), Điều trị nội trú (IPD), Xét nghiệm (LIS), Chẩn đoán hình ảnh (PACS), Viện phí & Bảo hiểm y tế (BHYT), và Quản lý Dược. Hệ thống tích hợp các công nghệ thông minh như tự động xếp hàng, cảnh báo tương tác thuốc và liên thông dữ liệu y tế quốc gia nhằm mang lại hiệu quả vận hành tối ưu cho bệnh viện và trải nghiệm dịch vụ tốt nhất cho bệnh nhân.

---

## 2. Mục tiêu của hệ thống
- **Tối ưu hóa quy trình vận hành:** Giảm thiểu ít nhất 40% thời gian chờ đợi của bệnh nhân từ khâu tiếp đón, khám bệnh đến thanh toán và nhận thuốc.
- **Số hóa và chuẩn hóa bệnh án:** Đạt mục tiêu bệnh án điện tử (EMR) không giấy tờ, lưu trữ tập trung và bảo mật thông tin sức khỏe của bệnh nhân theo tiêu chuẩn HL7 và Bộ Y tế.
- **Nâng cao an toàn điều trị:** Giảm thiểu tối đa sai sót y khoa thông qua hệ thống cảnh báo kê đơn tự động (trùng thuốc, tương tác thuốc có hại, dị ứng).
- **Minh bạch hóa tài chính:** Tự động hóa việc tính toán viện phí, khấu trừ BHYT và thanh toán bảo hiểm bảo lãnh bảo đảm chính xác 100%, hạn chế thất thoát.
- **Quản lý tồn kho thông minh:** Tối ưu hóa chuỗi cung ứng dược phẩm và vật tư y tế, cảnh báo sớm thuốc cận hạn và tự động đề xuất mua sắm khi tồn kho dưới hạn mức.
- **Hỗ trợ quyết định quản trị:** Cung cấp hệ thống báo cáo và biểu đồ thông minh (BI Dashboard) theo thời gian thực giúp Ban Giám đốc quản lý nhân sự, công suất phòng bệnh và dòng tiền hiệu quả.

---

## 3. Phạm vi hệ thống (Scope)

### Trong phạm vi (In-Scope):
- **Cổng thông tin bệnh nhân (Patient Portal):** Đăng ký lịch hẹn trực tuyến, thanh toán hóa đơn online, xem lịch sử khám và nhận kết quả cận lâm sàng.
- **Quản lý Tiếp đón & Phân luồng:** Tiếp đón tại quầy, quét mã thẻ BHYT/CCCD, tự động cấp số và điều phối phòng khám ngoại trú.
- **Quản lý Khám bệnh Ngoại trú (OPD):** Ghi chép bệnh án lâm sàng ngoại trú, chỉ định cận lâm sàng, kê đơn thuốc điện tử.
- **Quản lý Nội trú (IPD):** Quy trình nhập viện, phân bổ giường bệnh và theo dõi trạng thái giường trống theo thời gian thực, lập kế hoạch chăm sóc điều trị hàng ngày, quản lý bệnh án nội trú và quy trình xuất viện.
- **Quản lý Cận lâm sàng (LIS & PACS):** Tiếp nhận chỉ định xét nghiệm/chẩn đoán hình ảnh, kết nối thiết bị xét nghiệm để nhận kết quả tự động, lưu trữ và hiển thị hình ảnh DICOM, cảnh báo giá trị xét nghiệm vượt ngưỡng sinh mạng.
- **Quản lý Dược & Vật tư Y tế:** Quản lý kho tổng, kho lẻ phòng khám, kho tủ trực khoa phòng; quản lý hạn dùng, cấp phát thuốc theo đơn.
- **Quản lý Viện phí & BHYT:** Tính phí dịch vụ, tạm ứng nội trú, quyết toán BHYT, tích hợp ví điện tử/cổng thanh toán online và xuất hóa đơn điện tử.
- **Quản lý Báo cáo & Thống kê:** Báo cáo hoạt động chuyên môn, báo cáo tài chính viện phí và báo cáo tồn kho dược.
- **Hệ thống thông báo tự động:** Gửi SMS, Email, Push Notification tự động báo lịch hẹn, kết quả xét nghiệm, hóa đơn thanh toán và nhắc nhở uống thuốc.
- **Quản lý Hồ sơ bệnh án điện tử (EMR) nâng cao:** Quản lý phiên bản bệnh án, hỗ trợ chữ ký số y khoa đảm bảo tính pháp lý.

### Ngoài phạm vi (Out-of-Scope):
- **Quản lý nhân sự chi tiết & Tính lương (HRM & Payroll):** Hệ thống chỉ quản lý thông tin ca trực và phân quyền chuyên môn; dữ liệu chấm công và lương sẽ được tích hợp với hệ thống ERP chuyên biệt qua API.
- **Đấu thầu mua sắm quy mô lớn:** Không hỗ trợ quy trình đấu thầu thuốc/vật tư cấp quốc gia/tỉnh, chỉ quản lý quy trình nhập kho sau khi trúng thầu.
- **Tự động hóa vận hành robot y tế:** Không bao gồm việc điều khiển trực tiếp robot phẫu thuật hoặc robot vận chuyển thuốc tự động.

---

## 4. Stakeholders
- **Ban Giám đốc Bệnh viện:** Chủ đầu tư và người sử dụng các báo cáo quản trị cấp cao để ra quyết định điều hành.
- **Đội ngũ Bác sĩ (Lâm sàng & Cận lâm sàng):** Người sử dụng hệ thống trực tiếp để thực hiện chẩn đoán, ra y lệnh và điều trị.
- **Đội ngũ Điều dưỡng:** Người thực hiện nhập sinh hiệu, quản lý buồng giường, thực hiện y lệnh và chăm sóc bệnh nhân nội trú.
- **Bộ phận Tiếp đón & Chăm sóc khách hàng:** Nhân viên chịu trách nhiệm tiếp nhận bệnh nhân đầu vào và hướng dẫn thủ tục.
- **Bộ phận Kế toán & Thu ngân viện phí:** Chịu trách nhiệm đối soát tài chính, thu tiền và quyết toán BHYT.
- **Bộ phận Dược & Kho dược:** Dược sĩ phụ trách quản lý xuất nhập tồn thuốc và cấp phát thuốc theo đơn.
- **Bệnh nhân & Người nhà bệnh nhân:** Đối tượng trải nghiệm dịch vụ và tương tác với các tính năng đăng ký, xem kết quả trực tuyến.
- **Cơ quan Bảo hiểm Xã hội (BHXH) & Đối tác Bảo hiểm tư nhân:** Đơn vị giám định và chi trả chi phí thuộc phạm vi bảo hiểm.
- **Đội ngũ IT & Quản trị hệ thống (System Admin):** Đơn vị chịu trách nhiệm vận hành, bảo mật và cấu hình hệ thống bệnh viện.

---

## 5. Các Module chính của hệ thống
Hệ thống gồm 9 phân hệ tích hợp chặt chẽ:
1. **Module Tiếp đón & Quản lý xếp hàng (Reception & Queue Management Module):** Tiếp nhận thông tin bệnh nhân qua CCCD/BHYT, tạo hồ sơ y tế, điều phối số thứ tự và phân luồng thông minh vào các phòng khám chuyên khoa.
2. **Module Phòng khám Ngoại trú (Outpatient Department - OPD Module):** Hỗ trợ bác sĩ ghi nhận bệnh sử, triệu chứng lâm sàng, chẩn đoán ICD-10, ra chỉ định cận lâm sàng và kê đơn thuốc điện tử.
3. **Module Quản lý Điều trị Nội trú (Inpatient Department - IPD Module):** Quản lý toàn bộ vòng đời bệnh nhân nội trú từ lúc nhập viện, quản lý sơ đồ buồng giường theo thời gian thực, quản lý y lệnh hàng ngày (thuốc, dịch truyền, chăm sóc) cho đến khi xuất viện.
4. **Module Tích hợp Cận lâm sàng (LIS & PACS Integration Module):** Nhận chỉ định cận lâm sàng, điều phối mẫu xét nghiệm, nhận kết quả tự động từ máy xét nghiệm (LIS) và liên kết hiển thị hình ảnh chuẩn đoán hình ảnh (PACS) trực tiếp trên bệnh án điện tử.
5. **Module Quản lý Viện phí & BHYT (Billing & Insurance Claims Module):** Tự động tổng hợp chi phí dịch vụ, thuốc, vật tư y tế sử dụng; đối soát quyền lợi BHYT tự động thông qua Cổng giám định BHYT của Bộ Y tế; quản lý các đợt tạm ứng/hoàn ứng nội trú.
6. **Module Quản lý Dược & Vật tư Y tế (Pharmacy & Inventory Module):** Quản lý chuỗi cung ứng dược phẩm từ kho tổng đến các kho lẻ và tủ trực khoa phòng; theo dõi hạn sử dụng, cảnh báo tồn kho tối thiểu, và quản lý cấp phát thuốc theo đơn Bác sĩ.
7. **Module Dashboard & Báo cáo Quản trị (BI & Reporting Module):** Hệ thống báo cáo động cung cấp dữ liệu trực quan về doanh thu bệnh viện, hiệu suất phòng khám, công suất sử dụng giường bệnh và xu hướng bệnh tật của cộng đồng.
8. **Module Thông báo tự động (Automated Notification Module):** Gửi thông báo đa kênh (SMS, Email, App Push) về lịch khám, kết quả cận lâm sàng, cảnh báo viện phí và lịch uống thuốc.
9. **Module Tích hợp & Liên thông Quốc gia (National Integration Gateway Module):** Liên thông dữ liệu cổng giám định BHYT của BHXH Việt Nam, cổng Dược Quốc gia và tích hợp cổng thanh toán trực tuyến.

---

## 6. Các Actors trong hệ thống (Tối thiểu 7 Actors)
Hệ thống xác định 8 Actors chính tương tác trực tiếp với các phân hệ:
1. **Bệnh nhân (Patient)**
2. **Nhân viên Tiếp đón (Receptionist)**
3. **Bác sĩ (Doctor)**
4. **Điều dưỡng (Nurse)**
5. **Kỹ thuật viên Cận lâm sàng (Technician)**
6. **Dược sĩ (Pharmacist)**
7. **Nhân viên Thu ngân (Cashier)**
8. **Quản trị viên Hệ thống (System Administrator)**

---

## 7. Mô tả chi tiết vai trò của từng Actor

| STT | Actor | Mô tả vai trò và quyền hạn chính trên hệ thống |
|---|---|---|
| 1 | **Bệnh nhân (Patient)** | - Truy cập cổng thông tin (Web/App) để đăng ký tài khoản, đặt lịch hẹn khám bệnh.<br>- Theo dõi trạng thái lượt khám và số thứ tự phòng khám ngoại trú.<br>- Xem hóa đơn điện tử, đơn thuốc, lịch hẹn tái khám và kết quả cận lâm sàng của cá nhân. |
| 2 | **Nhân viên Tiếp đón (Receptionist)** | - Tiếp nhận thông tin bệnh nhân tại quầy, quét thông tin CCCD gắn chíp hoặc thẻ BHYT.<br>- Tạo mới hoặc cập nhật hồ sơ hành chính của bệnh nhân.<br>- Xác thực thẻ BHYT trên cổng liên thông BHXH.<br>- Cấp số thứ tự khám ngoại trú và phân luồng vào các phòng khám chuyên khoa phù hợp. |
| 3 | **Bác sĩ (Doctor)** | - Tiếp nhận danh sách bệnh nhân chờ khám từ hàng đợi phòng khám.<br>- Xem tiền sử dịch tễ, bệnh án điện tử (EMR) quá khứ của bệnh nhân.<br>- Nhập kết quả khám lâm sàng, chẩn đoán phân biệt và mã bệnh theo ICD-10.<br>- Chỉ định các xét nghiệm, chẩn đoán hình ảnh và ký số duyệt đơn thuốc điện tử.<br>- Ra y lệnh nhập viện, chuyển viện hoặc chỉ định điều trị nội trú hàng ngày. |
| 4 | **Điều dưỡng (Nurse)** | - Đo và cập nhật các chỉ số sinh hiệu (mạch, nhiệt độ, huyết áp, cân nặng, SpO2) của bệnh nhân tại phòng tiếp đón ban đầu.<br>- Hỗ trợ điều phối hàng đợi khám ngoại trú tại phòng khám.<br>- Tiếp nhận bệnh nhân nhập viện, bố trí giường bệnh trên sơ đồ phòng bệnh trực quan.<br>- Cập nhật phiếu theo dõi chăm sóc và xác nhận đã thực hiện y lệnh thuốc/dịch truyền từ bác sĩ. |
| 5 | **Kỹ thuật viên Cận lâm sàng (Technician)** | - Nhận danh sách chỉ định cận lâm sàng (xét nghiệm/chẩn đoán hình ảnh) đã thanh toán.<br>- Thực hiện quét mã barcode ống nghiệm để tiếp nhận mẫu bệnh phẩm.<br>- Vận hành thiết bị cận lâm sàng, duyệt kết quả tự động truyền từ máy xét nghiệm hoặc tải tệp DICOM hình ảnh lên hệ thống PACS.<br>- Nhập kết luận chẩn đoán hình ảnh và ký số duyệt kết quả y khoa. |
| 6 | **Dược sĩ (Pharmacist)** | - Quản lý danh mục thuốc và vật tư y tế trong các kho thuốc bệnh viện.<br>- Kiểm tra tính hợp lệ của đơn thuốc điện tử đã được thanh toán.<br>- Thực hiện đóng gói thuốc, cập nhật trạng thái cấp phát thuốc cho bệnh nhân ngoại trú.<br>- Thực hiện các giao dịch nhập kho từ nhà cung cấp, xuất kho nội bộ và kiểm kê định kỳ. |
| 7 | **Nhân viên Thu ngân (Cashier)** | - Tiếp nhận yêu cầu thanh toán ngoại trú hoặc tạm ứng/quyết toán nội trú.<br>- Tra cứu chi tiết viện phí, thực hiện đối soát và áp dụng tỷ lệ giảm trừ BHYT.<br>- Thu tiền từ bệnh nhân qua nhiều phương thức (tiền mặt, POS, QR code) và in hóa đơn viện phí.<br>- Đẩy xác nhận trạng thái "Đã thanh toán" lên hệ thống để tiếp tục quy trình khám. |
| 8 | **Quản trị viên Hệ thống (System Admin)** | - Khởi tạo tài khoản nhân viên, cấu hình phân quyền theo vai trò (RBAC).<br>- Cấu hình danh mục hệ thống (danh mục thuốc, giá dịch vụ khám bệnh, danh mục mã ICD-10).<br>- Theo dõi log hệ thống, thực hiện sao lưu/khôi phục dữ liệu và bảo trì định kỳ. |

---

## 8. Danh sách Yêu cầu chức năng (Functional Requirements - Tối thiểu 20 FRs)
Hệ thống đáp ứng các yêu cầu chức năng cốt lõi sau:

- **FR-01 (Đăng ký trực tuyến):** Hệ thống phải cho phép Bệnh nhân đăng ký tài khoản bằng số điện thoại và đặt lịch hẹn khám theo ngày, chuyên khoa, và bác sĩ mong muốn qua Web/App.
- **FR-02 (Tự động cấp số khám):** Hệ thống phải tự động cấp số thứ tự khám dựa trên nguồn đăng ký (khám dịch vụ hẹn trước, khám thường đăng ký tại quầy, đối tượng ưu tiên).
- **FR-03 (Quét thông tin tự động):** Hệ thống phải tích hợp máy quét mã vạch/QR để đọc dữ liệu từ CCCD gắn chíp và thẻ BHYT của bệnh nhân nhằm tự động điền thông tin hành chính.
- **FR-04 (Xác thực BHYT trực tuyến):** Hệ thống phải gửi yêu cầu tra cứu tự động sang cổng giám định BHYT của BHXH để kiểm tra thời hạn và thông tin hiệu lực của thẻ BHYT.
- **FR-05 (Ghi nhận sinh hiệu):** Hệ thống phải cung cấp giao diện cho phép Điều dưỡng cập nhật mạch, nhiệt độ, huyết áp, chiều cao, cân nặng, SpO2 và tự động tính chỉ số BMI.
- **FR-06 (Bệnh án điện tử ngoại trú):** Hệ thống phải hiển thị toàn bộ lịch sử khám bệnh, đơn thuốc cũ, và kết quả cận lâm sàng trước đó của bệnh nhân trên giao diện khám bệnh của Bác sĩ.
- **FR-07 (Chẩn đoán mã ICD-10):** Hệ thống phải hỗ trợ bác sĩ tìm kiếm nhanh chẩn đoán theo tên bệnh hoặc mã ICD-10 và lưu trữ mã chẩn đoán chính xác vào hồ sơ bệnh án.
- **FR-08 (Chỉ định dịch vụ thông minh):** Hệ thống phải cho phép Bác sĩ lựa chọn chỉ định xét nghiệm, chẩn đoán hình ảnh từ danh mục kỹ thuật và tự động in phiếu chỉ định kèm mã vạch (Barcode).
- **FR-09 (Kê đơn thuốc điện tử):** Hệ thống phải cho phép Bác sĩ kê đơn thuốc, tự động gợi ý liều dùng dựa trên độ tuổi, cân nặng và kiểm tra tính sẵn có của thuốc trong kho dược bệnh viện.
- **FR-10 (Cảnh báo tương tác thuốc):** Hệ thống phải tự động đối chiếu các loại thuốc trong đơn đang kê với tiền sử dị ứng và các thuốc khác trong đơn để cảnh báo tương tác thuốc có hại (từ nhẹ đến nguy kịch).
- **FR-11 (Gửi chỉ định cận lâm sàng):** Hệ thống phải tự động đồng bộ y lệnh cận lâm sàng từ phòng khám ngoại trú/nội trú đến phân hệ LIS và PACS của phòng chuyên môn.
- **FR-12 (Tự động cập nhật kết quả LIS):** Hệ thống phải tự động thu nhận kết quả xét nghiệm định lượng từ máy phân tích sinh hóa/huyết học qua giao thức HL7 và cập nhật trực tiếp vào bệnh án.
- **FR-13 (Liên kết hình ảnh PACS):** Hệ thống phải nhúng liên kết xem hình ảnh DICOM chất lượng cao từ máy chủ PACS vào giao diện bệnh án để bác sĩ lâm sàng truy cập nhanh.
- **FR-14 (Quản lý buồng giường nội trú):** Hệ thống phải cung cấp sơ đồ trực quan thể hiện trạng thái (đang sử dụng, trống, chờ vệ sinh) của từng giường bệnh tại các khoa nội trú.
- **FR-15 (Ghi nhận y lệnh điều trị nội trú):** Hệ thống phải cho phép Bác sĩ lập y lệnh hàng ngày cho bệnh nhân nội trú bao gồm thuốc điều trị, dịch truyền, chế độ dinh dưỡng và cấp độ chăm sóc.
- **FR-16 (Xử lý viện phí tự động):** Hệ thống phải tự động gom toàn bộ chi phí phát sinh (tiền khám, phí xét nghiệm, thuốc sử dụng, tiền giường) thành một hóa đơn thanh toán tổng hợp.
- **FR-17 (Quyết toán BHYT):** Hệ thống phải tự động tính toán số tiền được quỹ BHYT chi trả theo tỷ lệ hưởng của bệnh nhân và cập nhật số tiền thực tế bệnh nhân phải tự chi trả.
- **FR-18 (Quản lý tạm ứng nội trú):** Hệ thống phải theo dõi số tiền tạm ứng của bệnh nhân điều trị nội trú, tự động trừ dần chi phí phát sinh hàng ngày và hỗ trợ hoàn ứng khi xuất viện.
- **FR-19 (Cấp phát thuốc theo đơn):** Hệ thống phải hiển thị đơn thuốc đã thanh toán tại quầy dược, hỗ trợ Dược sĩ quét mã hóa đơn để xác nhận xuất thuốc và trừ số lượng tồn kho tương ứng.
- **FR-20 (Cảnh báo hạn dùng và tồn kho):** Hệ thống phải gửi thông báo tự động cho nhân viên kho dược khi thuốc sắp hết hạn (dưới 6 tháng) hoặc số lượng tồn kho giảm xuống dưới ngưỡng an toàn tối thiểu.
- **FR-21 (Liên thông cổng Dược quốc gia):** Hệ thống phải tự động truyền dữ liệu đơn thuốc điện tử đã được bác sĩ ký số lên Cổng đơn thuốc quốc gia của Bộ Y tế.
- **FR-22 (Xuất báo cáo tài chính & chuyên môn):** Hệ thống phải cho phép kết xuất các báo cáo doanh thu viện phí, thống kê số lượng bệnh nhân theo chuyên khoa, và báo cáo sử dụng dược phẩm dưới dạng Excel/PDF.
- **FR-23 (Thanh toán trực tuyến - Online Payment Integration):** Hệ thống phải tích hợp cổng thanh toán trực tuyến (VNPay, Momo, thẻ nội địa/quốc tế) cho phép bệnh nhân đóng phí khám và tạm ứng viện phí từ xa.
- **FR-24 (Ký số hồ sơ bệnh án y khoa - Digital Signature):** Hệ thống phải cho phép Bác sĩ thực hiện ký số trực tiếp trên Hồ sơ bệnh án điện tử (EMR) và kết quả chẩn đoán hình ảnh để đảm bảo tính pháp lý.
- **FR-25 (Quản lý phiên bản bệnh án - EMR Versioning):** Hệ thống phải ghi nhận lịch sử thay đổi và phiên bản của bệnh án điện tử mỗi khi bác sĩ cập nhật thông tin sau khi bệnh án đã được mở lại.
- **FR-26 (Cảnh báo sinh mạng xét nghiệm - Critical Value Alerts):** Hệ thống phải tự động phát hiện kết quả xét nghiệm cận lâm sàng vượt ngưỡng sinh mạng và ngay lập tức gửi cảnh báo đỏ cho Bác sĩ điều trị.
- **FR-27 (Gửi thông báo đa kênh tự động - Multi-channel Notifications):** Hệ thống phải tự động gửi SMS/Email/Push Notification cho bệnh nhân khi có lịch hẹn mới, kết quả xét nghiệm sẵn sàng hoặc thông báo hoàn tất đóng viện phí.

---

## 9. Danh sách Yêu cầu phi chức năng (Non-functional Requirements - Tối thiểu 10 NFRs)

- **NFR-01 (Bảo mật thông tin - Security):** Toàn bộ dữ liệu bệnh án điện tử (EMR) và thông tin cá nhân của bệnh nhân phải được mã hóa khi lưu trữ (AES-256) và truyền tải (TLS 1.3). Hệ thống phải tuân thủ các quy định bảo mật thông tin y tế như tiêu chuẩn HIPAA.
- **NFR-02 (Độ tin cậy & Sẵn sàng - Availability):** Hệ thống phải hoạt động ổn định 24/7/365 với thời gian hoạt động liên tục (Uptime) tối thiểu đạt 99.99%. Có giải pháp dự phòng nóng (Failover) để đảm bảo hệ thống không bị gián đoạn quá 5 phút khi xảy ra sự cố phần cứng.
- **NFR-03 (Hiệu năng & Thời gian phản hồi - Performance):** Thời gian phản hồi cho các tác vụ tìm kiếm bệnh nhân, lưu bệnh án và tải đơn thuốc phải dưới 1.0 giây. Thời gian tải hình ảnh X-quang/CT dạng nén từ PACS về màn hình bác sĩ lâm sàng không quá 3.0 giây.
- **NFR-04 (Khả năng chịu tải - Scalability):** Hệ thống phải hỗ trợ tối thiểu 1,000 người dùng nội bộ sử dụng đồng thời (Bác sĩ, điều dưỡng, thu ngân) và 10,000 người dùng ngoại bộ truy cập cổng thông tin bệnh nhân cùng lúc mà không làm suy giảm hiệu năng.
- **NFR-05 (Khả năng tích hợp - Interoperability):** Hệ thống phải hỗ trợ đầy đủ tiêu chuẩn HL7 (Health Level Seven) FHIR để sẵn sàng kết nối trao đổi dữ liệu với các bệnh viện khác và hệ thống quản lý của Bộ Y tế.
- **NFR-06 (Tính dễ sử dụng - Usability):** Giao diện của Bác sĩ và Điều dưỡng phải được tối ưu hóa cho thao tác nhanh bằng bàn phím (hỗ trợ phím tắt chuyển tab, chọn nhanh danh mục) để giảm thiểu thời gian thao tác máy tính khi đang khám bệnh.
- **NFR-07 (Khả năng sao lưu và phục hồi - Disaster Recovery):** Hệ thống tự động sao lưu dữ liệu thay đổi (Incremental Backup) mỗi 30 phút và sao lưu toàn bộ (Full Backup) vào 01:00 hàng ngày. Mục tiêu thời gian phục hồi (RTO) tối đa 1 giờ và mục tiêu điểm phục hồi (RPO) dưới 15 phút.
- **NFR-08 (Tính toàn vẹn dữ liệu - Data Integrity):** Hệ thống phải áp dụng cơ chế khóa dữ liệu (Database Transaction Lock) để đảm bảo không xảy ra hiện tượng xung đột dữ liệu khi hai dược sĩ cùng xuất một lô thuốc, hoặc bác sĩ và thu ngân cùng cập nhật hóa đơn tại một thời điểm.
- **NFR-09 (Lưu vết lịch sử - Audit Trail):** Mọi hành động thêm, sửa, xóa thông tin bệnh án, đơn thuốc, chỉ định cận lâm sàng và các giao dịch tài chính phải được lưu log chi tiết (gồm: tài khoản thực hiện, thời gian, IP máy trạm, giá trị trước và sau khi thay đổi). Log này không được phép sửa đổi hoặc xóa bởi bất kỳ người dùng nào, kể cả Quản trị viên hệ thống.
- **NFR-10 (Tính tương thích - Compatibility):** Hệ thống ứng dụng Web nội bộ phải hoạt động tốt trên các trình duyệt hiện đại (Chrome, Edge, Safari) mà không yêu cầu cài đặt thêm plugin phức tạp. Ứng dụng di động dành cho bệnh nhân phải chạy mượt mà trên cả iOS (phiên bản từ 14.0) và Android (phiên bản từ 10.0).

---

## 10. Đề xuất Quy tắc nghiệp vụ (Business Rules - Tối thiểu 20 BRs)
Các quy tắc này phản ánh đúng thực tế vận hành chặt chẽ của một Bệnh viện Đa khoa:

1. **BR-01 (Quy tắc Ưu tiên Khám bệnh):** Thứ tự gọi khám tại phòng khám ngoại trú luôn được ưu tiên theo thứ tự: Bệnh nhân cấp cứu > Trẻ em dưới 6 tuổi, người già từ 80 tuổi trở lên, phụ nữ mang thai trên 8 tháng > Bệnh nhân đặt lịch khám trực tuyến đúng giờ hẹn > Bệnh nhân đăng ký khám thường trong ngày.
2. **BR-02 (Xác thực BHYT):** Thông tin thẻ BHYT chỉ được chấp nhận thanh toán bảo hiểm khi kết quả tra cứu cổng giám định BHXH trả về trạng thái "Hợp lệ" và các thông tin Họ tên, Ngày sinh, Giới tính khớp hoàn toàn với giấy tờ tùy thân có ảnh của bệnh nhân.
3. **BR-03 (Chỉ định CLS trước thanh toán):** Ngoại trừ trường hợp cấp cứu, bệnh nhân diện tự chi trả chỉ được phép thực hiện các dịch vụ cận lâm sàng (xét nghiệm, siêu âm, chụp X-quang) sau khi hệ thống ghi nhận trạng thái "Đã thanh toán" cho các chỉ định đó.
4. **BR-04 (Hủy chỉ định CLS):** Một chỉ định cận lâm sàng chỉ có thể được bác sĩ hủy hoặc sửa đổi trên hệ thống khi phòng chức năng lâm sàng chưa thực hiện thao tác tiếp nhận mẫu bệnh phẩm hoặc tiếp nhận bệnh nhân chụp chiếu.
5. **BR-05 (Cam kết chi trả ngoài BHYT):** Khi bác sĩ kê các thuốc hoặc chỉ định các kỹ thuật nằm ngoài danh mục chi trả của BHYT đối với bệnh nhân khám diện BHYT, hệ thống yêu cầu in Phiếu cam kết tự chi trả và phải có chữ ký của bệnh nhân/người nhà trước khi bác sĩ có thể ký duyệt chỉ định.
6. **BR-06 (Thời hạn đơn thuốc ngoại trú):** Đơn thuốc ngoại trú điều trị bệnh cấp tính chỉ được phép kê tối đa 7 ngày sử dụng. Đối với bệnh mãn tính (tăng huyết áp, đái tháo đường...), đơn thuốc được kê tối đa 30 ngày và bắt buộc phải đi kèm lịch hẹn tái khám trước hoặc đúng ngày hết thuốc.
7. **BR-07 (Khóa đơn thuốc tương tác nguy kịch):** Khi bác sĩ kê đơn thuốc chứa cặp thuốc có tương tác chống chỉ định ở mức độ "Nguy kịch" (Contraindicated / Severe), hệ thống sẽ chặn không cho ký đơn thuốc, yêu cầu bác sĩ phải thay đổi thuốc hoặc nhập mã phê duyệt hội chẩn chuyên môn của Trưởng khoa lâm sàng.
8. **BR-08 (Giới hạn kê đơn kháng sinh ngoại trú):** Đơn thuốc kháng sinh ngoại trú không được vượt quá 7 ngày sử dụng và bắt buộc phải có chẩn đoán bệnh liên quan đến nhiễm khuẩn (mã ICD-10 tương ứng).
9. **BR-09 (Tạm ứng trước khi nhập viện):** Bệnh nhân chỉ được cấp phòng và giường bệnh nội trú sau khi nhân viên thu ngân hoàn thành việc thu tiền tạm ứng nội trú theo định mức quy định của từng khoa (ngoại trừ trường hợp cấp cứu).
10. **BR-10 (Cảnh báo cạn tiền tạm ứng):** Khi số dư tài khoản tạm ứng nội trú của bệnh nhân giảm xuống dưới mức 1,000,000 VNĐ đối với khoa thường hoặc dưới 3,000,000 VNĐ đối với khoa Hồi sức tích cực (ICU), hệ thống tự động gửi tin nhắn SMS cảnh báo nộp thêm tiền đến người nhà bệnh nhân và hiển thị cảnh báo đỏ trên sơ đồ buồng giường của Điều dưỡng.
11. **BR-11 (Quy trình Xuất viện):** Bệnh nhân nội trú chỉ được phép làm thủ tục xuất viện khi có đủ 3 điều kiện trên hệ thống: Bác sĩ điều trị đã hoàn thành và ký số "Tóm tắt bệnh án xuất viện"; Đã kê đơn thuốc xuất viện (nếu có); Nhân viên thu ngân đã hoàn thành việc đối soát tài chính và xác nhận số dư tài khoản viện phí bằng 0 hoặc dương (không nợ tiền).
12. **BR-12 (Điều kiện cấp phát thuốc):** Bộ phận Dược chỉ được xuất kho lẻ và bàn giao thuốc cho bệnh nhân khi trạng thái đơn thuốc trên hệ thống hiển thị là "Đã thanh toán viện phí" (đối với bệnh nhân tự chi trả) hoặc "Đã duyệt BHYT" (đối với bệnh nhân diện BHYT).
13. **BR-13 (Bàn giao tủ thuốc trực khoa):** Tủ thuốc trực cấp cứu tại các khoa nội trú phải được kiểm kê bàn giao giữa các ca trực (3 lần/ngày). Mọi chênh lệch số lượng thực tế so với số liệu tồn kho hệ thống phải được ghi nhận biên bản gửi Điều dưỡng trưởng khoa và khóa chức năng xuất thuốc tủ trực cho đến khi chênh lệch được xử lý.
14. **BR-14 (Nguyên tắc Xuất kho Dược):** Hệ thống quản lý kho dược phải áp dụng nguyên tắc FIFO (First In, First Out - Nhập trước xuất trước) và FEFO (First Expired, First Out - Hết hạn trước xuất trước) khi tự động đề xuất lô thuốc để cấp phát hoặc xuất kho lẻ.
15. **BR-15 (Quy chế Cấp cứu khẩn cấp):** Bệnh nhân diện Cấp cứu khẩn cấp được phép thực hiện tất cả các dịch vụ kỹ thuật, phẫu thuật, thủ thuật và sử dụng thuốc mà không cần thực hiện bất kỳ bước thanh toán hay xác thực thông tin hành chính nào trước đó. Toàn bộ chi phí sẽ được ghi nợ vào mã hồ sơ tạm thời và hoàn thiện thanh toán trong vòng 24 giờ sau khi bệnh nhân ổn định.
16. **BR-16 (Quyền duyệt kết quả cận lâm sàng):** Chỉ có bác sĩ chẩn đoán hình ảnh hoặc bác sĩ/trưởng phòng xét nghiệm sở hữu chứng chỉ hành nghề phù hợp mới được quyền ký duyệt kết quả cận lâm sàng cuối cùng lên hệ thống. Kỹ thuật viên thực hiện chỉ có quyền nhập kết quả thô và ghi chú kỹ thuật.
17. **BR-17 (Hủy hóa đơn viện phí):** Hóa đơn tài chính (hóa đơn điện tử) đã xuất cho bệnh nhân chỉ được phép hủy trên hệ thống khi có biên bản đồng thuận hủy hóa đơn có chữ ký xác nhận của bệnh nhân, thủ quỹ bệnh viện và Trưởng phòng Tài chính kế toán.
18. **BR-18 (Quy định Chuyển tuyến BHYT):** Giấy chuyển tuyến BHYT giấy của bệnh nhân chỉ có giá trị áp dụng trên hệ thống nếu ngày tiếp nhận nằm trong thời hạn ghi trên giấy chuyển tuyến và mã cơ sở khám chữa bệnh ban đầu khớp với dữ liệu đăng ký thẻ.
19. **BR-19 (Khóa bệnh án nội trú):** Bệnh án điện tử của bệnh nhân điều trị nội trú sẽ bị hệ thống tự động khóa và chuyển sang trạng thái lưu trữ (chỉ đọc) sau 24 giờ kể từ thời điểm nhân viên thu ngân thực hiện giao dịch quyết toán xuất viện thành công. Mọi yêu cầu chỉnh sửa sau đó phải được trình Ban Giám đốc phê duyệt trực tiếp trên hệ thống.
20. **BR-20 (Kiểm kê định kỳ kho dược):** Hệ thống quản lý kho dược sẽ khóa toàn bộ chức năng tạo phiếu nhập/xuất kho từ 22:00 ngày cuối cùng của tháng đến 04:00 ngày đầu tiên của tháng kế tiếp để phục vụ công tác đối soát và kiểm kê kho định kỳ của bệnh viện.
21. **BR-21 (Huỷ lịch hẹn trực tuyến muộn):** Bệnh nhân đặt lịch khám trực tuyến bắt buộc phải check-in tại Kiosk hoặc quầy tiếp đón ít nhất 15 phút trước giờ hẹn khám. Quá thời gian này, hệ thống sẽ tự động hủy lịch hẹn, giải phóng slot và gửi thông báo qua App.
22. **BR-22 (Chữ ký số hợp lệ cho BHYT):** Toàn bộ dữ liệu của đợt khám chữa bệnh chỉ được phép truyền gửi sang Cổng giám định BHYT của BHXH khi hồ sơ bệnh án điện tử và các kết quả cận lâm sàng tương ứng đã được ký số hợp lệ bởi Bác sĩ điều trị và Giám đốc chuyên môn.
23. **BR-23 (Quy trình xử lý Cảnh báo sinh mạng):** Khi máy xét nghiệm trả về kết quả thuộc danh mục "Ngưỡng nguy kịch sinh mạng" (Critical/Panic Value), hệ thống bắt buộc Kỹ thuật viên phải kiểm duyệt và ấn nút phát thông báo khẩn cấp cho Bác sĩ điều trị trong vòng tối đa 5 phút. Nhật ký thời gian thông báo và xác nhận của bác sĩ sẽ được lưu vết pháp lý.
24. **BR-24 (Giới hạn truy cập bệnh án đã khóa):** Sau khi hồ sơ bệnh án điện tử đã khóa tự động (theo BR-19), bất kỳ hành động mở khóa nào của Ban Giám đốc phê duyệt chỉ được mở quyền ghi cho Bác sĩ điều trị trong vòng tối đa 4 giờ. Sau 4 giờ hệ thống sẽ tự động tái khóa bệnh án và lưu lại phiên bản mới nhất.

---

## 11. Danh sách User Stories (Tối thiểu 15 User Stories)

### Phân hệ Đăng ký & Tiếp đón
1. **US-01 (Actor: Bệnh nhân)**
   - **As a** Bệnh nhân ngoại trú,
   - **I want to** chọn chuyên khoa khám, bác sĩ điều trị và khung giờ hẹn mong muốn thông qua ứng dụng di động của bệnh viện,
   - **So that** tôi có thể chủ động sắp xếp thời gian khám và không phải xếp hàng chờ đợi lấy số tiếp đón tại quầy vào buổi sáng.

2. **US-02 (Actor: Nhân viên Tiếp đón)**
   - **As a** Nhân viên Tiếp đón,
   - **I want to** quét mã QR trên thẻ Căn cước công dân gắn chíp của bệnh nhân đến khám,
   - **So that** tôi có thể tự động điền nhanh các thông tin hành chính (Họ tên, ngày sinh, số định danh, địa chỉ) vào hồ sơ bệnh nhân mới mà không cần nhập liệu thủ công bằng tay.

3. **US-03 (Actor: Nhân viên Tiếp đón)**
   - **As a** Nhân viên Tiếp đón,
   - **I want to** truy xuất thông tin hiệu lực thẻ BHYT trực tiếp từ cổng giám định bảo hiểm xã hội bằng cách quét mã vạch trên thẻ hoặc quét ứng dụng VssID,
   - **So that** tôi có thể xác định ngay lập tức tình trạng hợp lệ của thẻ và mức hưởng bảo hiểm của bệnh nhân ngay tại thời điểm tiếp nhận.

### Phân hệ Khám bệnh Ngoại trú
4. **US-04 (Actor: Điều dưỡng phòng khám)**
   - **As a** Điều dưỡng phòng khám ngoại trú,
   - **I want to** cập nhật các thông số sinh hiệu của bệnh nhân (nhiệt độ, huyết áp, mạch, SpO2) vào hệ thống ngay khi đo xong tại bàn sàng lọc,
   - **So that** bác sĩ ngồi trong phòng khám có thể nắm được thể trạng ban đầu của bệnh nhân trước khi gọi bệnh nhân vào khám lâm sàng.

5. **US-05 (Actor: Bác sĩ)**
   - **As a** Bác sĩ khám ngoại trú,
   - **I want to** xem biểu đồ diễn tiến lịch sử các kết quả xét nghiệm huyết học và đơn thuốc cũ của bệnh nhân trên cùng một màn hình,
   - **So that** tôi có thể đánh giá chính xác xu hướng tiến triển bệnh và đưa ra phác đồ điều trị phù hợp nhất.

6. **US-06 (Actor: Bác sĩ)**
   - **As a** Bác sĩ khám bệnh,
   - **I want to** nhận cảnh báo đỏ từ hệ thống khi kê đơn thuốc có chứa hoạt chất gây tương tác nguy hại nghiêm trọng với các thuốc khác trong đơn hoặc với tiền sử dị ứng thuốc của bệnh nhân,
   - **So that** tôi có thể kịp thời thay thế bằng loại thuốc khác an toàn hơn cho người bệnh.

### Phân hệ Cận lâm sàng (LIS/PACS)
7. **US-07 (Actor: Bác sĩ)**
   - **As a** Bác sĩ khám bệnh,
   - **I want to** xem hình ảnh chụp X-quang/CT chất lượng cao thông qua một liên kết mở trình xem PACS tích hợp ngay trên bệnh án điện tử,
   - **So that** tôi có thể chẩn đoán tổn thương trực quan mà không cần chờ đợi bệnh nhân mang phim in vật lý quay lại phòng khám.

8. **US-08 (Actor: Kỹ thuật viên Cận lâm sàng)**
   - **As a** Kỹ thuật viên Xét nghiệm,
   - **I want** hệ thống tự động tiếp nhận mã Barcode của ống nghiệm bệnh phẩm và tự động đổ kết quả đo từ các máy phân tích sinh hóa vào hồ sơ bệnh nhân trên hệ thống,
   - **So that** tôi có thể tiết kiệm thời gian nhập liệu thủ công và loại bỏ 100% sai sót do gõ nhầm số liệu.

### Phân hệ Quản lý Viện phí & Thanh toán
9. **US-09 (Actor: Nhân viên Thu ngân)**
   - **As a** Nhân viên Thu ngân,
   - **I want** hệ thống tự động liệt kê và phân tách rõ ràng các khoản chi phí tự chi trả, chi phí được BHYT đồng chi trả và chi phí của bảo hiểm bảo lãnh tư nhân,
   - **So that** tôi có thể giải thích chi tiết hóa đơn cho bệnh nhân và hoàn tất giao dịch thu tiền nhanh chóng.

10. **US-10 (Actor: Bệnh nhân)**
    - **As a** Người nhà bệnh nhân nội trú,
    - **I want to** thanh toán các khoản tiền tạm ứng viện phí định kỳ thông qua cổng thanh toán trực tuyến trên điện thoại di động (ứng dụng ngân hàng, ví điện tử),
    - **So that** tôi không phải di chuyển xuống quầy thu ngân của tòa nhà để xếp hàng đóng tiền mặt.

### Phân hệ Quản lý Nội trú
11. **US-11 (Actor: Điều dưỡng nội trú)**
    - **As a** Điều dưỡng khoa Nội,
    - **I want to** cập nhật trạng thái giường bệnh (Đang nằm điều trị, Đang trống, Đang chờ dọn dẹp) trên sơ đồ khoa phòng tương tác trực quan,
    - **So that** bộ phận tiếp đón cấp cứu có thể nắm bắt chính xác khả năng tiếp nhận bệnh nhân điều trị nội trú của khoa.

12. **US-12 (Actor: Bác sĩ điều trị)**
    - **As a** Bác sĩ điều trị nội trú,
    - **I want to** sao chép nhanh (Clone) y lệnh điều trị của ngày hôm trước cho bệnh nhân đang trong giai đoạn điều trị ổn định,
    - **So that** tôi có thể giảm thời gian thao tác gõ y lệnh hàng ngày cho các ca bệnh mãn tính nằm viện dài ngày.

### Phân hệ Quản lý Dược & Kho dược
13. **US-13 (Actor: Dược sĩ quầy phát thuốc)**
    - **As a** Dược sĩ cấp phát thuốc ngoại trú,
    - **I want to** quét mã QR trên hóa đơn của bệnh nhân để tự động hiển thị danh sách các thuốc cần phát và chỉ rõ vị trí ô kệ chứa thuốc đó trong kho lẻ quầy thuốc,
    - **So that** tôi soạn thuốc chính xác, nhanh chóng, giảm thiểu tối đa thời gian chờ nhận thuốc của bệnh nhân.

14. **US-14 (Actor: Dược sĩ quản lý kho)**
    - **As a** Dược sĩ quản lý kho tổng,
    - **I want to** nhận báo cáo danh sách tất cả các loại thuốc có hạn sử dụng dưới 6 tháng hoặc số lượng tồn thực tế dưới định mức tối thiểu được định cấu hình,
    - **So that** tôi có kế hoạch điều phối đổi trả nhà cung cấp hoặc làm đề xuất mua sắm bổ sung kịp thời, đảm bảo bệnh viện không bị thiếu thuốc điều trị.

### Phân hệ Báo cáo & Dashboard Quản trị
15. **US-15 (Actor: Ban Giám đốc)**
    - **As a** Giám đốc Bệnh viện,
    - **I want to** xem dashboard trực quan cập nhật thời gian thực về công suất sử dụng giường bệnh của từng khoa lâm sàng và doanh thu tích lũy trong ngày,
    - **So that** tôi có thể đánh giá hiệu quả vận hành của bệnh viện và đưa ra các quyết định điều phối nhân lực bác sĩ/điều dưỡng hoặc tối ưu hóa nguồn lực buồng bệnh kịp thời.

### Phân hệ Thông báo & Tích hợp nâng cao
16. **US-16 (Actor: Bệnh nhân)**
    - **As a** Bệnh nhân đang chờ khám tại nhà,
    - **I want to** nhận tin nhắn SMS thông báo tự động khi kết quả xét nghiệm máu của tôi đã có sẵn trên cổng thông tin trực tuyến,
    - **So that** tôi có thể truy cập xem ngay lập tức mà không cần tốn thời gian di chuyển sớm đến phòng khám để đợi lấy kết quả giấy.
17. **US-17 (Actor: Bác sĩ)**
    - **As a** Bác sĩ lâm sàng đang bận khám bệnh nhân khác,
    - **I want to** nhận một cảnh báo âm thanh và tin nhắn đẩy khẩn cấp trên màn hình khi hệ thống phát hiện kết quả xét nghiệm Kali máu của một bệnh nhân khác tôi đang quản lý chạm ngưỡng nguy kịch sinh mạng (ví dụ: > 6.5 mmol/L),
    - **So that** tôi có thể lập tức ra y lệnh xử trí cấp cứu khẩn cấp để đảm bảo an toàn tính mạng cho người bệnh.
18. **US-18 (Actor: Bác sĩ)**
    - **As a** Bác sĩ điều trị ngoại trú,
    - **I want to** thực hiện ký số điện tử (Digital Signature) vào đơn thuốc và kết quả chẩn đoán hình ảnh ngay sau khi hoàn thành kết luận,
    - **So that** đơn thuốc được tự động liên thông lên Cổng đơn thuốc quốc gia và hợp lệ pháp lý cho bệnh nhân nhận thuốc bảo hiểm.
