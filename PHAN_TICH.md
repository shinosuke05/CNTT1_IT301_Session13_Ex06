# Phân tích lỗi: làm sạch mã khuyến mãi

## 1. Chạy tay kịch bản (mã hiện tại)

| Mã đầu vào | Sau chuẩn hóa | Kết quả mã hiện tại |
|---|---|---|
| "XANH50" | "XANH50" | Thêm "XANH50" vào set |
| " xanhtet " | "xanhtet" | Thêm "xanhtet" (sai: chưa viết hoa) |
| "GIAM20" | "GIAM20" | Thêm "GIAM20" |
| "" | "" | Thêm "" (sai: không bỏ mã rỗng) |
| "XANH50" | "XANH50" | Trùng trong set nên bỏ qua |
| "Giam20 " | "Giam20" | Thêm "Giam20" (sai: chưa viết hoa, không phát hiện trùng với "GIAM20") |
| "SANBAY" | "SANBAY" | Thêm "SANBAY" |
| "   " | "" | Trùng "" nên bỏ qua (vẫn để lọt 1 chuỗi rỗng "") |

## 2. Thứ tự của set giữa các lần chạy
Khi chạy python ma_khuyen_mai.py ba lần với mã hiện tại, thứ tự mã in ra khác nhau giữa các lần chạy.

Giải thích: Python áp dụng kỹ thuật ngẫu nhiên hóa hàm băm (hash randomization) cho kiểu chuỗi (str) để phòng chống tấn công HashDoS. Mỗi khi khởi chạy một tiến trình Python mới, giá trị hash() của cùng một chuỗi sẽ thay đổi (dựa trên một seed ngẫu nhiên). Do vị trí lưu trữ phần tử trong set (bảng băm) phụ thuộc trực tiếp vào hash() của chuỗi, nên thứ tự khi duyệt list(set(...)) cũng bị thay đổi theo giữa các lần chạy.

## 3. Thiết kế set đã gặp + list kết quả (chạy tay)
Dùng seen = set() để kiểm tra trùng lặp với chi phí trung bình O(1) và result = [] để giữ thứ tự xuất hiện lần đầu. Mỗi mã được chuẩn hóa bằng cleaned = code.strip().upper(), chỉ thêm nếu cleaned != "" và cleaned not in seen.

| Bước | Mã đầu vào | cleaned | Hành động | seen | result |
|---|---|---|---|---|---|
| 1 | "XANH50" | "XANH50" | Thêm | {'XANH50'} | ['XANH50'] |
| 2 | " xanhtet " | "XANHTET" | Thêm | {'XANH50', 'XANHTET'} | ['XANH50', 'XANHTET'] |
| 3 | "GIAM20" | "GIAM20" | Thêm | {'XANH50', 'XANHTET', 'GIAM20'} | ['XANH50', 'XANHTET', 'GIAM20'] |
| 4 | "" | "" | Bỏ (rỗng) | {'XANH50', 'XANHTET', 'GIAM20'} | ['XANH50', 'XANHTET', 'GIAM20'] |
| 5 | "XANH50" | "XANH50" | Bỏ (trùng) | {'XANH50', 'XANHTET', 'GIAM20'} | ['XANH50', 'XANHTET', 'GIAM20'] |
| 6 | "Giam20 " | "GIAM20" | Bỏ (trùng) | {'XANH50', 'XANHTET', 'GIAM20'} | ['XANH50', 'XANHTET', 'GIAM20'] |
| 7 | "SANBAY" | "SANBAY" | Thêm | {'XANH50', 'XANHTET', 'GIAM20', 'SANBAY'} | ['XANH50', 'XANHTET', 'GIAM20', 'SANBAY'] |
| 8 | "   " | "" | Bỏ (rỗng) | {'XANH50', 'XANHTET', 'GIAM20', 'SANBAY'} | ['XANH50', 'XANHTET', 'GIAM20', 'SANBAY'] |

## 4. Chi phí của new_codes
- Ở mã hiện tại: old là một list chứa $m$ mã. Phép kiểm tra code not in old phải duyệt tuần tự tối đa $m$ bước ($O(m)$). Lặp qua $n$ mã mới thì riêng vòng lọc tốn $O(n \times m)$, cộng thêm chi phí làm sạch nên cả hàm tốn $O(n \times m)$.
- Sau khi sửa: Chuyển clean_codes(existing) sang old_set = set(...) một lần trước vòng lặp tốn $O(m)$ trung bình. Làm sạch incoming tốn $O(n)$ trung bình. Mỗi phép kiểm tra code not in old_set tốn trung bình $O(1)$, lặp $n$ lần tốn $O(n)$. Tổng chi phí trung bình của cả hàm là $O(n + m)$.

## 5. Số đo khi kích thước gấp đôi
| Kích thước (m = n) | Trước khi sửa ($O(n \times m)$) | Sau khi sửa ($O(n + m)$) |
|---|---|---|
| 5.000 | (chậm, vd: ~0.2s – 0.4s) | (rất nhanh, vd: ~0.002s) |
| 10.000 | (tăng ~4 lần) | (tăng ~2 lần) |
| 20.000 | (tăng ~4 lần so với 10.000) | (tăng ~2 lần so với 10.000) |

- Nhận xét:
  - Trước khi sửa ($O(n^2)$ khi $m = n$): khi kích thước tăng gấp đôi, thời gian chạy tăng khoảng 4 lần.
  - Sau khi sửa ($O(n + m)$): khi kích thước tăng gấp đôi, thời gian chạy tăng khoảng 2 lần (tuyến tính).

## 6. Vì sao không sắp xếp
Không thể giữ thứ tự bằng cách sắp xếp kết quả của set theo bảng chữ cái (ví dụ sorted(set(...))) vì thứ tự bảng chữ cái khác với thứ tự xuất hiện lần đầu.
- Trong bài toán của Xanh SM, thứ tự xuất hiện lần đầu là thứ tự ưu tiên hiển thị mã trên ứng dụng (mã chính của đợt như XANH50 được đặt ở đầu).
- Nếu sắp xếp theo bảng chữ cái, 'GIAM20' và 'SANBAY' sẽ nhảy lên trước 'XANH50', làm đẩy mã chính 'XANH50' xuống cuối danh sách.

## 7. Bộ nhớ phụ
Gọi $m$ là số mã trong existing và $n$ là số mã trong incoming:
- clean_codes(codes): dùng một set (seen) và một list (result), mỗi cấu trúc chứa tối đa $n$ mã duy nhất → bộ nhớ phụ là $O(n)$.
- new_codes(existing, incoming): tạo old_set tối đa $m$ phần tử, danh sách làm sạch của incoming tối đa $n$ phần tử và danh sách kết quả tối đa $n$ phần tử → bộ nhớ phụ là $O(n + m)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| clean_codes([]) (đợt rỗng) | [] | [] |
| clean_codes(["", "   ", "\t"]) (chỉ có mã rỗng và khoảng trắng) | [] | [] |
| clean_codes(["giam20", " GIAM20 ", "Giam20"]) (cùng một mã viết ba kiểu) | ["GIAM20"] | ["GIAM20"] |
| new_codes(["giam20"], ["GIAM20", "TET2026"]) (mã mới trùng mã cũ khác hoa thường) | ["TET2026"] | ["TET2026"] |
| new_codes(["XANH50", "SANBAY"], ["xanh50", " sanbay "]) (đợt không có mã mới) | [] | [] |
