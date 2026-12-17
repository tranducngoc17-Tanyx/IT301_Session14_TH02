# Phân tích và thiết kế: bán hàng Phúc Long

## 1. Input / Output

| Chức năng | Input | Output / lỗi |
|---|---|---|
| Xem thực đơn | Không | In mã, tên và giá món |
| Bán món | Mã món, số ly | Tên món và tổng số ly; báo lỗi nếu mã hoặc số ly sai |
| Thống kê | Dict sales | Số ly, doanh thu từng món và tổng doanh thu |
| Bán chạy | Dict sales | Món có số ly cao nhất; ca trống thì báo lỗi |
| Thoát | Chọn 5 | Kết thúc chương trình |

Mã món được bỏ khoảng trắng và chuyển thành chữ hoa. Số ly hợp lệ là số nguyên từ 1 đến 20. Nếu nhập sai thì không cập nhật `sales`.

## 2. Luồng chương trình

1. Tạo thực đơn và dict `sales` rỗng.
2. Hiện menu, nhận lựa chọn.
3. Nếu bán món thì kiểm tra mã, kiểm tra số lượng rồi cộng số ly vào dict.
4. Khi thống kê thì duyệt thực đơn để tính tiền.
5. Bắt lỗi dữ liệu và quay lại menu; chọn 5 thì thoát.

## 3. Dict sales sau từng lần bán

| Lần bán | Nội dung | sales |
|---|---|---|
| 1 | TD02, 3 ly | `{'TD02': 3}` |
| 2 | CF03, 3 ly | `{'TD02': 3, 'CF03': 3}` |
| 3 | TD02, 1 ly | `{'TD02': 4, 'CF03': 3}` |

## 4. So sánh list các lần bán và dict đếm

Dùng list thì mỗi lần bán chỉ thêm một phần tử, nhưng thống kê phải đi qua dữ liệu để cộng số lượng. Dùng dict thì cập nhật theo mã món bằng khóa, không cần tìm lại các lần bán cũ. Việc thống kê vẫn phải duyệt thực đơn để in đúng thứ tự. Độ phức tạp trung bình của cập nhật dict là O(1); thống kê phụ thuộc số món trong thực đơn.
