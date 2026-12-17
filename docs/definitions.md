# Định nghĩa
## 1. Thuật ngữ nghiệp vụ     ← hàng đi, bao gửi đi, CT, TV
## 2. Mô tả dữ liệu theo nhóm

### 2.1. Nhóm Hàng đi

**Nguồn:** Dữ liệu thao tác gửi hàng của HUB, lấy mỗi ngày một lần. Dữ liệu trong repo là dữ liệu mô phỏng.

#### Phần 1. Mô tả cột

**Dữ liệu thô: 1 dòng = ?** (1 đơn hoặc 1 bao). Các cột khác của file gốc không dùng trong báo cáo.

| Cột | Kiểu dữ liệu | Ý nghĩa | Ví dụ |
| --- | --- | --- | --- |
| Mã vận đơn (MVĐ) | VARCHAR(20) | Mã định danh của dòng. Dòng đơn là dãy số; dòng bao là mã bao, bắt đầu bằng chữ B. | `862900000001`, `B000000001` |
| Thuộc mã bao | VARCHAR(20), cho phép trống | Mã bao đang chứa đơn này. Trống nếu dòng là một bao, hoặc là kiện lẻ chưa đóng bao. | `B000000001` |
| Bưu cục thao tác | NVARCHAR(100) | HUB thực hiện thao tác gửi; dòng thuộc HUB nào thì tính cho HUB đó. | `(HCM) HUB 2` |
| Thời gian thao tác | DATETIME2(0) | Thời điểm quét. Một ca chạy từ 08:00 ngày N-1 đến 07:59 ngày N, và được tính là ngày báo cáo N-1. | `2026-12-16 13:06:12` |

**Các loại dòng trong dữ liệu:**

| Loại dòng | MVĐ | Thuộc mã bao |
| --- | --- | --- |
| Đơn trong bao | dãy số | có mã bao |
| Dòng bao | mã bắt đầu bằng B | trống |
| Kiện lẻ | dãy số | trống |

Mỗi bao đầy được quét thêm một lần để niêm phong, nên sinh ra một dòng bao nằm ngay sau các đơn của nó.

#### Phần 2. Logic tính toán cho báo cáo

**Bước làm sạch:** bỏ dòng trùng MVĐ trong từng HUB (cùng MVĐ ở hai HUB khác nhau thì giữ cả hai - Vì một đơn có thể đi qua nhiều HUB, và mỗi HUB đều có thao tác gửi thật của nó.).

**Kết quả: 1 dòng = 1 HUB × 1 ngày.** Tính các trường gốc trước, trường dẫn xuất sau.

**Bước A. Đếm trực tiếp từ dữ liệu thô**

| Trường | Ý nghĩa | Công thức | Dựa vào |
| --- | --- | --- | --- |
| Tổng dòng | Tổng số dòng của HUB, gồm đơn và bao | Đếm MVĐ | cột MVĐ |
| Bao | Số bao HUB đã đóng | Đếm số mã bao khác nhau, không tính ô trống | cột Thuộc mã bao |
| Đơn trong bao | Số đơn đã nằm trong bao | Đếm dòng có Thuộc mã bao có giá trị | cột Thuộc mã bao |

**Bước B. Tính từ kết quả Bước A**

| Trường | Ý nghĩa | Công thức | Dựa vào |
| --- | --- | --- | --- |
| Kiện lẻ | Số đơn không vào bao nào | Tổng dòng − Bao − Đơn trong bao | Tổng dòng, Bao, Đơn trong bao |
| Số đơn gửi | Số đơn thật HUB gửi đi, không tính bao | Đơn trong bao + Kiện lẻ | Đơn trong bao, Kiện lẻ |

**Bước C. Tính từ kết quả Bước B**

| Trường | Ý nghĩa | Công thức | Dựa vào |
| --- | --- | --- | --- |
| Đơn/Bao | Số đơn trung bình trong một bao | Đơn trong bao / Bao | Đơn trong bao, Bao |

**Kiểm tra:** Số đơn gửi = Tổng dòng − Bao; Kiện lẻ không âm; Bao bằng số dòng có MVĐ bắt đầu bằng chữ B.
## 3. Công thức chỉ số        ← bảng KPI
