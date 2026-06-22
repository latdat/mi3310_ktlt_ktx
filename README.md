# Hệ Thống Quản Lý Ký Túc Xá - HUST 

Đây là một chương trình quản lý ký túc xá được viết bằng Python, sử dụng giao diện dòng lệnh (CLI) và lưu trữ dữ liệu dưới định dạng JSON. Hệ thống cung cấp các chức năng toàn diện để quản lý sinh viên, phòng ở, hóa đơn điện nước và cơ sở vật chất. Đặc biệt, dự án có áp dụng các cấu trúc dữ liệu và giải thuật cơ bản như Quick Sort, Merge Sort, Binary Search và Hash Table.

## Cấu trúc thư mục và Modules

- **`main.py`**: Điểm neo của chương trình (Entry point), chứa menu chính và xử lý tương tác người dùng.
- **`student_manager.py`**: Quản lý thông tin sinh viên (Thêm, sửa, xóa, sắp xếp).
- **`room_manager.py`**: Quản lý phòng ở (Xếp phòng, chuyển phòng, thêm phòng).
- **`invoice_manager.py`**: Quản lý hóa đơn (Lập hóa đơn điện/nước, thanh toán, tra cứu).
- **`facility_manager.py`**: Quản lý cơ sở vật chất (Báo hỏng, cập nhật trạng thái sửa chữa, thêm thiết bị).
- **`search_service.py`**: Dịch vụ tìm kiếm (Binary Search, Hash Table, lọc phòng).
- **`report_service.py`**: Dịch vụ thống kê (Tỉ lệ lấp đầy, doanh thu theo tháng).
- **`display_service.py`**: Hỗ trợ hiển thị dữ liệu ra màn hình console trực quan.
- **`utils.py`**: Các hàm tiện ích dùng chung (như đọc/ghi file JSON).
- **`data/`**: Thư mục lưu trữ cơ sở dữ liệu (`students.json`, `rooms.json`, `invoices.json`, `facilities.json`).

## Các chức năng chính

### 1. Quản lý Sinh viên
- Xem danh sách sinh viên hiện tại.
- Thêm, Cập nhật thông tin và Xóa sinh viên.
- Sắp xếp sinh viên theo tên (Sử dụng giải thuật **Merge Sort**).
- Sắp xếp sinh viên theo mã sinh viên (Sử dụng giải thuật **QuickSort**).

### 2. Quản lý Phòng ở
- Xem trạng thái của tất cả các phòng (Số giường trống, loại phòng, v.v.).
- Xếp phòng cho sinh viên mới.
- Chuyển phòng cho sinh viên sang phòng khác.
- Thêm phòng ở mới vào hệ thống.

### 3. Quản lý Hóa đơn & Điện nước
- Lập hóa đơn hàng tháng dựa trên chỉ số điện nước.
- Cập nhật trạng thái thanh toán của hóa đơn.
- Tra cứu lịch sử hóa đơn theo phòng, tháng, năm.

### 4. Quản lý Cơ sở vật chất
- Xem danh sách thiết bị theo từng phòng.
- Sinh viên/Quản lý báo hỏng thiết bị.
- Cập nhật trạng thái sửa chữa (Đang chờ, Đã sửa xong).
- Thêm thiết bị mới vào phòng.

### 5. Tìm kiếm & Tra cứu
- Tìm sinh viên theo mã sinh viên bằng **Binary Search** (Tìm kiếm nhị phân).
- Tìm sinh viên theo mã sinh viên bằng **Hash Table** (Bảng băm).
- Lọc phòng theo các tiêu chí (Giới tính, Loại phòng, Phòng còn chỗ).

### 6. Thống kê & Báo cáo
- Báo cáo tỉ lệ lấp đầy ký túc xá (Số giường đã thuê / Tổng số giường).
- Thống kê doanh thu theo tháng/năm.

## Hướng dẫn cài đặt và chạy chương trình

1. Đảm bảo bạn đã cài đặt **Python 3.x** trên máy tính.
2. Mở terminal hoặc command prompt.
3. Di chuyển đến thư mục chứa dự án (nơi bạn vừa clone hoặc giải nén):
   ```bash
   cd duong-dan-den-thu-muc/Project_MI3310
   ```
4. Chạy file `main.py` để khởi động hệ thống:
   ```bash
   python main.py
   ```
5. Điều hướng qua các menu bằng cách nhập các chữ số tương ứng (1, 2, 3...) và nhấn `Enter`.

## Lưu trữ dữ liệu và Lập trình phòng ngừa
- Dữ liệu được lưu trữ trực tiếp dưới dạng file văn bản `.json` trong thư mục `data/`.
- Khi chọn phím `0` ở Menu chính để thoát chương trình, hệ thống sẽ tự động lưu lại toàn bộ các thay đổi vào file để bảo toàn dữ liệu cho lần chạy tiếp theo.
- Hệ thống áp dụng các kỹ thuật **Lập trình phòng ngừa** (Defensive Programming) để bắt và xử lý ngoại lệ, đảm bảo chương trình không bị gián đoạn khi người dùng nhập sai dữ liệu.

## Dữ liệu mẫu (Sample Data)
Hệ thống đã được thiết lập sẵn một tập dữ liệu mẫu trong thư mục `data/` để người dùng có thể trải nghiệm ngay các tính năng:
- **`students.json`**: Danh sách sinh viên mẫu gồm `student_id` (Mã SV), `name` (Họ tên), `phone` (SĐT), `room_number` (Phòng đang ở).
- **`rooms.json`**: Danh sách các phòng (Phân loại Nam/Nữ, Thường/Dịch vụ), thông tin sức chứa, giá phòng và danh sách sinh viên hiện tại trong phòng.
- **`invoices.json`**: Các hóa đơn thu tiền điện, nước mẫu với các trạng thái "Đã thanh toán" hoặc "Chưa thanh toán".
- **`facilities.json`**: Danh sách trang thiết bị (Điều hòa, quạt, giường...) của từng phòng và trạng thái hỏng hóc, sửa chữa.
