# PHÂN TÍCH VÀ SỬA LỖI – DOANH THU THEO KHOẢNG NGÀY iVIVU

## 1. Phân tích lỗi trong mã nguồn hiện tại

### 1.1. Xây dựng mảng cộng dồn

Danh sách doanh thu:

revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]

Mảng cộng dồn được xây dựng như sau:

| Vị trí | prefix | Ý nghĩa            |
| ------ | -----: | ------------------ |
| 0      |      0 | Chưa có ngày nào   |
| 1      |     42 | Tổng ngày 1        |
| 2      |     80 | Tổng ngày 1 đến 2  |
| 3      |    131 | Tổng ngày 1 đến 3  |
| 4      |    191 | Tổng ngày 1 đến 4  |
| 5      |    266 | Tổng ngày 1 đến 5  |
| 6      |    346 | Tổng ngày 1 đến 6  |
| 7      |    393 | Tổng ngày 1 đến 7  |
| 8      |    432 | Tổng ngày 1 đến 8  |
| 9      |    487 | Tổng ngày 1 đến 9  |
| 10     |    550 | Tổng ngày 1 đến 10 |

Vậy:

prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]

### 1.2. Phân tích lỗi với ngày 3 đến ngày 5

Mã nguồn cũ sử dụng:

return prefix[last_day] - prefix[first_day]

Với first_day = 3 và last_day = 5:

prefix[5] - prefix[3]

= 266 - 131

= 135 triệu đồng.

Thực chất phép tính này cộng doanh thu:

revenue[3:5] = [60, 75]

Tức là chỉ cộng ngày 4 và ngày 5, bỏ mất ngày 3.

Trong khi kết quả đúng phải là:

51 + 60 + 75 = 186 triệu đồng.

### 1.3. Chuyển ngày sang đoạn chỉ số

Ngày đếm từ 1, nhưng chỉ số list bắt đầu từ 0.

Ngày 3 đến hết ngày 5 tương ứng:

revenue[2:5]

Trong đó:

- lo = first_day - 1 = 2.
- hi = last_day = 5.

Công thức tổng quát:

revenue[first_day - 1 : last_day]

Sử dụng mảng cộng dồn:

period_total(prefix, first_day, last_day)
= prefix[last_day] - prefix[first_day - 1]

Cách sửa:

return prefix[last_day] - prefix[first_day - 1]

### 1.4. Vì sao khoảng một ngày ra 0?

Mã cũ tính:

prefix[last_day] - prefix[first_day]

Khi first_day = last_day:

prefix[d] - prefix[d] = 0.

Do đó mọi khoảng chỉ có một ngày đều ra 0.

Sau khi sửa, với ngày 1 đến ngày 1:

prefix[1] - prefix[0]

= 42 - 0

= 42 triệu đồng.

### 1.5. Kiểm tra giới hạn chỉ số

Với điều kiện:

1 <= first_day <= last_day <= n

Ta có:

- first_day - 1 >= 0.
- last_day <= n.

Mảng prefix có độ dài n + 1, các chỉ số hợp lệ từ 0 đến n.

Vì vậy cả prefix[first_day - 1] và prefix[last_day] đều nằm trong phạm vi hợp lệ.

Khi first_day = 1, chương trình sử dụng prefix[0] = 0.

Đây là lý do mảng cộng dồn có thêm phần tử 0 ở đầu.

## 2. Phân tích lỗi hiệu năng

### 2.1. Dòng gây chậm

Trong mã nguồn cũ:

for first_day, last_day in queries:
prefix = build_prefix(revenue)

Lệnh build_prefix(revenue) nằm bên trong vòng lặp.

Điều này khiến mỗi câu hỏi đều phải xây dựng lại toàn bộ mảng cộng dồn.

Với 20.000 ngày và 20.000 câu hỏi:

Số phép cộng khi dựng mảng:

20.000 × 20.000 = 400.000.000 phép cộng.

Chưa kể các thao tác xử lý khác.

### 2.2. Cách sửa

Đưa lệnh xây dựng mảng cộng dồn ra ngoài vòng lặp:

prefix = build_prefix(revenue)

Sau đó dùng lại prefix cho tất cả câu hỏi.

Với 20.000 ngày:

