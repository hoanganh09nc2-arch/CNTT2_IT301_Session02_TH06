# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | lựa chọn 1/2; k (chuỗi) | sổ kèm số dư từng dòng, hoặc k giao dịch gần nhất | `Lỗi: Số giao dịch phải là số nguyên dương`; `Lựa chọn không hợp lệ.` |
| 2 | loại THU/CHI, số tiền (chuỗi) | `Đã ghi GD007. Số dư: <tiền>` | `Lỗi: Loại giao dịch phải là THU hoặc CHI`; `Lỗi: Số tiền phải là số nguyên dương`; `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>` |
| 3 (2 báo cáo) | lựa chọn 1/2 | tổng thu, tổng chi, số dư; hoặc top 3 khoản chi | `Chưa có khoản chi nào.`; `Lựa chọn không hợp lệ.` |
| 4 | không nhập | bảng thời gian và `getsizeof` | không có |
| Menu chính | lựa chọn (chuỗi) | chạy chức năng; 5 thì thoát | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

Tạo sổ mẫu, rồi lặp: in menu, đọc lựa chọn, chạy chức năng 1 đến 4 (lỗi nhập chỉ in `Lỗi: ...`, sổ giữ nguyên), lựa chọn 5 thì in số dư cuối ca và thoát, lựa chọn khác thì báo sai và hỏi lại.

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng | n(n + 1)/2 | O(n²) | khoảng 800 triệu phép, cỡ 30 giây |
| Một lượt duyệt | n | O(n) | 40.000 phép, cỡ 1,4 ms |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: Python 3.12.3, Intel Xeon 2,1 GHz (máy chạy thử của mình, bạn nên đo lại trên máy bạn).

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | 0,71 | 173.016 |
| 40.000 | 1,42 (x2,0) | 351.064 |
| 80.000 | 3,09 (x2,2) | 711.960 |

Nhận xét: n gấp đôi thì thời gian và `getsizeof` đều tăng khoảng 2 lần. `getsizeof` chỉ tính list ngoài, không tính các list con bên trong.