Số phép cộng để dựng mảng cộng dồn chỉ còn 20.000 phép cộng.

Mỗi câu hỏi chỉ cần một phép trừ.

Với 20.000 câu hỏi:

- 20.000 phép cộng để xây dựng prefix.
- 20.000 phép trừ để trả lời câu hỏi.

Như vậy, thuật toán giảm đáng kể số phép tính.

## 3. Nhận xét khi doanh thu thay đổi

Nếu doanh thu của một ngày thay đổi sau khi đã xây dựng mảng cộng dồn thì mảng prefix cũ không tự cập nhật.

Các câu trả lời sử dụng prefix cũ sẽ không phản ánh doanh thu mới.

Cần xây dựng lại mảng cộng dồn trước khi trả lời các câu hỏi dựa trên dữ liệu mới.

## 4. Độ phức tạp thuật toán

Gọi:

- n là số ngày doanh thu.
- q là số câu hỏi.

### 4.1. Trước khi sửa

Mỗi câu hỏi đều phải xây dựng mảng cộng dồn:

- Xây dựng prefix: O(n).
- Trả lời một câu hỏi: O(1).
- q câu hỏi: O(q).

Tổng độ phức tạp:

O(q × n + q) = O(nq).

### 4.2. Sau khi sửa

Mảng cộng dồn chỉ được xây dựng một lần:

- Xây dựng prefix: O(n).
- Trả lời mỗi câu hỏi: O(1).
- q câu hỏi: O(q).

Tổng độ phức tạp:

O(n + q).

Bộ nhớ phụ:

- Mảng prefix: O(n).
- Danh sách kết quả: O(q).

Tổng bộ nhớ sử dụng: O(n + q).

## 5. Kiểm thử sau khi sửa

Sử dụng dữ liệu:

revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]

### Test 1: Một ngày đầu

Đầu vào:

answer_all(revenue, [(1, 1)])

Kết quả mong đợi:

Ngày 1 đến 1: 42 triệu đồng

Kết quả thực tế:

Ngày 1 đến 1: 42 triệu đồng

### Test 2: Một ngày cuối

Đầu vào:

answer_all(revenue, [(10, 10)])

Kết quả mong đợi:

Ngày 10 đến 10: 63 triệu đồng

Kết quả thực tế:

Ngày 10 đến 10: 63 triệu đồng

### Test 3: Cả kỳ

Đầu vào:

answer_all(revenue, [(1, 10)])

Kết quả mong đợi:

Ngày 1 đến 10: 550 triệu đồng

Kết quả thực tế:

Ngày 1 đến 10: 550 triệu đồng

### Test 4: Hai ngày liền nhau

Đầu vào:

answer_all(revenue, [(3, 4)])

Tính tay:

51 + 60 = 111 triệu đồng.

Kết quả mong đợi:

Ngày 3 đến 4: 111 triệu đồng

Kết quả thực tế:

Ngày 3 đến 4: 111 triệu đồng

### Test 5: Danh sách câu hỏi rỗng

Đầu vào:

answer_all(revenue, [])

Kết quả mong đợi:

[]

Kết quả thực tế:

[]

## 6. Kết quả chạy chương trình

Sau khi sửa, chạy:

python doanh_thu_ngay.py

Kết quả:

Ngày 1 đến 10: 550 triệu đồng
Ngày 3 đến 5: 186 triệu đồng
Ngày 7 đến 7: 47 triệu đồng
Ngày 1 đến 1: 42 triệu đồng
Ngày 10 đến 10: 63 triệu đồng

## 7. Kết luận

Bài toán có hai lỗi chính:

1. period_total() sử dụng sai chỉ số đầu khoảng, làm mất doanh thu ngày đầu tiên.
2. answer_all() xây dựng lại mảng cộng dồn cho mỗi câu hỏi, gây lãng phí thời gian.

Sau khi sửa:

- Công thức truy vấn đúng là prefix[last_day] - prefix[first_day - 1].
- Mảng cộng dồn chỉ xây dựng một lần.
- Mỗi câu hỏi chỉ cần một phép trừ.
- Độ phức tạp thời gian giảm từ O(nq) xuống O(n + q).

Giải pháp đáp ứng đúng đặc tả và phù hợp với hệ thống có nhiều câu hỏi truy vấn doanh thu.
